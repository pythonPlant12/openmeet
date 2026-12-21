# 05: Profile addresses

**What to build:** Every profile has its own address. Opening someone's profile pushes `/account/<nickname>`, and that link opens the profile in the workspace pane, also after a reload or when shared. My own settings are at `/account/me`; `/account` and my own nickname redirect there. An unknown nickname shows "Profile not found". Back closes a profile I opened from the workspace. All of these require sign-in. The server gets a lookup by nickname that returns the existing profile shape plus the viewer's relationship to that person.

**Blocked by:** None (can start immediately)

**Status:** ready-for-agent

- [ ] The server returns a profile by nickname to signed-in users, including the relationship (none, request sent, request received, friends), and 404 for an unknown nickname
- [ ] Opening a profile from the workspace changes the address to `/account/<nickname>`
- [ ] Loading `/account/<nickname>` directly opens that profile in the workspace pane
- [ ] `/account` and `/account/<own nickname>` redirect to `/account/me`, which shows the user's own settings
- [ ] An unknown nickname shows "Profile not found"
- [ ] Back closes the profile and returns to the previous route
- [ ] Signed-out visitors are sent to sign in first
- [ ] E2E covers the deep link with a reload, both redirects, and "Profile not found"

Spec: `../spec.md`. Terms: `GLOSSARY.md`.
