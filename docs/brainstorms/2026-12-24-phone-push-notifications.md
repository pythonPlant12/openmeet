---
date: 2026-12-24
topic: phone-push-notifications
status: not started
---

# Push Notifications That Wake a Closed Phone App

Input for the next session, on its own branch directly after message formatting and editing. The goal is agreed. The design below is a proposal.

## Goal

A phone with OpenMeet closed or suspended still tells its user about:

- new messages
- edited messages, once per message until it is read, and only if the user had read the original
- a meeting started from one of their groups
- a direct call, which must ring like a phone call

## Why It Does Not Work Today

Notifications come from the running app: the server sends a `SocialAlert` over the live events connection (`openmeet-server/src/social/events/`), and the client shows it (`openmeet-client/src/services/system-alerts.ts`). iOS and Android stop that connection soon after the app leaves the screen. Only Apple's and Google's push services can wake it.

## What Must Exist First

- A paid Apple Developer account. Push and VoIP push are not available to a free one.
- A Firebase project for Android.
- Their keys as server secrets. They never go in the repository.

A real iPhone can already run the development app by cable with `pnpm dev:ios-device`, but not receive push without the paid account.

## Proposed Design

| Event | iOS | Android |
|-------|-----|---------|
| Message, edit | APNs alert | FCM |
| Group meeting started | APNs alert, time-sensitive | FCM, high priority |
| Direct call | PushKit VoIP push, shown by CallKit | FCM, high priority, with a full-screen call notification |

- **Devices**: a table with one row for each signed-in device: user, platform, push token, last seen. Signing out deletes the row, and so does a push service that rejects the token.
- **Sending**: `SocialAlert` is already the payload for one alert, so a push sender takes the same value. It needs a queue with retries, similar to email delivery.
- **Calls on iOS**: iOS ends an app that receives a VoIP push and does not report a call to CallKit at once. The native code must do that before the web part loads.
- **Ending a ring**: when the call is answered elsewhere, declined, or cancelled, every other ringing device must stop.

## Open Questions

- Does the push carry the message text, or only "New message", with the text loaded on the phone? The first passes text through Apple and Google.
- Does a phone stay silent while the user is active on a desktop?
- Does each conversation get a mute setting now? Push makes noisy groups more disturbing.
- Does a group meeting ring like a call or arrive as a notification?
- Does the web app get Web Push in the same work or later?
