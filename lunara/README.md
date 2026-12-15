# Lunara (k3s)

Moon calendar UI — static nginx image from **`ghcr.io/ramto/lunara`** (built in [RAMTO/lunara](https://github.com/RAMTO/lunara)). Stateless: no PVC; city data is in the image, birth details stay in the browser.

## Apply

```bash
kubectl apply -f namespace.yaml
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl apply -f ingress.yaml
```

## URL

**https://lunara.lab.dobreff.net** — covered by wildcard `*.lab.dobreff.net`. After creating this namespace, re-run **`../tls/issue-cert.sh`** so `lab-dobreff-net-tls` is copied into `lunara` (or copy the secret manually).

## Image tag

Production tags look like `sha-aae86d825d1c` (12-char git SHA). Update `deployment.yaml` when GitHub Actions publishes a new image, or wire Flux later to bump automatically.

```bash
kubectl set image deployment/lunara lunara=ghcr.io/ramto/lunara:sha-NEW_TAG -n lunara
```

## Private image

If the GHCR package is private, create a pull secret and uncomment `imagePullSecrets` in `deployment.yaml`:

```bash
kubectl create secret docker-registry ghcr-pull \
  --namespace lunara \
  --docker-server=ghcr.io \
  --docker-username=YOUR_GH_USER \
  --docker-password=YOUR_PAT
```