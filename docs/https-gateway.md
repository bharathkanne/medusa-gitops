# Medusa HTTPS Gateway on OCI Minikube

```mermaid
flowchart LR
    Browser -->|HTTPS 443| Edge[VM Nginx and Certbot certificate]
    Browser -->|HTTP 80| Edge
    Edge -->|HTTP NodePort 32198| HTTP[Envoy HTTP listener]
    Edge -->|Verified TLS NodePort 32444| HTTPS[Envoy HTTPS listener]
    HTTP -->|Exact ACME challenge path| Solver[cert-manager solver]
    HTTP -->|301| Browser
    HTTPS -->|Medusa paths| Backend[medusa-server port 9000]
    HTTPS -->|Storefront paths| Store[medusa-storefront port 8000]
```

DuckDNS points `medujsa.duckdns.org` to OCI public IP `129.203.31.244`. Nginx owns public ports 80 and 443. The Envoy Service uses fixed NodePorts on the private Docker Minikube node (`192.168.49.2`) so it needs neither a cloud load balancer nor a `minikube tunnel` process. `externalTrafficPolicy: Local` fits the single-node cluster. If the Minikube profile is recreated, check `minikube ip` and the Docker bridge address before reinstalling the Nginx vhost. Keep the `ClientTrafficPolicy` trust range restricted to the VM's Docker bridge address (`192.168.49.1/32` on this host).

Nginx presents the existing public Certbot certificate. It opens a second TLS connection to Envoy, sends the public hostname as SNI, and verifies the Gateway certificate against Rocky's system CA bundle. The upstream verification depth supports the Let's Encrypt cross-signed chain. The Gateway terminates TLS and routes `/app`, `/admin`, `/store`, `/auth`, `/health`, `/static` and `/hooks` to Medusa. It redirects `/` to `/dk` and sends the other HTTPS paths, including the Next.js assets, to the storefront. PostgreSQL and Redis use headless ClusterIP Services.

Both ACME issuers attach temporary solver routes to the Gateway's `http` listener. Their exact challenge paths take precedence over the catch-all redirect. cert-manager manages the account keys and certificate Secrets in Kubernetes. The HTTPS listener references only `medusa-tls`, issued by the production issuer. The host's Certbot nginx authenticator uses its own temporary HTTP challenge handler and renewal timer. The two TLS endpoints renew independently. [cert-manager HTTP-01 Gateway solver](https://cert-manager.io/docs/configuration/acme/http01/)

Medusa supplies the CORS headers. The public HTTPS origin is allowed for Store, Admin and Auth, alongside the existing local origins for Store and Auth. The current storefront image uses the public Medusa endpoint for its region lookup and its `/dk/store` readiness probe exercises that lookup. The backend route works independently of storefront readiness. CORS settings are read when the Medusa server starts, so changes to the ConfigMap need a rolling restart.

## Component and Argo CD ownership

| Component | Observed pin | Ownership |
| --- | --- | --- |
| Minikube Kubernetes | `v1.37.0` | VM Minikube profile |
| Gateway API | `v1.6.1` standard CRDs | Existing cluster prerequisites |
| Envoy Gateway | `gateway-helm` `v1.10.1` | Existing Helm release `eg` in `envoy-gateway-system` |
| cert-manager | `v1.22.0` | Existing Helm release `cert-manager` in `cert-manager` |
| Argo CD | `v3.6.7` | Existing Argo CD installation |

The Envoy Gateway Helm release has `crds.enabled: false`, with both Gateway API and Envoy Gateway CRDs already installed. The cert-manager release has `crds.enabled: true` and `config.gatewayAPI.enabled: true`. Keep the existing controller releases and namespaces when reconciling the Argo applications. [Envoy Gateway compatibility matrix](https://gateway.envoyproxy.io/news/releases/matrix/) · [cert-manager supported releases](https://cert-manager.io/docs/releases/)

`argocd/medusa-gateway.yaml` owns the Kustomize resources in `apps/gateway`. `medusa-dev` continues to own the backend CORS ConfigMap. `storefront-dev` owns the storefront. Generated Envoy Services and ACME solver resources are reconciled by their controllers.

For an unpublished rollout, use the Argo CD CLI in core mode with an Argo CD namespace context and the kustomize version used by the repo server. Pause automatic reconciliation for the applications with local changes. Bootstrap the Gateway Application with `.spec.syncPolicy.automated.enabled=false`, then run the following commands from the repository root. The selective Medusa sync applies just the ConfigMap.

```bash
argocd app sync medusa-gateway --core --local "$PWD/apps/gateway" --local-repo-root "$PWD"
argocd app sync medusa-dev --core --local "$PWD/apps/medusa/overlays/dev" \
  --local-repo-root "$PWD" --resource :ConfigMap:medusa-config
kubectl -n medusa-dev rollout restart deployment/medusa-server
kubectl -n medusa-dev rollout status deployment/medusa-server
```

After the approved changes are available on `main`, reapply the Application manifests and check the resulting source revision and health. The local sync operation can succeed while the GitHub source is still missing the Gateway path. [Argo CD local sync reference](https://argo-cd.readthedocs.io/en/stable/user-guide/commands/argocd_app_sync/)

```bash
kubectl apply -f argocd/medusa-gateway.yaml -f argocd/medusa-dev.yaml
kubectl -n argocd get applications
```

On this VM, deploy `ops/nginx/medusa.conf` to `/etc/nginx/conf.d/medusa.conf` after the Gateway HTTPS NodePort serves a trusted certificate. Back up the existing vhost, run `sudo nginx -t`, and reload Nginx only if validation succeeds. Leave the other vhosts in place.

## Verification

```bash
host=medujsa.duckdns.org
node=$(minikube ip)

dig +short A "$host"
kubectl get gatewayclass medusa-gateway-class
kubectl -n medusa-dev get gateway,httproute,certificate,order
kubectl -n envoy-gateway-system get svc -l gateway.envoyproxy.io/owning-gateway-name=medusa-gateway
kubectl -n medusa-dev get deployments,svc,pvc

curl -fsS --connect-to "$host:443:$node:32444" "https://$host/health"
curl -sSI "http://$host/health"
curl -fsS "https://$host/health"
curl -fsS -o /dev/null -w 'Admin %{http_code}\n' "https://$host/app/"
curl -fsS -o /dev/null -w 'Storefront %{http_code}\n' "https://$host/dk/store"

for origin in "https://$host" https://cors-check.invalid; do
  curl -sS -i -X OPTIONS "https://$host/store/regions" \
    -H "Origin: $origin" \
    -H 'Access-Control-Request-Method: GET' \
    -H 'Access-Control-Request-Headers: x-publishable-api-key'
done

for endpoint in "$host:443" "$node:32444"; do
  openssl s_client -brief -connect "$endpoint" -servername "$host" \
    -verify_hostname "$host" -verify_return_error </dev/null
done

sudo nginx -t
sudo certbot renew --cert-name "$host" --dry-run --non-interactive
curl -fsS -o /dev/null -w 'SonarQube %{http_code}\n' https://medusa-sonar-example.duckdns.org/
```

Expect `Programmed=True` and `ResolvedRefs=True` for both Gateway listeners and `Accepted=True` and `ResolvedRefs=True` for each route. Both ACME Certificates should be Ready. An allowed Store preflight must return `Access-Control-Allow-Origin` for the supplied origin. The denied origin should receive no such header. Verify Admin sign-in using an existing test account and confirm the authenticated profile loads. Keep credentials and returned tokens out of command histories and run logs.

On January 2, 2027, the public redirect returned `301` and the health, Admin, storefront and SonarQube URLs returned `200`. The public Admin login and the authenticated `/admin/users/me` request both returned `200`. TLS 1.3 and hostname verification passed on both TLS endpoints. The public Certbot certificate expires March 19, 2027 UTC and Envoy's production certificate expires April 2, 2027 UTC. Both ACME orders reached `valid`, and the host Certbot renewal dry run succeeded. The existing PostgreSQL and Redis PVC names, UIDs and bound volumes matched the pre-change inventory.

## Rollback

To roll back only CORS, revert the `STORE_CORS` change in Git or selectively sync the prior approved ConfigMap through `medusa-dev`. Restart the Medusa server and verify `/health` and the expected CORS headers.

To revert the edge cutover, first pause Gateway automation if enabled. The pre-cutover vhost used loopback port forwards. Bring them up under the Minikube context in two VM sessions and keep them running for the rollback. The original forwards were stopped at the start of this rollout.

```bash
kubectl -n medusa-dev port-forward svc/medusa-server 9000:9000 --address 127.0.0.1
kubectl -n medusa-dev port-forward svc/medusa-storefront 8000:8000 --address 127.0.0.1
```

On this VM, the backup `medusa.conf.before-cutover` preserves the working ACME exception as well as the legacy HTTPS routes. The original unmodified vhost is `medusa.conf.before` in the same directory. Restore the validated fallback first, then check the public backend and storefront.

```bash
backup=/home/rocky/.medusa-gateway-rollout.19AqoXYO
sudo cp -a "$backup/medusa.conf.before-cutover" /etc/nginx/conf.d/medusa.conf
sudo nginx -t && sudo systemctl reload nginx
curl -fsS https://medujsa.duckdns.org/health
curl -fsS -o /dev/null https://medujsa.duckdns.org/dk/store
```

Keep the Gateway HTTP listener reachable for cert-manager renewals while the fallback is active. If a Kubernetes routing rollback is also necessary, use the previous approved Gateway manifests or the snapshots in the same backup directory. Revert the affected listeners, routes or policy through Argo CD once the Git revision is available. Keep the existing Certificate Secrets, issuer account Secrets, database credentials and bound volumes in place.
