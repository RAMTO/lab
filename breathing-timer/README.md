# Breathing Timer (k3s)

Simple breathing timer — static nginx image from **`ghcr.io/ramto/breathing-timer`**.

## Apply

```bash
kubectl apply -f namespace.yaml
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl apply -f ingress.yaml
```

## URL

**https://timer.lab.dobreff.net** — covered by wildcard `*.lab.dobreff.net`. After creating this namespace, re-run **`../tls/issue-cert.sh`** so `lab-dobreff-net-tls` is copied into `breathing-timer` (or copy the secret manually).

## Private image

```bash
kubectl create secret docker-registry ghcr-pull \
  --namespace breathing-timer \
  --docker-server=ghcr.io \
  --docker-username=RAMTO \
  --docker-password="$(gh auth token)"
```
