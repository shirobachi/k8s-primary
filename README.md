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

| app       | Ingress `tls.hosts` | address (MagicDNS)           |
|-----------|---------------------|------------------------------|
| kokoro    | `kokoro`            | `https://kokoro.<tailnet>.ts.net` |
| n8n       | `n8n`               | `https://n8n.<tailnet>.ts.net`    |
| piper     | `piper`             | `https://piper.<tailnet>.ts.net`  |
| libratory | `libratory`         | `https://libratory.<tailnet>.ts.net` |

TLS (Let's Encrypt) and MagicDNS are provisioned automatically by the
Tailscale operator - nothing to configure manually.

Not every app is exposed through Tailscale: `apps/searxng` and the n8n
sandbox service are internal-only (ClusterIP) - SearXNG is the web search
backend for the n8n Assistant, the sandbox service is where Assistant runs
code.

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
**Keys/Auth Keys**, tagged `tag:k3s` (must match `values/tailscale-operator.yaml`).
Also add to **Access controls**:

```json
"tagOwners": {
  "tag:k3s": []
}
```

Note: the operator has two independent tag settings and **both** must be
permitted by the OAuth client: `operatorConfig.defaultTags` (the operator's
own device) and `proxyConfig.defaultTags` (the ingress/egress proxies -
the operator issues their auth keys with these tags). If the tags in the
console and in values diverge, proxies get no auth keys and go into a
`NeedsLogin` loop.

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

### 3. n8n AI assistant key (MiMo)

`values/n8n.yaml` points the n8n Assistant at an OpenAI-compatible
endpoint (`N8N_INSTANCE_AI_MODEL_URL`, not a secret). Only the API key
is a secret - create it yourself (the value never goes into the repo):

```sh
kubectl -n n8n create secret generic n8n-ai \
  --from-literal=MIMO_API_KEY=<your api key>
```

Verify the model ID (it must match the `id` fields served by the endpoint):

```sh
curl -s -H "Authorization: Bearer <your api key>" \
  https://token-plan-ams.xiaomimimo.com/v1/models
```

If the ID differs from `mimo-v2.6-pro`, fix `N8N_INSTANCE_AI_MODEL` in
`values/n8n.yaml`. The secret must exist before `helmfile sync`, otherwise
the n8n pod will not start.

Note: the n8n Assistant also needs the sandbox service - see section 5.

### 4. SearXNG secret (web search)

The n8n Assistant web search uses the SearXNG app (`apps/searxng`, internal
Service). SearXNG itself needs one secret:

```sh
kubectl -n n8n create secret generic searxng-secret \
  --from-literal=SEARXNG_SECRET=$(openssl rand -hex 32)
```

The secret must exist before `kubectl apply -k apps/searxng`, otherwise the
pod will not start.

### 5. n8n sandbox auth (Assistant sandbox)

The sandbox service (`n8n-sandbox-service` release, namespace `n8n`) and n8n
share one Secret - both read it from the same namespace. The `api-keys` value
is how n8n authenticates to the sandbox API (`N8N_SANDBOX_SERVICE_API_KEY`
in `values/n8n.yaml`):

```sh
RUNNER_API_KEY=$(openssl rand -hex 32)   # one value for BOTH runner keys
kubectl -n n8n create secret generic n8n-sandbox-auth \
  --from-literal=api-keys=$(openssl rand -hex 32) \
  --from-literal=runner-registration-token=$(openssl rand -hex 32) \
  --from-literal=runner-api-key=$RUNNER_API_KEY \
  --from-literal=runner-api-keys=$RUNNER_API_KEY
```

Note: `runner-api-key` (the key the API presents when calling the runner)
and `runner-api-keys` (the keys the runner accepts) **must be the same
value** - the runner rejects the API otherwise (`invalid api key`).

The secret must exist before `helmfile sync`, otherwise the sandbox pods
will not start.

### 6. Libratory database

PostgreSQL for Libratory (`apps/libratory/postgres.yaml`). One random
password, used in both keys (`password` for Postgres, `database-url` for the
app):

```sh
PG_PASS=$(openssl rand -hex 16)
kubectl -n default create secret generic libratory-db \
  --from-literal=password=$PG_PASS \
  --from-literal=database-url="postgres://libratory:$PG_PASS@libratory-db:5432/libratory"
```

The secret must exist before `kubectl apply -k apps/libratory`.

### 7. Libratory AI model (MiMo)

Libratory's AI features (OCR cleanup, translation, rewrites, chat) run against
a custom OpenAI-compatible model, registered in `DATA_DIR/llm-models.json`
(the only way to pass an API key - the `LOCAL_LLM_URL` env has no auth). The
key is the same MiMo key as in `n8n-ai` (section 3).

Create `llm-models.json` (fill in the API key):

```json
[
  {
    "key": "mimo",
    "label": "MiMo",
    "hint": "Xiaomi MiMo v2.6 Pro",
    "baseUrl": "https://token-plan-ams.xiaomimimo.com/v1",
    "modelId": "mimo-v2.6-pro",
    "apiKey": "<MIMO_API_KEY>",
    "contextTokens": 32768,
    "supportsTools": true
  }
]
```

Then:

```sh
kubectl -n default create secret generic libratory-ai \
  --from-file=llm-models.json=./llm-models.json
```

(The secret is mounted over `/data/llm-models.json`; the file itself must not
live in the repo - it carries the key.)

### 8. Libratory DeepSeek key (HN digest)

The "Hacker News daily digest" builder (`scripts/hn-top10.mjs`) calls
DeepSeek directly - it is hardcoded to that API and cannot use the MiMo model
from section 7. The script is spawned with the server's environment, which is
snapshotted at startup, so a key pasted in the web UI only reaches it after a
restart. The env var below is picked up immediately and survives restarts.

```sh
kubectl -n default create secret generic libratory-deepseek \
  --from-literal=DEEPSEEK_API_KEY=<your api key>
```

Optional - the pod starts without it (the env is `optional: true`), only the
HN digest needs it. Create it before `kubectl apply -k apps/libratory`, or run
`kubectl -n default rollout restart deploy/libratory` afterwards.

## Node prerequisites (once per node)

The sandbox runner is Docker-in-Docker and needs the `br_netfilter` kernel
module (the runner refuses to start without it):

```sh
sudo modprobe br_netfilter
echo br_netfilter | sudo tee /etc/modules-load.d/br_netfilter.conf
```

(already loaded on the current node; the conf line makes it survive reboots.)

## Deployment

```sh
# 0. namespace label for the privileged sandbox runner (after the namespace
#    exists - see the secrets sections); "privileged" = no PSA restrictions,
#    which is the default for unlabeled namespaces anyway
kubectl label namespace n8n pod-security.kubernetes.io/enforce=privileged

# 1. cert-manager first - the sandbox CA chain needs its CRDs
helmfile -l name=cert-manager sync

# 2. CA chain for the sandbox mTLS (apps/n8n-sandbox)
kubectl apply -k apps/n8n-sandbox

# 3. remaining Helm packages (Tailscale operator, sandbox, n8n)
#    - all secrets from the sections above must exist first
helmfile sync

# 4. raw-manifest apps
kubectl apply -k apps/kokoro
kubectl apply -k apps/piper
kubectl apply -k apps/libratory
kubectl apply -k apps/searxng
```

Notes:

- **Libratory / Polish voices**: the `loudkit` engine (Gosia, Darkman - the only
  local Polish voices) is missing from the upstream Docker image and the voice
  picker refuses to build it there. `apps/libratory/deployment.yaml` works
  around it with an `install-loudkit` initContainer that builds the engine env
  onto the `libratory-models` PVC and points `LOUDKIT_ENV_PATH` at it
  (~1.3 GB on first start only).

## Adding a new app

1. Copy `apps/kokoro/` as the pattern (or use a community chart + values,
   like n8n).
2. Set the name in `tls.hosts` (first label = hostname in the tailnet).
3. `kubectl apply -k apps/<app>` (or add a release to `helmfile.yaml`
   and values under `values/`).
