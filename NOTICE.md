# NOTICE: Edge Cloud Browser template

## Base image and its components

The service is built `FROM ghcr.io/linuxserver/msedge:158.0.4370.45-1-ls219@sha256:70b921cd4857dacaca4d81fd7468ca04215c877fa3405a4c97179cd5449a725a` (built 2026-11-26). The image is used as published by linuxserver.io. This repository contains no copy of its source files.

| Component | Source | License | How it is used |
|---|---|---|---|
| linuxserver.io `msedge`, release `158.0.4370.45-1-ls219` | https://github.com/linuxserver/docker-msedge | GPL-3.0 (image build files) | Base image (`FROM`), unmodified except for the build-time edits listed below |
| linuxserver.io baseimage-selkies (debiantrixie) | https://github.com/linuxserver/docker-baseimage-selkies | GPL-3.0 | Layers of the base image: s6 service definitions, `init-nginx`, `/defaults/default.conf`, the labwc Wayland session |
| Selkies | https://github.com/selkies-project/selkies | MPL-2.0 | Streaming server and web client, in the base image |
| s6-overlay | https://github.com/just-containers/s6-overlay | ISC | Process supervision, started by `railway-start` |
| catatonit | https://github.com/openSUSE/catatonit | GPL-2.0-or-later | Container init and subreaper (`ENTRYPOINT`) |
| Microsoft Edge stable 158.0.4370.45 for Linux | Microsoft's package repository (packages.microsoft.com), installed by the linuxserver.io image build | Proprietary, Microsoft software license terms | In the base image, unmodified. Not redistributed by this repository; Railway pulls the published linuxserver.io image |
| Debian 13 packages (labwc, nginx, PulseAudio, Mesa and others) | https://packages.debian.org/trixie/ | each package's own license | In the base image |

### GPL notes

- The GPL parts of the base image stay under their licenses; their source is published at the repositories above.
- **Modified files:** at build time, `services/browser/patch-image.sh` edits `/defaults/default.conf` (from docker-baseimage-selkies: basic auth on, an Origin check, anti-framing headers, a `/healthz` location) and `/etc/nginx/nginx.conf` (2 worker processes, error log on stderr). The script and the snippets `nginx-origin-map.conf` and `nginx-server-hardening.conf` are the complete record of these changes.
- The files written for this template (`Dockerfile`, `railway-start.sh`, `pkg-restore.sh`, `patch-image.sh`, the nginx snippets and the documentation) come from our own Chromium Cloud Browser template (`baranberkay96/chromium-browser-railway`) and are offered under GPL-3.0-or-later. Changes: base image, default user `edge`, `EDGE_CLI` instead of `CHROME_CLI`, title.

## Upstream files checked (2026-11-30, read only)

`Dockerfile`, `root/usr/bin/microsoft-edge`, `root/defaults/autostart_wayland` and the README of docker-msedge at release `158.0.4370.45-1-ls219`; GHCR index digest.

## Market templates

`edge`, `microsoft-edge-browser-in-the-cloud`, `microsoft-edge` (Railway marketplace): read for topology only (all use floating tags and the image's own optional password). Nothing was copied.

## Names, trademarks and affiliation

Microsoft and Microsoft Edge are trademarks of Microsoft Corporation. They are used only to name the software this template runs (referential use). No Microsoft logo is used; the listing icon is a generic globe from homarr-labs/dashboard-icons (Apache-2.0). This is a community template, not affiliated with or endorsed by Microsoft, linuxserver.io, the Selkies project or Railway.
