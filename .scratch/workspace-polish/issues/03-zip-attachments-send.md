# 03: Zip attachments send

**What to build:** A chat member can send a zip file within the attachment size limit. Recipients see it as a file card and can download it. Start by reproducing the failure and finding the root cause: a missing or vendor-specific content type such as `application/x-zip-compressed`, a client-side filter, or a proxy upload limit.

**Blocked by:** None (can start immediately)

**Status:** ready-for-agent

- [ ] The root cause is identified and written in the commit message
- [ ] A zip file sends from the file picker and by drag and drop
- [ ] A received zip shows as a file card and downloads with its original name
- [ ] A zip is always served as a download, never inline
- [ ] A file over the size limit shows a clear error
- [ ] An E2E test or a server unit test covers the corrected path

Spec: `../spec.md`. Terms: `GLOSSARY.md`.
