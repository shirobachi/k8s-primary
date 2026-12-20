# k8s-primary

Repo = stan klastra k3s. Wszystko, co działa w klastrze, powinno tu być
odzwierciedlone jako manifesty (kustomize) albo pakiety Helm (helmfile).

## Struktura

```
apps/<app>/            # jedna aplikacja = jeden katalog
  kustomization.yaml   # punkt wejścia: kubectl apply -k apps/<app>
  deployment.yaml
  service.yaml
  ingress.yaml         # Ingress z ingressClassName: tailscale
helmfile.yaml          # pakiety Helm (operatory, charty)
values/                # wartości chartów (bez sekretów!)
```

## Konwencja dostępu (Tailscale)

Każda aplikacja dostaje **własny hostname** w tailnecie — bez subpaścia.
Nazwa MagicDNS bierze się z pierwszej etykiety `spec.tls.hosts` w Ingressu:

| aplikacja | Ingress `tls.hosts` | adres (MagicDNS)             |
|-----------|---------------------|------------------------------|
| kokoro    | `kokoro`            | `https://kokoro.<tailnet>.ts.net` |

TLS (Let's Encrypt) i MagicDNS są provisionowane automatycznie przez
operator Tailscale — nic nie konfigurujemy ręcznie.

Wzorzec do skopiowania dla nowej aplikacji: `apps/kokoro/`.
Uwaga: anotacja `tailscale.com/hostname` działa tylko dla Service'ów;
dla Ingressa hostname ustawia się **wyłącznie** przez `tls.hosts`.

Wymagania tailnetu (konsola → `console.tailscale.com/admin/dns`):
- **MagicDNS** włączone
- **HTTPS Certificates → Enable HTTPS** włączone (bez tego operator
  zgłasza `HTTPSNotEnabled` i nie provisionuje certyfikatu)

Ingress Tailscale serwuje **tylko HTTPS** — `http://` nie zadziała.
Certyfikat Let's Encrypt jest provisionowany przy pierwszym połączeniu,
więc pierwsze wejście bywa wolne albo zwraca timeout.

## Sekrety (poza repo)

W repo nie ma żadnych sekretów. Przed pierwszym uruchomieniem utwórz je ręcznie:

### 1. Tailscale OAuth client

W konsoli Tailscale: **Settings → OAuth clients** → nowy client z zakresem
`auth_keys:write` (oraz tagami zgodnymi z `values/tailscale-operator.yaml`,
domyślnie `tag:k8s-operator`). Następnie:

```sh
kubectl create namespace tailscale
kubectl -n tailscale create secret generic operator-oauth \
  --from-literal=client_id=tskey-client-... \
  --from-literal=client_secret=tskey-client-...
```

Chart, gdy blok `oauth` w values jest pusty, używa istniejącego Secretu
`operator-oauth` zamiast tworzyć własny.

## Wdrażanie

```sh
# 1. pakiety Helm (operator Tailscale) — sekret operator-oauth musi istnieć
helmfile sync

# 2. aplikacje
kubectl apply -k apps/kokoro
```

## Dodawanie nowej aplikacji

1. Skopiuj `apps/kokoro/` jako wzorzec.
2. Ustaw nazwę w `tls.hosts` (pierwsza etykieta = hostname w tailnecie).
3. `kubectl apply -k apps/<app>`.
4. Jeśli aplikacja jest pakietem Helm — dodaj release do `helmfile.yaml`
   i wartości do `values/`.
