# 05: Profile addresses

**What to build:** Every profile has its own address. Opening someone's profile pushes `/account/<nickname>`, and that link opens the profile in the workspace pane, also after a reload or when shared. My own settings are at `/account/me`; `/account` and my own nickname redirect there. An unknown nickname shows "Profile not found". Back closes a profile I opened from the workspace. All of these require sign-in. The server gets a lookup by nickname that returns the existing profile shape plus the viewer's relationship to that person.

**Blocked by:** None (can start immediately)

**Status:** resolved

- [x] The server returns a profile by nickname to signed-in users, including the relationship (none, request sent, request received, friends), and 404 for an unknown nickname
- [x] Opening a profile from the workspace changes the address to `/account/<nickname>`
- [x] Loading `/account/<nickname>` directly opens that profile in the workspace pane
- [x] `/account` and `/account/<own nickname>` redirect to `/account/me`, which shows the user's own settings
- [x] An unknown nickname shows "Profile not found"
- [x] Back closes the profile and returns to the previous route
- [x] Signed-out visitors are sent to sign in first
- [x] E2E covers the deep link with a reload, both redirects, and "Profile not found"

Spec: `../spec.md`. Terms: `GLOSSARY.md`.

## Comments

- Opening your own profile from inside the workspace keeps the profile dialog and the current address instead of navigating to `/account/me` (deliberate).
- Resolved on nikita/workspace-polish: client fccbca5, server fa245b4
