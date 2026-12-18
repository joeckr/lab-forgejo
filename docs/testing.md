# Testing & Validation Process

`lab-forgejo` follows a 3-tier testing workflow for container and Kubernetes workloads, alongside validation tasks for OpenTofu and Ansible deployments.

```text
┌─────────────────────────┐     ┌─────────────────────────┐     ┌─────────────────────────┐
│ Tier 1: Local Container │ ──> │ Tier 2: Podman Play     │ ──> │ Tier 3: K8s Cluster     │
│ Fast local prototyping  │     │ Validate K8s manifests  │     │ Live Helm verification  │
│ (compose.yml)           │     │ (podman play kube)      │     │ (helm upgrade --install)│
└─────────────────────────┘     └─────────────────────────┘     └─────────────────────────┘
```

---

## Tier 1: Local Container Validation (`compose.yml`)

The [`compose.yml`](../compose.yml) stack runs Forgejo (`17.0.2-rootless`) alongside `dhi.io/postgres:18.7-debian13` locally using Podman Compose:

```sh
# Start Forgejo + PostgreSQL in detached mode
mise run compose

# Follow logs
mise run logs

# Verify health endpoint
curl -fsS http://localhost:3000/api/healthz

# Stop stack
mise run down
```

---

## Tier 2: Local Kubernetes Manifest Testing (`mise run play`)

Lint and render the Helm manifests, then test them locally with Podman Play Kube:

```sh
# Run all linters, secret scans, and Trivy IaC checks
mise run check

# Lint and render Helm templates to rendered.yaml
mise run helm-l
mise run helm-t

# Play rendered manifests locally
mise run play

# Teardown played pods
mise run play-d
```

---

## Tier 3: Cluster Deployment & Verification on Talos Linux Kubernetes

### 1. Verify Cluster & Namespace PSS Labels

```sh
kubectl config current-context
kubectl get ns forgejo --show-labels
# Expected:
# pod-security.kubernetes.io/enforce=restricted
# pod-security.kubernetes.io/enforce-version=latest
```

### 2. Deploy Secrets & Helm Release

```sh
mise run secrets
mise run helm-i
```

### 3. Verify Deployment, PSS Compliance, HTTPRoute & OIDC

```sh
# Confirm Longhorn PVCs are Bound and pods are Running (no PSA rejections)
kubectl -n forgejo get pvc,pods

# Check init container logs (DB wait, migrations, OIDC reconciliation)
kubectl -n forgejo logs deploy/forgejo -c configure-forgejo

# Check Gateway API HTTPRoute acceptance
kubectl -n forgejo get httproute forgejo-httproute -o yaml

# Confirm OIDC auth source is registered in Forgejo
kubectl -n forgejo exec deploy/forgejo -- \
  forgejo --config /etc/gitea/app.ini admin auth list
```

### 4. Uninstall from the Cluster

```sh
mise run helm-u
```

---

## OpenTofu & Ansible Validation (`deploy/tofu/proxmox/quadlets/`)

Before applying infrastructure changes to Proxmox VE, validate formatting, syntax, linting, documentation, and execution plans:

```sh
mise run tofu-fmt
mise run tofu-init
mise run tofu-validate
mise run tofu-docs
mise run trivy-config
mise run tofu-plan
```
