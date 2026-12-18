# nginx release branches: Mainline vs Stable

This project builds the **Mainline** branch of nginx. This note records what the
official nginx documentation says about the two branches, so the choice is
documented in the repository.

Source: <https://docs.nginx.com/nginx/admin-guide/installing-nginx/installing-nginx-open-source/#stable-and-mainline-versions>
(retrieved 2026-12-18)

## Mainline version

> Mainline version (also Mainline release, Mainline branch) is the latest
> development version, updated approximately every 1 or 2 months, includes the
> latest features, bug fixes and security fixes. This version is recommended for
> production unless your organization has strict requirements for stability, in
> which case the stable version might be the better choice. The Mainline version
> always has an odd middle number, for example, 1.27.X.

## Stable version

> Stable version (also Stable release, Stable branch) is updated typically once
> a year or as needed for critical bug fixes or security fixes that are always
> backported from the Mainline version. This version is recommended for
> environments with strict requirements for stability. The Stable version is
> always even-numbered, for example, 1.28.X.

## Version numbering at the time of writing

From <https://nginx.org/en/download.html> (retrieved 2026-12-18):

- Mainline version: `nginx-1.31.11`
- Stable version: `nginx-1.30.9`
- Legacy versions: `1.28.3`, `1.26.3`, `1.24.0`, ...

## What this means for this repository

- Mainline carries the latest security fixes first; Stable receives those fixes
  backported later.
- Mainline has an **odd** middle number (`1.31.x`), Stable has an **even** one
  (`1.30.x`).
- We track Mainline: `NGINX_VER` in `version.conf` is bumped to the latest
  Mainline release, and each release is tagged `v${NGINX_VER}_b${NGINX_REL}`.
