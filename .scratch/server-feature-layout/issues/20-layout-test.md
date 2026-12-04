# Server: static layout test

Status: resolved
Blocked by: 19
Repo: openmeet-server

Spec: `.scratch/server-feature-layout/spec.md`

Testing Decisions → the static layout test. User story 17. Server commit 8 (last).

## Comments

Noun-file exceptions so far: auth/jwt.rs, social/link_previews/fetcher.rs, social/gifs/giphy.rs, social/users/avatars.rs, social/users/deletion.rs, rooms/history/recorder.rs (check the tip for more).

More noun files from 09: social/groups/access.rs, codes.rs, paging.rs. Also messages/attachments (nested feature), conversations/shared_media (nested). Verify the full list at the tip.

From 19: admin contains only mod.rs, routes.rs, handlers.rs, serializers.rs (no extractors.rs; AdminUser lives in auth/extractors.rs because only auth constructs it).

Merged as server `a66eb5f`. syn 2 added as dev-dependency.
