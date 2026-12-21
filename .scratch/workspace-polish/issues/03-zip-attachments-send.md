# 03: Zip attachments send

**What to build:** A chat member can send a zip file within the attachment size limit. Recipients see it as a file card and can download it. Start by reproducing the failure and finding the root cause: a missing or vendor-specific content type such as `application/x-zip-compressed`, a client-side filter, or a proxy upload limit.

**Blocked by:** None (can start immediately)

**Status:** resolved

- [x] The root cause is identified and written in the commit message
- [x] A zip file sends from the file picker and by drag and drop
- [x] A received zip shows as a file card and downloads with its original name
- [x] A zip is always served as a download, never inline
- [x] A file over the size limit shows a clear error
- [x] An E2E test or a server unit test covers the corrected path

Spec: `../spec.md`. Terms: `GLOSSARY.md`.

## Comments

- Resolved on nikita/workspace-polish: client 93f0447 (merge), e68ff89 (follow-up fix)
- Root cause: the chat had no drop target, so a dragged zip was handled by the browser (downloaded) instead of attached. The file picker upload already worked; the server and the proxy accept zips up to the 25 MB limit. A non-PDF file card also needed two presses to download.
- In-room chat (ticket 12): attachments are enabled in the call panel, and the drop target works there (checked with a one-off E2E run: drop, send, one-press download). The call chat loader did not return its load promise, so the one-press download needed a second press in a call; fixed in e68ff89.
- Follow-up outside this spec: the native Tauri app may block HTML file drops (`dragDropEnabled` is on by default).
