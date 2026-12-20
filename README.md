# k8s-primary

Repo = the state of the k3s cluster. Everything running in the cluster
should be reflected here as manifests (kustomize) or Helm packages (helmfile).

## Layout

```
apps/<app>/            # one app = one directory
  kustomization.yaml   # entry point: kubectl apply -k apps/<app>
  deployment.yaml
  service.yaml
  ingress.yaml         # Ingress with ingressClassName: tailscale
helmfile.yaml          # Helm packages (operators, charts)
values/                # chart values (no secrets!)
```

## Access convention (Tailscale)

Every app gets its **own hostname** in the tailnet - no subpaths.
The MagicDNS name comes from the first label of `spec.tls.hosts` in the Ingress:

| app    | Ingress `tls.hosts` | address (MagicDNS)           |
|--------|---------------------|------------------------------|
| kokoro | `kokoro`            | `https://kokoro.<tailnet>.ts.net` |
| n8n    | `n8n`               | `https://n8n.<tailnet>.ts.net`    |

TLS (Let's Encrypt) and MagicDNS are provisioned automatically by the
Tailscale operator - nothing to configure manually.

Tailnet requirements (console -> `console.tailscale.com/admin/dns`):
- **MagicDNS** enabled
- **HTTPS Certificates -> Enable HTTPS** enabled (without it the operator
  reports `HTTPSNotEnabled` and does not provision certificates)

The Tailscale Ingress serves **HTTPS only** - `http://` will not work.
The Let's Encrypt certificate is provisioned on first connection, so the
first visit may be slow or time out.

Pattern to copy for a new app: `apps/kokoro/`.
Note: the `tailscale.com/hostname` annotation works only for Services;
for Ingress the hostname is set **exclusively** via `tls.hosts`.

For Helm-packaged apps (n8n) the Ingress lives in chart values
(`values/n8n.yaml`) - same hostname convention, same `ingressClassName`.

## Secrets (kept out of the repo)

No secrets live in this repo. Create them manually before the first run:

### 1. Tailscale OAuth client

In the Tailscale console: **Settings -> Trust credentials** -> new OAuth
client with `write` scope on **General/Services**, **Devices/Core** and
**Keys/Auth Keys**, all tagged `tag:k8s-operator` (must match
`values/tailscale-operator.yaml`). Also add to **Access controls**:

```json
"tagOwners": {
  "tag:k8s-operator": [],
  "tag:k8s": ["tag:k8s-operator"]
}
```

Then:

```sh
kubectl create namespace tailscale
kubectl -n tailscale create secret generic operator-oauth \
  --from-literal=client_id=tskey-client-... \
  --from-literal=client_secret=tskey-client-...
```

When the `oauth` block in values is empty, the chart uses the existing
`operator-oauth` Secret instead of creating its own.

### 2. n8n encryption key

```sh
kubectl create namespace n8n
kubectl -n n8n create secret generic n8n-encryption-key \
  --from-literal=N8N_ENCRYPTION_KEY=$(openssl rand -hex 32)
```

Keep a backup of this key - without it, n8n credentials cannot be decrypted.

### 3. n8n AI assistant key (optional)

The n8n Assistant model connection is configured with environment
variables (they take priority over Instance settings > Assistant).
Secrets still stay out of the repo:

```sh
kubectl -n n8n create secret generic n8n-ai \
  --from-literal=ANTHROPIC_API_KEY=sk-ant-...
```

Then uncomment the `extraEnv` block in `values/n8n.yaml` and run
`helmfile sync`. Use `OPENAI_API_KEY` instead if you prefer OpenAI.

## Deployment

```sh
# 1. Helm packages (Tailscale operator, n8n) - secrets must exist first
helmfile sync

# 2. raw-manifest apps
kubectl apply -k apps/kokoro
```

## Adding a new app

1. Copy `apps/kokoro/` as the pattern (or use a community chart + values,
   like n8n).
2. Set the name in `tls.hosts` (first label = hostname in the tailnet).
3. `kubectl apply -k apps/<app>` (or add a release to `helmfile.yaml`
   and values under `values/`).
