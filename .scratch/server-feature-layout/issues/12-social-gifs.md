# Server: social/gifs feature

Status: resolved
Blocked by: 05
Repo: openmeet-server

Spec: `.scratch/server-feature-layout/spec.md`

Feature `social/gifs` as listed in **Layout** → Features in `social`, with its tables from **Table ownership**. One server commit. If this feature owns tables, add its delete-user-data service and switch account deletion to call it. Includes **Configuration** Giphy items on the server side: `GIPHY_SEARCH_URL`/`GIPHY_MEDIA_URL` from env, 503 when missing, the module doc comment, and the server `.env.example`. User stories 46, 47.

## Comments

From ticket 23: in production Compose, `GIPHY_SEARCH_URL`/`GIPHY_MEDIA_URL` in the `sfu` `environment:` block override values set only in `openmeet-server/.env`; say so in the server `.env.example`.

Merged as server `eb91536`. Unconfigured Giphy: image route answers 503 before validating the GIF id. Redirect allowlist still https *.giphy.com only.
