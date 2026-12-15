# Flux on homelab

Flux watches **this folder** (`clusters/homelab` on `main` of [RAMTO/lab](https://github.com/RAMTO/lab)) and applies it to the k3s cluster. Everything else in the repo (`homepage/`, `linkding/`, `car-app/`, …) is still applied by hand with `kubectl`.

Lunara is the only app Flux deploys. A push to `lunara` `main` builds an image; Flux then commits the new tag into `lunara/deployment.yaml` and rolls the pod.

## What each file does

| Path | Who writes it | Role |
|---|---|---|
| `flux-system/` | `flux bootstrap` | Flux controllers + the GitRepository that clones this repo. Do not edit. |
| `lunara.yaml` | us | Flux `Kustomization`. Applies `./lunara` every 10 minutes. |
| `lunara-images.yaml` | us | Scans GHCR, picks the newest tag, commits it back to `lab`. |
| `../../lunara/deployment.yaml` | Flux, on the `image:` line | The running tag, plus the setter marker Flux is allowed to rewrite. |

The marker must stay on the image line. Without it, Flux will not change the file:

```yaml
image: ghcr.io/ramto/lunara:main-<12-char-sha>-<unix-ts> # {"$imagepolicy": "flux-system:lunara"}
```

## One-time install

Run this on the Ubuntu host that already has `kubectl` talking to k3s. Do it once.

```bash
curl -s https://fluxcd.io/install.sh | sudo bash
flux check --pre

# Classic PAT with repo scope, or a fine-grained token on RAMTO/lab:
# Contents read/write, Administration read/write (so bootstrap can add a deploy key), Metadata read.
# The token is only for this command. Revoke it after bootstrap succeeds.
export GITHUB_TOKEN=<token>

flux bootstrap github \
  --owner=RAMTO \
  --repository=lab \
  --personal \
  --private=false \
  --branch=main \
  --path=clusters/homelab \
  --read-write-key \
  --components-extra=image-reflector-controller,image-automation-controller

flux check
```

| Flag | Why |
|---|---|
| `--path=clusters/homelab` | Flux only syncs this folder. Other apps stay on `kubectl apply`. |
| `--read-write-key` | The git key can push. Image automation needs that to commit tag bumps. |
| `--components-extra=...` | Installs the image scanner and the controller that writes commits. |
| `--personal --private=false` | `RAMTO` is a user, and `lab` stays public. |

Bootstrap commits `flux-system/` and stores git credentials in Secret `flux-system` (namespace `flux-system`). Then pull on your laptop before editing this folder, so you do not overwrite that commit.

`ghcr.io/ramto/lunara` is public, so the image scanner does not need a registry pull secret.

## Git credentials (ongoing)

After bootstrap, Flux does **not** use `GITHUB_TOKEN`. It clones and pushes `lab` over SSH:

```text
ssh://git@github.com/RAMTO/lab
```

using Secret `flux-system`. The public half of that key must be a **deploy key** on `RAMTO/lab` with **Allow write access**.

If `ImageUpdateAutomation` fails with `ssh: unable to authenticate, attempted methods [none publickey]`, the secret has no usable private key (or GitHub does not have the matching deploy key). Recreate the pair on the homelab host:

```bash
ssh-keygen -t ed25519 -f "$HOME/.ssh/flux-lab" -N "" -C "flux-homelab-lab"
# paste ~/.ssh/flux-lab.pub into lab → Settings → Deploy keys, write access on

# flux does not expand ~
flux create secret git flux-system \
  --namespace=flux-system \
  --url=ssh://git@github.com/RAMTO/lab \
  --private-key-file="$HOME/.ssh/flux-lab" \
  --export | kubectl apply -f -

flux reconcile source git flux-system -n flux-system
flux reconcile image update lunara -n flux-system
```

The `kubectl apply` warning about `last-applied-configuration` is normal when replacing the bootstrap secret. Do not commit `flux-lab`. Do not delete the deploy key.

## Day-to-day: a Lunara change

1. Push to `lunara` `main`.
2. GitHub Actions builds `linux/amd64` + `linux/arm64` and pushes one tag:

   `ghcr.io/ramto/lunara:main-<12-char-sha>-<unix-seconds>`

   The timestamp is what Flux sorts on. A bare SHA is not ordered.
3. `ImageRepository` `lunara` lists GHCR tags (every 5m).
4. `ImagePolicy` `lunara` keeps tags matching `main-<hex>-<digits>` and picks the **largest timestamp**.
5. `ImageUpdateAutomation` `lunara` rewrites the marked `image:` line and pushes `lab` `main` as `fluxcdbot`, message `lunara: update image`.
6. `GitRepository` `flux-system` sees that commit (every 1m).
7. `Kustomization` `lunara` applies `./lunara` (every 10m).
8. The Deployment uses `strategy: Recreate` and `replicas: 1`, so the old pod is deleted before the new one starts. Expect a short gap (often a few seconds, longer if the node has to pull).

Force it instead of waiting on the intervals:

```bash
flux reconcile image repository lunara -n flux-system
flux reconcile image update lunara -n flux-system
flux reconcile kustomization lunara -n flux-system --with-source
kubectl -n lunara rollout status deployment/lunara
```

Check status:

```bash
flux get sources git
flux get kustomizations
flux get images all
flux get image policy lunara
flux get image update automation lunara
```

A healthy automation run leaves a `fluxcdbot` commit on `lab` `main`. If the Deployment tag already matches the newest GHCR tag, Flux does not commit again.

Manual edits under `lunara/` (ingress, resources, probes) still go through the same `Kustomization`. Only the `image:` line is meant to be rewritten by the bot. Pull before you edit `deployment.yaml`, or you will fight the bot's last commit.

## Adding another app later

1. Keep publishing sortable tags: `main-<12-char-sha>-<unix-seconds>`.
2. Add `clusters/homelab/<app>.yaml`, a Flux `Kustomization` with `path: ./<app>`.
3. Add `clusters/homelab/<app>-images.yaml` (`ImageRepository`, `ImagePolicy`, `ImageUpdateAutomation`) pointed at that image and `path: ./<app>`.
4. Put the setter on the Deployment image line: `# {"$imagepolicy": "flux-system:<policy-name>"}`.
5. Commit and push `lab`. Flux applies this folder itself; you do not `kubectl apply` these Flux objects by hand after bootstrap.

Apps you do not add here stay on `kubectl apply`.
