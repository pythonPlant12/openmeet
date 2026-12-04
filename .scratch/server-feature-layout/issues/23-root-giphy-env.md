# Root: Giphy env in the root env example and both Compose files

Status: resolved
Blocked by: none
Repo: root

Spec: `.scratch/server-feature-layout/spec.md`

Section **Configuration**, user story 48 (root part; the server `.env.example` is in 12). Root commit after the existing docs commit.

## Comments

Merged as root `0804708`. Compose carries the Giphy URL defaults; production reads `GIPHY_API_KEY` from `openmeet-server/.env` via `env_file`. Ticket 12 server `.env.example` should note that Compose values override URLs set only in `openmeet-server/.env`.
