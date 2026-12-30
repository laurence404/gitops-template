# CLAUDE.md

GitOps repo for a single-node Talos Kubernetes homelab. Every top-level directory is one app, deployed by Argo CD into a namespace of the same name. Pushing to `main` deploys it, so whatever you merge goes live.

`yourdomain.com` below stands for the cluster's real domain. To find it: `kubectl -n argocd get applicationset gitops-helm -o jsonpath='{.spec.template.spec.source.helm.values}'`.

## How the cluster is built (bootstrap repo)

The cluster comes from [laurence404/bootstrap](https://github.com/laurence404/bootstrap), which holds OpenTofu in `tf/` with these main modules:

- **cloudflare**: a Cloudflare Tunnel, plus the DNS records `*.yourdomain.com` (CNAME to the tunnel, proxied) and `local.yourdomain.com` / `*.local.yourdomain.com` (A record to the node's LAN IP, not proxied). It also sets up Cloudflare Access (GitHub login, allowed emails) in front of every public hostname, bypass apps for the Argo CD webhooks (a Worker checks GitHub's signature), and an API token for cert-manager's DNS-01.
- **github**: creates this repo from a template, with its deploy key, the webhooks to Argo CD, and the optional Docker Hub secrets that Dependabot uses.
- **talos**: the machine config for one control-plane node that can also run workloads. It includes a directory-based `local-path-provisioner` user volume and the sysctls for cloudflared and user namespaces. Its inline manifests install the following:
  - Cilium (the CNI; kube-proxy is disabled). `kube-system/` in this repo manages it after that.
  - Secrets: the repo SSH key (in `argocd`), the Cloudflare tunnel token (`cloudflared/tunnel`) and the cert-manager token (`traefik/cloudflare-api-token`).
  - Argo CD, installed by a one-off Job. From then on `argocd/` in this repo manages it.
  - The two ApplicationSets described below.

Cloudflare and Talos are configured once there. After that, app changes are made in this repo.

## The two ApplicationSets

Both are in the `argocd` namespace and use a git files generator on this repo at `HEAD`:

| ApplicationSet     | Matches               | Source                                                                      |
|--------------------|-----------------------|-----------------------------------------------------------------------------|
| `gitops-helm`      | `*/Chart.yaml`        | Helm, with injected values `domain`, `aud` and `teamName` (Cloudflare Access JWT) |
| `gitops-kustomize` | `*/kustomization.yaml`| Kustomize                                                                   |

The template is the same for both:
- The Application name and destination namespace are both `{{.path.basename}}`, so the directory name is the namespace.
- `syncPolicy.automated: {}` with `CreateNamespace=true` and `ServerSideApply=true`.
- `managedNamespaceMetadata` labels each new namespace `pod-security.kubernetes.io/enforce` with the bootstrap's `default_pss_profile`. That defaults to `privileged`; `restricted` is recommended for security.
- `preserveResourcesOnDeletion: true`: deleting a directory does **not** delete its resources. To remove an app, first remove its templates and subchart, sync with prune, then delete the directory and the namespace (see README.md).
- `ignoreApplicationDifferences` on `/spec/syncPolicy`, so you can turn off auto-sync for an app in the UI.

Consequences:
- **A directory can't hold more than one `Chart.yaml` at any depth.** Never vendor a chart into `charts/` and never commit a `charts/*.tgz` directory. Each one generates a duplicate Application. Use `dependencies:` in `Chart.yaml` instead, which Argo CD fetches at render time.
- Renaming a directory deletes and recreates the Application, and the old resources have to be cleaned up by hand.
- The injected `domain` value only reaches the top-level chart. Helm can't pass it into a subchart, so hardcode the real domain in subchart values.

## Networking and exposure

- **Public**: `https://<app>.yourdomain.com` goes through Cloudflare Access (auth) and the tunnel to `cloudflared`, which validates the Access JWT. Its catch-all rule forwards to `traefik.traefik.svc:80`, the Gateway's `web` listener. Argo CD is the exception: `cloudflared` sends its public hostname straight to `argocd-server`.
- **Local**: `https://<app>.local.yourdomain.com` resolves to the node IP and reaches the Gateway's `websecure` listener, which uses the `wildcard-local-tls` certificate from cert-manager (Cloudflare DNS-01). **There is no authentication on this path**: Cloudflare Access only covers the tunnel, so anyone on the LAN reaches the app directly.
- Traefik binds **both** ports 80 and 443 on the node (`hostPort`), and neither listener restricts hostnames. A LAN client can therefore reach any route by sending its hostname to the node IP, including a route that only lists the public hostname.
- There is one shared Gateway, `traefik-gateway` in `traefik`, created by the Traefik chart. The `web` entrypoint trusts forwarded headers from 10.0.0.0/8. The Gateway API CRDs come from `gateway-api/`.
- LoadBalancer services need an IP pool: see `kube-system/README.md`.

## Adding a new app

Copy the style of the apps already here. `whoami/` is a minimal hand-written chart that runs under restricted and listens on port 80, with an HTTPRoute and NetworkPolicies. `cert-manager/` is an upstream subchart plus extra resources in `templates/`. `gateway-api/` uses Kustomize. Don't copy `templates/namespace.yaml` from `kube-system/`, `traefik/` or `local-path-provisioner/`: they need `privileged`, but most apps don't (see step 3).

### 1. Use the upstream chart as a subchart

Always look for an official or well-maintained upstream chart before writing manifests yourself. Wrap it like this:

```yaml
# <app>/Chart.yaml
apiVersion: v2
name: <app>
version: 0.1.0
dependencies:
  - name: <chart>
    version: x.y.z
    repository: oci://ghcr.io/<org>/charts   # prefer OCI
```

- **Prefer OCI** (`oci://...`). Dependabot applies its cooldown to OCI charts but not to HTTP repos, and the auto-merge workflow skips Chart.yaml PRs that use an http(s) repository. If you have to use an HTTP repo, say why in a comment. In the same PR, add it under the top-level `registries:` in `.github/dependabot.yml` (`type: helm-registry`, with a dummy `username` and `password` if it is public) and list it under `registries:` in the `helm` entry, unless its host is in the `helm` section of [Dependabot's default allowlist](https://github.com/dependabot/proxy/blob/main/internal/handlers/egress_allowlist_defaults.yaml). Otherwise Dependabot fails with "egress not allowlisted".
- Values for the subchart go under a key named after the subchart in `<app>/values.yaml`. Extra resources (HTTPRoute, NetworkPolicy, Namespace) go in `<app>/templates/`.
- Write a hand-rolled chart (like `whoami/`) only when no usable upstream chart exists. Each app gets a short `README.md` covering anything non-obvious.

### 2. Images: pin by digest, in places Dependabot reads

- Always use `tag: <version>@sha256:<digest>`. Get the digest with `crane digest <image>:<tag>` or `docker buildx imagetools inspect`. Use a real version tag, not `latest`, unless the upstream has nothing else (and then still pin the digest).
- Dependabot's docker ecosystem scans `/*` (each app's `values.yaml`) and `/*/templates`. Images therefore have to be either:
  - in `values.yaml` as `repository:` and `tag:` keys next to each other (this is also the way to update a subchart's containers between chart releases; give both keys, not just `tag`), or
  - a literal `image: repo:tag@sha256:...` in `templates/*.yaml`.
- Dependabot only understands simple semver-ish tags. Avoid suffixed tag variants it can't compare (e.g. `v2.31.0_alpine`).
- If a new dependency is risky or doesn't follow semver, add it to `BLOCKED` in `.github/workflows/dependabot-auto-merge.yml`.

### 3. Pod Security: aim for `restricted`

New namespaces get the bootstrap's `default_pss_profile`, which may be `privileged` (check with `kubectl get ns whoami --show-labels`). Aim for **restricted** whatever the default is, so the app is secure either way. Make the app run under it using only settings the image or chart supports (see "Don't patch the image" below). If those aren't enough, follow "If restricted really isn't possible" below. For every container:

```yaml
securityContext:
  allowPrivilegeEscalation: false
  capabilities:
    drop: [ALL]
  runAsNonRoot: true
  runAsUser: <uid from the image>   # e.g. 65532, nginx 101
  runAsGroup: <gid>
  seccompProfile:
    type: RuntimeDefault
```

When the image expects root, **first test it as a normal user**: set `runAsUser` with the `securityContext` above, start it in a throwaway kind cluster, see what fails in the logs, and fix each failure:
- **Privileged ports (<1024)**: nothing to do. Non-root containers can listen on port 80 under restricted, because containerd sets `net.ipv4.ip_unprivileged_port_start=0` in pods by default. Don't add that sysctl to the `securityContext`, and don't change the app's listen port just for this. (`hostNetwork` pods don't get this default.)
- **Root-owned writable paths** (pid files, caches, `/run`, `/tmp`): mount `emptyDir` volumes over them. Use `fsGroup` in the pod securityContext for PVC ownership.
- **Start-up scripts that expect root**: look for an environment variable that supports running as non-root, e.g. `S6_YES_I_WANT_A_WORLD_WRITABLE_RUN_BECAUSE_KUBERNETES=1` for s6-overlay images.
- **Images that still need root after trying that**: use user namespaces, `hostUsers: false` at pod level. Don't say that an image has to run as root, or hand-write a chart because the upstream one can't set `hostUsers`, unless you've tested it as a normal user. Say in the PR what failed. Recent Kubernetes versions accept root-in-userns pods under restricted, so `runAsNonRoot` can be left out; confirm it on the cluster with the dry run below. You still need to drop capabilities (add back only what is needed, if restricted allows it), set `allowPrivilegeEscalation: false` and use `RuntimeDefault` seccomp.

For every app:
- Check the upstream chart's `podSecurityContext`/`securityContext`/`containerSecurityContext` values and set them all, including on init containers, sidecars and hooks/Jobs.
- Before committing, check with `helm template` and a server-side dry run against the namespace label, e.g. `kubectl label --dry-run=server --overwrite ns <app> pod-security.kubernetes.io/enforce=restricted` on an existing namespace (it warns about running pods that violate the level), or render and look at each pod spec.

**Don't patch the image to reach restricted.** Dependabot merges image updates automatically, so anything that depends on the image's internals can break without warning on an upgrade. Don't:
- mount a ConfigMap over the image's scripts, binaries or application code, or edit them at start-up (`sed`, copying them to a writable volume and changing them)
- replace the entrypoint with a copy or rewrite of the upstream one, or skip its set-up steps

Documented environment variables, config files, arguments, chart values and rootless image variants are fine, as are the `securityContext`, `emptyDir` and `hostUsers` settings above. If those aren't enough, treat restricted as not possible.

**If restricted really isn't possible** (hostNetwork, hostPath, devices, privileged, or it would take patching the image), **stop and ask the user**. Explain what blocks it and which is the lowest level that works. Only once they agree, add `templates/namespace.yaml` with the **minimum** level (prefer `baseline` over `privileged`):

```yaml
# <why this app can't run under restricted>
apiVersion: v1
kind: Namespace
metadata:
  name: {{ .Release.Namespace }}
  labels:
    pod-security.kubernetes.io/enforce: baseline
  annotations:
    argocd.argoproj.io/sync-options: Delete=false
```

If the cluster's default is already `restricted`, don't add a Namespace resource just to say so. If the default is weaker, an app that runs under restricted can use the same file with `enforce: restricted` to enforce it.

### 4. Expose web UIs with an HTTPRoute

**Never disable an app's native login.** Cloudflare Access doesn't cover the `.local` hostname, so without the app's own login anyone on the LAN can use it. If login is off by default, turn it on. Don't leave default credentials or open sign-up; if a password has to be set by hand, document it in the app's README.

If the app has no native login, that's fine, but **flag it clearly in the PR description**: say that it will be reachable without authentication from the LAN. If the user then wants it public-only, dropping the `.local` hostname or setting `sectionName` is **not** enough, because Traefik also serves port 80 to the LAN. Instead, bypass Traefik as Argo CD's public hostname does:
- Don't create an HTTPRoute or Ingress.
- Add a rule for the hostname above the catch-all in `cloudflared/templates/configmap.yaml`, pointing at the app's Service and including the `originRequest.access` block.
- Add a NetworkPolicy to the app that only allows ingress from the `cloudflared` namespace (and its own, if needed).

In all other cases, give both hostnames and attach to the shared Gateway:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: <app>
spec:
  hostnames:
    - {{ .Release.Name }}.{{ .Values.domain }}        # Cloudflare (public, behind Access)
    - {{ .Release.Name }}.local.{{ .Values.domain }}  # LAN (no Cloudflare Access)
  parentRefs:
    - group: gateway.networking.k8s.io
      kind: Gateway
      name: traefik-gateway
      namespace: traefik
  rules:
    - matches:
        - path: { type: PathPrefix, value: / }
      backendRefs:
        - name: <service>
          port: <port>
```

If the upstream chart has its own `httpRoute`/`gatewayAPI` values, use those with the hostnames hardcoded (`<app>.yourdomain.com` and `<app>.local.yourdomain.com`, with the real domain). Prefer HTTPRoute to Ingress; Traefik serves both, but only `argocd/` uses Ingress. No cloudflared change is needed, because its catch-all already sends every other hostname to Traefik. Configure the app to trust proxy headers from 10.0.0.0/8 where it needs to.

### 5. Other conventions

- **Storage**: use the `local-path` StorageClass (the default). Volumes live on the node under `/var/mnt/local-path-provisioner` and nothing in the default setup backs them up, so point that out when adding an app that stores data. Single-node RWO apps should use `strategy: Recreate`.
- **Databases**: if the upstream chart doesn't include a suitable database, prefer the CloudNativePG operator for PostgreSQL. If the cluster doesn't have it yet, ask the user before adding it as its own app. Then use a `Cluster` in the app's `templates/`, with the annotation `argocd.argoproj.io/sync-wave: "-1"`, the major version pinned in `imageName`, and credentials from the generated `<name>-app` Secret. Keep the image's Debian release when upgrading majors. A file copy of a running database's data directory can't be relied on to restore, so if volumes are backed up that way, also add a nightly `pg_dump` CronJob, unless the app makes its own dumps.
- **Resources**: set memory requests and limits, based on measured usage where possible, and note in a comment where the numbers came from.
- **NetworkPolicy**: if you restrict ingress, allow the `traefik` namespace or routes will break (`whoami/templates/networkpolicy.yaml`).
- **Secrets**: never commit them. Create them by hand in the cluster and document it in the app's README.
- **Heavy I/O**: this is a single node, so bulk copies or restores can starve the API server. Throttle them and warn the user first.
- **Commits**: use Conventional Commits scoped to the app, e.g. `feat(whoami): add whoami echo service`, `fix(traefik): ...`. Dependabot uses `chore(docker)` / `chore(helm)`.

## Checking changes

```sh
helm dependency build <app>   # fetches charts locally; never commit the resulting charts/ or Chart.lock
helm template <app> <app> -n <app> --set domain=yourdomain.com,aud=x,teamName=x
helm lint <app>
kubectl kustomize <dir>       # for kustomize apps
```

Only use `kubectl` to read from the cluster, for verification (`kubectl -n argocd get applications`). Argo CD applies changes from `main`, so don't `kubectl apply` app resources by hand.
