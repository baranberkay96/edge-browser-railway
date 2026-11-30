# Microsoft Edge 158 Cloud Browser: Railway template spec

## Listing

| Field | Value |
|---|---|
| Name | **Microsoft Edge 158 Cloud Browser** |
| Description | Microsoft Edge streamed to a tab, with a login and a saved profile. (67 chars) |
| Category | Other |
| Icon | generic globe, `https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/globe.svg` (no Microsoft logo) |
| Repo | `baranberkay96/edge-browser-railway` |

## Name and trademark choice

"Microsoft Edge" is used only referentially, to name the software that runs (Microsoft's trademark guidance allows accurate reference to its products; it does not allow use of its logos or implying endorsement). The listing therefore uses a generic globe icon, the README/NOTICE carry a non-affiliation statement, and say that Edge is proprietary freeware used under Microsoft's license terms. Market templates `edge`/`microsoft-edge` use the same name.

## Base market templates (checked 2026-11-30)

| Code | Deploys | Stack | Problems |
|---|---|---|---|
| `microsoft-edge` | 677 | `ghcr.io/two-workspaces/edge:97c0af8` | third-party image |
| `edge` | 182 | `ghcr.io/linuxserver/msedge:latest` | floating tag; s6 `/init` cannot run as non-PID 1 on Railway; optional password |
| `microsoft-edge-browser-in-the-cloud` | 87 | `linuxserver/msedge:latest` | same |

## Improvements

Same design as our Chromium 156 Cloud Browser (`117-chromium-browser`): s6 brought up without PID 1, nginx basic auth always on (fail-closed password), Origin check, `/healthz`, 1 GiB shm, profile volume, `APT_PACKAGES` restore. Changes: base `ghcr.io/linuxserver/msedge:158.0.4370.45-1-ls219@sha256:70b921cd…725a` (pulled from ghcr.io directly), default user `edge`, `EDGE_CLI`.

## Resource estimate

Measured on the test deploy (2026-11-30): ~0.78 GB RAM after start with Edge open and no client connected; CPU spikes during Edge's first start, ~0 idle. A streaming session adds CPU for encoding (0.5-1.5 vCPU).

| Service | Idle RAM | Typical RAM | CPU |
|---|---|---|---|
| Browser | 0.8 GB | 1-2 GB with several tabs | ~0 idle, 0.5-1.5 vCPU while streaming |

Estimated cost: ≈ $8-15/month idle-to-light use. Minimum plan: Hobby recommended; Trial (1 GB) only for light browsing.

## Verification checklist

- [x] Build on Railway: all `patch-image.sh` anchors present in the msedge base; deploy SUCCESS.
- [x] `/healthz` 200; `/` anonymous 401, wrong password 401, generated password 200 (Selkies client page); cross-origin request 403.
- [x] Logs show the Wayland view created (Edge window) and Selkies serving.
- [x] `PASSWORD=abc` (8.29): deploy SUCCESS, "locked" warning, `abc` rejected (401).
- [ ] Interactive streaming session not opened (no browser automation with credentials in this run).
- [ ] Post-publish deploy: not run (publishing blocked by the workspace live-template limit).

## Open questions

- Compressed image size not measured; the linuxserver msedge image is similar to the chromium one (~1.2 GB compressed), under the 4 GB Trial cap.
- Microsoft's license terms for Edge govern use; the deployer accepts them by running Edge (there is no click-through in the Linux package).
