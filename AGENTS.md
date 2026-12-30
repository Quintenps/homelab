# AGENTS.md

Guidance for AI agents working in this homelab repo. See [README.md](README.md) for the purpose and hardware.

## Overview
- Single-node k3s cluster (host `apollo`, node label `kubernetes.io/hostname=apollo`).
- Everything is plain Kubernetes YAML wired together with Kustomize. There is no Helm and no build step.
- Renovate ([renovate.json](renovate.json)) automerges dependency and image updates via PR using semantic commits. Use semantic commit messages (`feat:`, `fix:`, `chore:`, `docs:`).

## Layout
- `apps/kustomization.yaml`: root, includes `beszel`, `default`, `media`.
- `apps/default/`: namespace `default`: `homepage` (nginx serving `index.html` from a ConfigMap) and `wireguard`.
- `apps/media/`: namespace `media`: `nzbget`, `sonarr`, `radarr`, `bazarr`, `qbittorrent`, `plex`, plus shared `storage-pv.yaml`/`storage-pvc.yaml`.
- `apps/beszel/`: namespace `beszel`: hub, plus `agent/` (a separate kustomization, deployed manually because it needs a Secret).
- `infrastructure/image-refresh/`: CronJob that restarts workloads to refresh images (see its README).

## Homepage (IMPORTANT)
All services are reached through the homepage at [apps/default/homepage/index.html](apps/default/homepage/index.html). **Whenever a service is added, removed, renamed, or its port changes, update `index.html` in the same change.**

- Each service is an `<a class="service-card <name>">` inside a category `<section>` (Library, Downloads, Media, Infrastructure). Add a new section only if no category fits.
- Required attributes: `data-service` (the k8s Service name), `data-port` (the Service port), and optionally `data-namespace` (defaults to `media`; set it for anything else, e.g. `beszel`). Also set `title` and the visible `service-name` and `service-port`.
- Add or remove the matching `.service-card.<name> { --service-accent: #...; }` CSS rule. Pick a muted accent colour consistent with the existing ones.
- Links resolve to `http://<service>.<namespace>.svc.cluster.local:<port>` in JS, so `data-service` and `data-namespace` must match the real Service `metadata.name` and `namespace`. When an app has several Services (e.g. qBittorrent), point the card at the web UI Service (`qbittorrent`, 8080), not the `LoadBalancer` one.
- `index.html` is delivered via `configMapGenerator` in the homepage `kustomization.yaml`; the ConfigMap name gets a content hash, so applying the kustomization rolls the pod automatically. Do not hand-edit the ConfigMap.
- Keep the card markup identical to the existing cards.
- Removing a service means removing its card, its CSS rule, and any category left empty.

## Adding a service
1. Create `apps/<namespace>/<name>/manifests.yaml` (PVC, Deployment, Service, in that order, separated by `---`), modelled on [radarr](apps/media/radarr/manifests.yaml).
2. Register it in that namespace's `kustomization.yaml`. The kustomization sets `namespace:`; `media` and `default` manifests also set it explicitly, while `beszel` manifests rely on the kustomization.
3. For `media` apps that need persistent config, add a hostPath PV in `apps/media/storage-pv.yaml` (`/data/services/<name>/config`, `Retain`, `ReadWriteOnce`). The PVC uses `storageClassName: ""` and `volumeName`. The host directory must exist and be writable by UID/GID 1000, so document creating it in the README. (`beszel` and `wireguard` instead use dynamically provisioned PVCs.)
4. Update the homepage (see above).
5. Document any manual host or secret steps in the README (see Bazarr in the root README, [apps/beszel/README.md](apps/beszel/README.md)).
6. If the namespace is new, add it to `apps/kustomization.yaml` and to the hardcoded `for namespace in default media beszel` loop in `infrastructure/image-refresh/image-refresh.sh`, and update that README. The ClusterRole is cluster-wide and needs no change.

## Removing a service
Remove its directory and its kustomization entry. Update the homepage. Remove its PV and PVC and any README sections that mention it. PVs use `Retain`, so tell the user that host data in `/data/services/<name>` and any leftover PV objects need manual cleanup.

## Manifest conventions
- Deployments: `replicas: 1`, `automountServiceAccountToken: false`, and `securityContext.allowPrivilegeEscalation: false` (WireGuard is the exception because it needs extra privileges; don't copy its security context).
- LinuxServer.io images take `PUID=1000`, `PGID=1000`, `TZ=Europe/Amsterdam`, and mount `/config`.
- Include `livenessProbe`, `readinessProbe`, and `startupProbe` where the app has a health endpoint.
- The default Service type is `ClusterIP`. Use `LoadBalancer` only when direct external access is needed (plex, beszel hub, wireguard, qbittorrent peer port).
- Images: LinuxServer.io and Beszel images use `:latest`, and the image-refresh CronJob restarts pods to pull updates, so keep `:latest` for those. Only images already pinned (e.g. `nginx` in homepage) are bumped by Renovate.
- SQLite-based apps (e.g. Bazarr) must keep config on local hostPath storage, not NFS.
- Never commit secrets. Create them with `kubectl create secret` and document the command (see the Beszel README).

## Validate before finishing
- If `kubectl` is installed, `kubectl kustomize apps` renders the whole tree. Also run `kubectl kustomize apps/beszel/agent` and `kubectl kustomize infrastructure/image-refresh` if you touched them. (`kubectl` may not be installed on the dev machine; say so rather than claiming validation passed.)
- `kubectl apply -k apps --dry-run=client` validates against the cluster API if one is available.
- Check by hand that `index.html` and the Service definitions agree.
- Do not run `kubectl apply` against the live cluster unless asked.

## Docs
Update the READMEs when you change behaviour they describe. `infrastructure/image-refresh/README.md` lists the namespaces it restarts.
