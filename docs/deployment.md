# Deployment Methods

`lab-forgejo` keeps [`deploy/helm/`](../deploy/helm/) as the **single source of truth** for the Forgejo + PostgreSQL workload, while organizing target-specific tooling under [`deploy/`](../deploy/) alongside a root [`compose.yml`](../compose.yml) for fast local iteration.

## Architecture

- **Forgejo**: Official rootless container image (`codeberg.org/forgejo/forgejo:17.0.2-rootless`, UID/GID `1000:1000`) listening on unprivileged HTTP port `3000` (and optional built-in Go SSH server on port `2222`).
- **PostgreSQL**: Docker Hardened Image (DHI) PostgreSQL (`dhi.io/postgres:18.7-debian13`, UID/GID `70:70`, `readOnlyRootFilesystem: true`) deployed via the `oci://ghcr.io/joeckr/charts/postgres` (`0.1.0`) subchart, or an external PostgreSQL instance when `postgres.enabled=false`.
- **Storage**: Longhorn `ReadWriteOnce` PersistentVolumeClaims (`storageClassName: longhorn`, `30Gi` each by default) with `Recreate` deployment strategies to avoid RWO Multi-Attach deadlocks during rollouts.
- **Security**: Compliant with Kubernetes **Pod Security Standards (`restricted`)** — `runAsNonRoot: true`, `allowPrivilegeEscalation: false`, `capabilities.drop: ["ALL"]`, `seccompProfile: RuntimeDefault`, `automountServiceAccountToken: false`, and Talos control-plane/master tolerations.
- **Routing**: Kubernetes Gateway API `HTTPRoute` (`gateway.networking.k8s.io/v1`) attached to a Traefik `Gateway` (`traefik-gateway` in namespace `gateway`) behind a Cloudflare Tunnel, serving `https://forgejo.joeckr.dev/` (optional standard `Ingress` fallback disabled by default).
- **Authentication (OIDC)**: Generic OpenID Connect (Zitadel by default) auto-configured idempotently on startup via an init container (`environment-to-ini` -> `forgejo migrate` -> `forgejo admin auth add-oauth` / `update-oauth`).
- **Zero Secrets in Git**: All sensitive values (`db-password`, `secret-key`, `internal-token`, `jwt-secret`, `oidc-client-id`, `oidc-client-secret`) are referenced from a runtime Kubernetes `Secret` (`forgejo-secrets`) via `secretKeyRef`.

## Overview

| Method | Path | Target Environment |
|---|---|---|
| **Podman / Docker Compose** | [`compose.yml`](../compose.yml) | Local workstation / container runtime (`http://localhost:3000`) |
| **Helm Chart** | [`deploy/helm/`](../deploy/helm/) | Talos Linux / Kubernetes clusters (and OCI chart source for Quadlet `.kube`) |
| **OpenTofu + Ansible (Proxmox LXC)** | [`deploy/tofu/proxmox/quadlets/`](../deploy/tofu/proxmox/quadlets/) | Self-contained, OCI-publishable Proxmox LXC module with bundled Ansible (`ansible/`) |
| **OpenTofu (Proxmox Native OCI)** | [`deploy/tofu/proxmox/oci/`](../deploy/tofu/proxmox/oci/) | Experimental Proxmox VE 9.1+ native OCI-to-LXC (no Ansible/Podman; single Forgejo image) |

---

## 1. Local Container (`compose.yml`)

Use [`compose.yml`](../compose.yml) for rapid local prototyping of Forgejo + PostgreSQL without a cluster or hypervisor:

```sh
# Start Forgejo + PostgreSQL in detached mode (http://localhost:3000)
mise run compose

# Follow logs
mise run logs

# Stop and remove containers
mise run down
```

---

## 2. Kubernetes via Helm (`deploy/helm/`)

### 1. Create a `restricted` PSS Namespace

```sh
kubectl create namespace forgejo
kubectl label namespace forgejo \
  pod-security.kubernetes.io/enforce=restricted \
  pod-security.kubernetes.io/enforce-version=latest \
  pod-security.kubernetes.io/audit=restricted \
  pod-security.kubernetes.io/warn=restricted
```

### 2. Configure Your OIDC Provider

In your OIDC identity provider (e.g. Zitadel at `https://zitadel.joeckr.dev`), register a confidential OAuth2/OIDC client for Forgejo with:
- **Redirect URI**: `https://forgejo.joeckr.dev/user/oauth2/Zitadel/callback`
  *(If you change `oidc.name` in `deploy/helm/values.yaml`, replace `Zitadel` in the callback path with that name.)*
- **Scopes**: `openid`, `email`, `profile` (plus `groups` if using group mapping)

### 3. Create the Install-Time Kubernetes Secret

Run the helper script to generate random cryptographic keys locally and apply `forgejo-secrets` directly to the cluster (nothing is written to disk):

```sh
./scripts/create-secrets.sh --namespace forgejo
# or: mise run secrets
```

If you want to deploy without OIDC first, pass `--without-oidc`.

### 4. Install or Upgrade the Helm Chart

```sh
helm upgrade --install forgejo ./deploy/helm \
  --namespace forgejo \
  --set oidc.autoDiscoverUrl="https://zitadel.joeckr.dev/.well-known/openid-configuration"
```

Optional overrides for OIDC group-based admin mapping, Git-over-SSH, or Traefik Gateway reference:

```sh
helm upgrade --install forgejo ./deploy/helm \
  --namespace forgejo \
  --set oidc.autoDiscoverUrl="https://zitadel.joeckr.dev/.well-known/openid-configuration" \
  --set oidc.scopes="openid email profile groups" \
  --set oidc.groupClaimName="groups" \
  --set oidc.adminGroup="forgejo-admins" \
  --set forgejo.ssh.enabled=true \
  --set gateway.parentRefs[0].name="traefik-gateway" \
  --set gateway.parentRefs[0].namespace="gateway" \
  --set gateway.parentRefs[0].sectionName="web"
```

### Key Configuration Values (`deploy/helm/values.yaml`)

| Parameter | Description | Default |
|---|---|---|
| `secret.create` | Render an in-chart Secret from `secret.data` (for local/Quadlet; keep `false` with ESO) | `false` |
| `secret.existingSecret` | Existing Kubernetes Secret name referenced by pods (defaults to `<forgejo.name>-secrets`, i.e. `forgejo-secrets`) | `""` |
| `secret.data` | Key/value map rendered into `Secret.stringData` when `secret.create` is `true` and `secret.existingSecret` is empty | `{}` |
| `secretKeys.*` | Key names expected inside the Forgejo Secret | `db-password`, `secret-key`, `internal-token`, `jwt-secret`, `oidc-client-id`, `oidc-client-secret` |
| `forgejo.image.repository` / `tag` | Forgejo rootless container image | `codeberg.org/forgejo/forgejo:17.0.2-rootless` |
| `forgejo.domain` | Public domain name | `forgejo.joeckr.dev` |
| `forgejo.rootUrl` | External base URL | `https://forgejo.joeckr.dev/` |
| `forgejo.httpPort` | Unprivileged HTTP listen port | `3000` |
| `forgejo.storage.storageClass` | PVC StorageClass for Forgejo data & config | `longhorn` |
| `forgejo.storage.size` | PVC size for Forgejo | `30Gi` |
| `forgejo.ssh.enabled` | Enable built-in Go SSH server (port `2222`) & SSH Service | `false` |
| `oidc.enabled` | Auto-reconcile OIDC auth source on startup | `true` |
| `oidc.name` | Display name of the OIDC login button | `Zitadel` |
| `oidc.autoDiscoverUrl` | OIDC `.well-known/openid-configuration` URL | `https://zitadel.joeckr.dev/.well-known/openid-configuration` |
| `oidc.scopes` | Space-separated OIDC scopes | `openid email profile` |
| `oidc.groupClaimName` | Optional OIDC claim for group mapping | `""` |
| `oidc.adminGroup` | Optional OIDC group granted Forgejo admin | `""` |
| `postgres.enabled` | Deploy the `oci://ghcr.io/joeckr/charts/postgres` subchart alongside Forgejo | `true` |
| `postgres.workloadType` | Workload controller for PostgreSQL (`StatefulSet` for K8s, `Deployment` for Quadlet) | `StatefulSet` |
| `postgres.image.repository` / `tag` | DHI PostgreSQL image | `dhi.io/postgres:18.7-debian13` |
| `postgres.persistence.storageClass` | PVC StorageClass for PostgreSQL | `longhorn` |
| `postgres.persistence.size` | PVC size for PostgreSQL | `30Gi` |
| `externalPostgres.*` | External PostgreSQL host/port/db/user/sslMode when `postgres.enabled=false` | `sslMode: require` |
| `gateway.enabled` | Create Gateway API `HTTPRoute` | `true` |
| `gateway.parentRefs` | Target Traefik `Gateway` reference(s) | `gateway/traefik-gateway` (`web`) |
| `gateway.hostnames` | Hostnames matched by the `HTTPRoute` | `["forgejo.joeckr.dev"]` |
| `ingress.enabled` | Fallback `networking.k8s.io/v1` Ingress | `false` |

For full cluster validation steps, see [Testing & Validation](testing.md).

---

## 3. Proxmox VE LXC via OpenTofu + Ansible + Quadlet `.kube`

> [!WARNING]
> **Proxmox LXC & OCI Deployments May Be Untested:**
> - **Proxmox LXC (`deploy/tofu/proxmox/quadlets/`)** renders `deploy/helm/` into a Podman Quadlet `.kube` unit inside an LXC. If changes are made to the Helm chart or if the chart is not designed specifically for Podman Quadlets, it may not work out of the box and may require some tweaking or corrections.
> - **Proxmox Native OCI (`deploy/tofu/proxmox/oci/`)** relies on native OCI-to-LXC support newly released in Proxmox VE 9.1+. It is experimental, may be untested, and is not guaranteed to work — it is included for experimentation.

Rather than maintaining a duplicate container definition, [`deploy/tofu/proxmox/quadlets/ansible/playbook.yml`](../deploy/tofu/proxmox/quadlets/ansible/playbook.yml) is bundled inside the OpenTofu module so the module can be published as a self-contained OCI artifact to GHCR (`oci://ghcr.io/joeckr/tofu/proxmox/quadlets/lab-forgejo`). It renders `helm_chart_ref` (either `oci://ghcr.io/joeckr/charts/lab-forgejo` or `../../../helm` locally) on the control node (with `ingress.enabled=false` and `gateway.enabled=false`) and deploys it as a native **Podman Quadlet `.kube` unit** (`/etc/containers/systemd/forgejo.kube` + `0600` `/etc/containers/systemd/forgejo.yaml`) publishing HTTP (`3000:3000`) and SSH (`2222:2222`) by default.

[`deploy/tofu/proxmox/quadlets/`](../deploy/tofu/proxmox/quadlets/) provisions the unprivileged Proxmox LXC (`2` vCPU, `2048 MiB` RAM, `1024 MiB` swap, `20 GiB` disk by default) and invokes the Ansible playbook automatically via the `ansible/ansible` provider:

```sh
# 1. Copy example variables and customize
cp deploy/tofu/proxmox/quadlets/terraform.tfvars.example deploy/tofu/proxmox/quadlets/terraform.tfvars

# 2. Export Proxmox API credentials
export PROXMOX_VE_API_TOKEN="user@pam!token-id=token-secret"

# 3. Initialize, validate, plan, and apply (provisions LXC + runs Ansible)
mise run tofu-init
mise run tofu-validate
mise run tofu-plan
mise run tofu-apply

# 4. Tear down when done
mise run tofu-destroy
```

You can also run the bundled Ansible playbook standalone against any existing Linux host or LXC:

```sh
cp deploy/tofu/proxmox/quadlets/ansible/inventory.example.yml deploy/tofu/proxmox/quadlets/ansible/inventory.yml
mise run ansible-check
mise run ansible-deploy
```

---

## 4. Proxmox VE 9.1+ Native OCI-to-LXC (`deploy/tofu/proxmox/oci/` — Experimental)

[`deploy/tofu/proxmox/oci/`](../deploy/tofu/proxmox/oci/) (published to `oci://ghcr.io/joeckr/tofu/proxmox/oci/lab-forgejo`) runs only the single Forgejo container image (`codeberg.org/forgejo/forgejo:17.0.2-rootless`) directly on Proxmox VE 9.1+ without Ansible or Podman. Use SQLite or an external PostgreSQL database via `environment_variables` / `app_secrets`, or prefer `proxmox/quadlets` for the full Forgejo + PostgreSQL Podman Quadlet stack. See [`deploy/tofu/proxmox/oci/README.md`](../deploy/tofu/proxmox/oci/README.md) for details.

See [`docs/gitops.md`](gitops.md) for running both Helm and OpenTofu/Ansible under Flux CD with External Secrets Operator.
