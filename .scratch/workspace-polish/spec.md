# Spec: Workspace polish

**Status:** ready-for-agent

## Problem Statement

Some things in OpenMeet are missing, and some do not work as I expect:

- When I move the active call to the popout or always-on-top window and come back, the call screen forgets its layout. The full screen view, grid or speaker layout, and my pin are lost.
- The poor-connection warning disappears when I switch to the full screen view, which is exactly when I am watching the call most closely.
- Zip files do not send in chats.
- Success, warning, and error toasts look alike, and a warning shows the error icon.
- On someone's profile, adding them as a friend is hidden behind the "more" button. The address bar shows `/dashboard` for every profile, so I cannot share or reload a profile link. My own settings are at `/account`, which does not say whose account it is.
- I cannot keep important conversations at the top of the conversations list, and the rows sit flush against each other.
- I cannot tell whether my message was sent, reached the other person, or was read.
- The app is always light, even when my device is in dark mode.
- The chat inside a room is a separate, throwaway chat. It loses every message when the room ends, it cannot send images or voice messages or use `/giphy`, and messages sent during a call never appear in the conversation the call started from.
- When a call lags, I cannot lower the quality of the video I receive. I can only lower what I send.

## Solution

- The call screen keeps its layout (full screen view, grid or speaker layout, and pin) for as long as the active call lasts, also through the popout and always-on-top window.
- The poor-connection warning shows in every call screen state: normal, full screen view, and popout (compact). The mini call shows a warning dot.
- Zip files send like any other file attachment.
- Toasts use Harbor colors for their kind: green for success, orange for warning, red for error, teal for info. Each kind has its own icon.
- A profile shows one prominent friend button that follows the relationship. Every profile has its own address: `/account/<nickname>`. My own settings are at `/account/me`.
- I can pin up to 5 conversations from the context menu. A **pinned conversation** stays at the top of the list with a pin icon. List rows have a 2px gap.
- My messages show a **message status**: sending, sent (one tick), delivered (two ticks), and read (two teal ticks). A failed send shows a red "!" with Retry.
- The app follows the system **appearance** by default. I can choose System, Light, or Dark from the profile menu on desktop or the navbar on mobile.
- The chat in a room is the real conversation chat in a room palette. A call uses the chat of the conversation it started from, so its messages stay in that conversation. A meeting has a kept **meeting chat** that belongs to the meeting's link: it continues each time the meeting is live, and I can read it afterwards from meeting history.
- I can set the room's own **call screen appearance** (Dark, Light, or Match app) in the meeting controls. Inside the room, it takes priority over the app's appearance.
- I can right-click any tile, including my own and a screen share, to choose its quality. For other people's video I choose what I receive (Auto, High, Medium, Low, or Video off). For my own camera and screen share I choose what I send.

## User Stories

### Call screen layout through the popout

1. As a participant in a call, I want the full screen view to still be on when I return from the popout window, so that I do not have to double-click again.
2. As a participant in a call, I want the grid or speaker layout I chose to come back when I return from the popout window, so that the call looks the way I left it.
3. As a participant in a call, I want my pin to come back when I return from the popout window, so that the person I chose still fills the large tile.
4. As a participant in a call, I want the same restore after the always-on-top window, so that both ways of floating the call behave alike.
5. As a participant in a call, I want a new call to start with the automatic layout, so that a layout from an earlier call does not carry over.
6. As a participant in a call, I want a pin on someone who has left to be dropped when I return, so that the large tile never shows an empty seat.

### Poor-connection warning

7. As a participant in a call, I want the poor-connection warning in the full screen view, so that I learn about lag while I watch the media.
8. As a participant in a call, I want a compact poor-connection warning in the popout window, so that I see it while the call floats over other apps.
9. As a participant in a call, I want a warning dot on the mini call, so that I notice lag while I chat in the workspace.
10. As a participant in a call, I want the warning to look the same and give the same reason in every state, so that I recognise it at once.
11. As a participant in a call, I want the warning to keep its place in the full screen view when the call controls hide, so that it stays visible.

### Attachments

12. As a chat member, I want to send a zip file, so that I can share a bundle of files in one message.
13. As a chat member, I want a received zip file to show as a file card that I can download, so that I can open it on my device.
14. As a chat member, I want a clear error when a file is over the attachment size limit, so that I know why it did not send.

### Toasts

15. As a user, I want success toasts to have a green check icon, so that I see at once that something worked.
16. As a user, I want warning toasts to have an orange warning icon, so that I can tell a warning from an error.
17. As a user, I want error toasts to have a red icon, so that failures stand out.
18. As a user, I want toast colors that match the Harbor palette in light and dark appearance, so that toasts feel part of the app.

### Profile

19. As a user looking at a stranger's profile, I want a prominent **Add friend** button, so that I can add them without opening the "more" menu.
20. As a user who sent a friend request, I want the button to read **Requested**, so that I know the request is waiting.
21. As a user who sent a friend request, I want to click **Requested** to cancel it, so that I can take back a request I sent by mistake.
22. As a user who received a friend request, I want **Accept** and **Decline** buttons on the requester's profile, so that I can answer it there.
23. As a user looking at a friend's profile, I want no friend button, so that the profile shows only the actions that matter (message, call).
24. As a user, I want the friend button to update immediately when the relationship changes, so that it is never out of date.
25. As a user, I want the address bar to show `/account/<nickname>` when I open someone's profile, so that I can copy and share the link.
26. As a user, I want a `/account/<nickname>` link to open that profile in the workspace, including after a reload, so that profile links work.
27. As a user, I want my own settings at `/account/me`, so that the address says whose account it is.
28. As a user, I want `/account` to redirect to `/account/me`, so that old bookmarks still work.
29. As a user, I want `/account/<my own nickname>` to redirect to `/account/me`, so that there is one address for my own account.
30. As a user, I want an unknown nickname to show "Profile not found", so that a stale link after a nickname change does not look broken.
31. As a signed-out visitor, I want a profile link to send me to sign in first, so that profiles are visible only to signed-in users.
32. As a user, I want Back to close a profile I opened from the workspace, so that profile URLs fit normal browser navigation.

### Pinned conversations

33. As a user, I want **Pin** in a conversation's context menu, so that I can keep it at the top of my list.
34. As a user, I want **Unpin** in a pinned conversation's context menu, so that I can return it to its normal place.
35. As a user, I want a pin icon on a pinned conversation, so that I can tell it is pinned.
36. As a user, I want pinned conversations above all others, newest pin first, so that the order is predictable.
37. As a user, I want pinned conversations at the top of every chat view and segment they belong to, so that pinning works wherever I look.
38. As a user, I want my pinned conversations on all my devices, so that my list looks the same everywhere.
39. As a user with 5 pinned conversations, I want **Pin** disabled with the hint "You can pin up to 5 chats", so that I know why I cannot pin more.
40. As a user, I want pinning to be only mine, so that other members do not see which conversations I pinned.
41. As a user who leaves a group, I want its pin to be removed, so that I do not have a pin I cannot use.
42. As a phone user, I want Pin and Unpin in the long-press menu, so that I can pin on mobile too.
43. As a user, I want a 2px gap between conversation rows, so that the list is easier to scan.

### Message status

44. As a sender, I want a clock on my message while it is sending or uploading, so that I know it has not left my device yet.
45. As a sender, I want one tick when the server has stored my message, so that I know it was sent.
46. As a sender, I want two grey ticks when the message has reached the other person's device, even if they have not opened the chat, so that I know it was delivered.
47. As a sender, I want two teal ticks when the other person has read my message, so that I know it was seen.
48. As a sender in a group, I want two ticks only when every other member has received my message, so that "delivered" means everyone.
49. As a sender in a group, I want teal ticks only when every other member has read my message, so that "read" means everyone.
50. As a sender in a meeting chat, I want delivered and read to count everyone else who was in the room when I sent the message, so that people who join later do not change it.
51. As a sender, I want the status on every message type (text, attachments, voice messages, GIFs, and replies), so that every message reports its state the same way.
52. As a sender, I want the ticks to update live without a reload, so that I see a message get read as it happens.
53. As a sender, I want a red "!" with Retry when a send fails, so that I can send it again.
54. As a reader, I want no ticks on other people's messages, so that the status is only on messages I sent.
55. As a sender, I want a message I sent while the recipient was offline to turn delivered when they come back online, so that the ticks reflect reality.

### Appearance

56. As a user, I want the app to follow my device's light or dark setting by default, so that it matches the rest of my system.
57. As a user, I want to choose System, Light, or Dark from the profile menu on desktop, so that I can override the system setting.
58. As a phone user, I want the same choice in the navbar's profile sheet, so that I can change it on mobile.
59. As a user, I want my choice kept on this device across reloads, so that I set it once.
60. As a user on System, I want the app to switch immediately when my device switches, so that it follows sunset changes.
61. As a user, I want every page in dark appearance (landing, sign-in, registration, password reset, workspace, dialogs, menus, toasts, and the media viewer), so that no page flashes white.
62. As a user, I want the right appearance from the first frame, so that a dark-mode load does not flash light first.
63. As a user in dark appearance, I want readable contrast for hover, selected, and focus states, so that the Harbor interaction rules still hold.
64. As a native app user, I want the desktop app to follow the same appearance setting, so that it matches the web app.

### Call screen appearance

65. As a participant, I want to choose the call screen appearance (Dark, Light, or Match app) from the meeting controls, so that the room looks the way I like.
66. As a participant, I want Dark as the default call screen appearance, so that rooms keep today's look until I change it.
67. As a participant, I want the call screen appearance to cover the call screen, mini call, popout, meeting chat panel, and full screen view, so that the whole room looks consistent.
68. As a participant, I want the call screen appearance to take priority over the app's appearance only inside the room, so that the dashboard keeps its own appearance.
69. As a participant, I want the call screen appearance kept on this device, so that every room opens the way I set it.

### Chat in a room

70. As a participant in a call started from a direct chat, I want the room's chat to be that direct chat, so that messages sent during the call stay in the conversation.
71. As a participant in a call started from a group, I want the room's chat to be the group's chat, so that everyone in the group sees what was said during the call.
72. As a participant in a call, I want to see the conversation's earlier messages in the room's chat, so that I have context.
73. As a participant in a meeting, I want a meeting chat that is kept, so that messages are not lost when the meeting ends.
74. As a participant in a meeting, I want the same meeting chat each time that meeting's link is live, so that the conversation continues.
75. As a participant in a meeting, I want to see the meeting chat's earlier messages when I join, so that I can catch up.
76. As a guest in a meeting, I want to read and send in the meeting chat while I am in the room, so that I can take part without an account.
77. As a guest, I want to lose access to the meeting chat when I leave the room, so that a link I used once does not let me read it forever.
78. As a signed-in user who joined a meeting, I want to open its meeting chat from meeting history, so that I can find what was shared.
79. As a signed-in user, I want a meeting chat to be read-only outside a live meeting, so that it stays part of the meeting and does not become a second inbox.
80. As a user, I want meeting chats kept out of the conversations list, so that the list holds only my real conversations.
81. As a participant, I want images, videos, and files in the room's chat, so that I can share things during a call.
82. As a participant, I want voice messages in the room's chat, so that it can do everything the normal chat can.
83. As a participant, I want `/giphy` and the other chat commands in the room's chat, so that commands work everywhere.
84. As a participant, I want reactions and replies in the room's chat, so that I can respond to a message without interrupting the call.
85. As a participant, I want to open images and videos from the room's chat in the media viewer, so that I can look at them full size.
86. As a participant, I want message status ticks in the room's chat, so that I know my message was seen.
87. As a participant, I want the room's chat to open as a small panel on the call screen, so that I keep seeing the call.
88. As a phone user in a room, I want the room's chat to open as a sheet that I can expand, so that it fits a small screen.
89. As a participant, I want an unread count on the chat button while the panel is closed, so that I notice new messages.
90. As a participant, I want the room's chat in a room palette that follows the call screen appearance, so that it fits the call screen.

### Per-tile quality

91. As a participant with a lagging connection, I want to right-click another person's tile and choose Auto, High, Medium, Low, or Video off, so that I can reduce what I download.
92. As a participant, I want the same choices on a screen share tile, so that I can lower a heavy screen share.
93. As a participant, I want the quality options to show real heights (for example 1080p, 540p, 270p), so that I know what I am choosing.
94. As a participant, I want Auto as the default for every tile, so that small tiles use less bandwidth without my input.
95. As a participant on Auto, I want small tiles to get a lower layer and the large tile a higher one, so that quality follows what I can see.
96. As a participant on Auto, I want the layer to drop when my connection is poor, so that the call recovers.
97. As a participant, I want Video off to stop that tile's video while its audio continues, so that I can save the most bandwidth.
98. As a participant, I want my choice for a tile to last until I leave the call, so that it does not reset when the layout changes.
99. As a participant, I want my choice to affect only what I receive, so that others keep their quality.
100. As a participant, I want to right-click my own tile and choose my camera's send quality, so that I can reduce my upload.
101. As a participant, I want to right-click my own screen share and choose its send quality, so that I can reduce a heavy share.
102. As a phone user, I want the tile quality options in the tile's long-press menu, so that I can use them on mobile.
103. As a sender at 1080p, I want viewers to be able to get 1080p, so that a good connection still gets full quality.
104. As a sender, I want my chosen send quality to cap the highest layer, so that my choice still limits my upload.
105. As a participant, I want a quality switch to happen without a frozen or broken picture, so that changing quality is smooth.

## Implementation Decisions

### Call screen layout through the popout

- Call layout state (full screen view on or off, grid or speaker layout, pin) belongs to the active call, not to one mounted call screen. The call screen in the page, the popout, and the always-on-top window all read and write the same state, so returning restores it.
- The state is cleared when the active call ends. It is not kept across reloads.

### Poor-connection warning

- One poor-connection indicator, driven by the existing connection quality and reason from the WebRTC machine, has three forms: full (call screen and full screen view), compact (popout), and dot (mini call). The current banner rule stays: one banner at a time, joining, then reconnecting, then poor quality.

### Attachments

- The zip failure is a bug. Find the root cause first. Likely causes are an empty or vendor-specific content type from the browser (for example `application/x-zip-compressed`), a client-side filter, or a proxy upload limit. The content types served inline stay as they are; a zip is always served as a download.
- SVG stays unsupported as an image.

### Toasts

- Add Harbor tokens `--harbor-success` and `--harbor-warning`, each with a soft variant, in light and dark values, and expose them as Tailwind `harbor-*` colors. Error uses the existing `--harbor-danger` tokens. Info keeps the accent.
- The toast icon component gets a warning kind with its own icon, and every kind takes its color from those tokens.

### Profile

- Client routes: `/account/me` is the user's own account settings. `/account/:nickname` opens that person's profile in the workspace pane where profiles open today. `/account` and the user's own nickname redirect to `/account/me`. All of them require sign-in.
- Opening a profile from the workspace pushes `/account/<nickname>`. Closing it returns to the previous route.
- Server: a lookup of a user's profile by nickname for signed-in users. It returns the same profile shape as the existing profile lookup by ID, plus the relationship to the viewer (none, request sent, request received, friends). An unknown nickname returns 404.
- The friend button uses the existing friend request, cancel, accept, and decline endpoints. It updates from the existing live `Friends` refresh.

### Pinned conversations

- Schema: a per-user pin record (user, conversation, pinned time), unique per user and conversation. Pins are removed when the user leaves the conversation or the conversation is deleted.
- API, in the current verb style because the API redesign is deferred: pin and unpin a conversation for the current user. Pinning a sixth conversation is rejected with a clear error. The conversation list returns each conversation's pinned time for the current user.
- Sorting: pinned conversations first, by pinned time descending, then the existing order. This applies in every chat view and segment.
- Pinning or unpinning sends the existing live `Conversations` refresh to the user's other devices.
- The conversation context menu (right-click and long-press) gets Pin and Unpin. Pin is disabled at the limit with the hint. Pinned rows show a pin icon.
- Rows in the conversations list are separated by a 2px gap.

### Message status

- Schema: the per-user conversation read state gets a delivered sequence beside the existing read sequence.
- Delivered: when a member's client receives messages for a conversation (the conversation list or a message list), it reports the highest sequence it has received. The server raises that member's delivered sequence, but never lowers it.
- Read: unchanged. The existing mark-read endpoint raises the read sequence.
- The message list response includes, for the current user's view, the sequence through which all other members have received messages and the sequence through which all other members have read them (the minimum across the other members). The client derives each of its own messages' status from those two numbers. Sending and failed are client-only states.
- A change in another member's delivered or read sequence sends a live `Conversations` refresh to the sender, so the ticks update live.
- Meeting chat: each message keeps its recipients, meaning everyone else in the room when it was sent, guests included by their in-room identity. Delivered and read are tracked for each recipient. A message is delivered or read when all of its recipients have received or read it.
- One message status component renders the ticks on every message type in the chat thread.

### Appearance

- An appearance module (separate from the existing branding `useTheme`) holds the System, Light, or Dark preference in browser storage, with safe fallbacks when storage is unavailable. It applies Tailwind's `dark` class on the document root and follows `prefers-color-scheme` while on System. A small inline script in the HTML applies the class before the first paint.
- Every Harbor token, and every shadcn color variable that is still used, gets a dark value under the `dark` class. No component gets one-off dark colors.
- Desktop: an Appearance submenu with three radio items in the profile menu. Mobile: the same three choices in the navbar's profile sheet.
- The native app loads the same client, so it follows the same setting.

### Call screen appearance

- The call screen already restyles its content by redefining Harbor tokens in a scope. That scope becomes one of three: dark (today's values), light (the app's light values), or match app (no override). The choice is stored per device in the same appearance module and is set from the meeting controls.
- It covers the call screen, mini call, popout, meeting chat panel, and full screen view. The full screen view follows it.

### Chat in a room

- The in-room chat panel renders the conversation chat thread component with a room palette. The palette is a token scope that follows the call screen appearance, not a separate component. The current chat over signaling (its signaling messages, server handling, and client panel state) is removed. It is stored nowhere, so no messages are lost. The signaling contract changes in the server and client in the same change.
- Calls: the panel opens the conversation the call belongs to, through the existing conversation and message APIs.
- Meetings: a meeting chat is a conversation of a new kind, linked to one meeting room. It is created on first use and reused for every session of that room. It never appears in the conversations list.
- Meeting chat access: while a user is in the room, they can read and send. A signed-in user who has joined the room at least once can read it from meeting history, read-only outside a live session. Guests can read and send only while connected.
- Guests have no account, so the signaling join gives a connected guest a credential limited to that meeting chat. It expires when the guest leaves and allows only reading, sending, uploading, and marking read in that one meeting chat. Guest messages store the guest's display name and no account. This credential must not widen any other access (see the security constraint in `AGENTS.md`).
- Meeting history entries for meetings get an action that opens their meeting chat.
- All conversation chat features work in the panel: attachments, voice messages, media viewer, commands (including `/giphy`), reactions, replies, and message status.

### Per-tile quality (simulcast, see ADR 0003)

- Senders publish simulcast: a camera sends 3 layers (full, half height, quarter height), and a screen share sends 2 (full, half). The top layer equals the sender's chosen send quality, up to 1080p for a camera and up to the existing screen share maximum. The existing send-quality service sets the encodings of every layer.
- The SFU receives every layer and, for each receiver and each track, forwards only the layer the receiver selected. It forwards nothing when the receiver selected Video off. A layer switch takes effect on the next keyframe of the new layer, which the SFU requests with a picture loss indication. Do not hold room locks across WebRTC operations while switching.
- New signaling message from client to server: set the receive layer for one participant's camera or screen share (high, medium, low, or off). The server and client signaling contracts change together.
- Auto is resolved on the client. The client knows each tile's rendered size and its own connection quality, and it sends the concrete layer to the SFU. It re-resolves when the layout or the connection quality changes.
- The tile context menu (right-click and long-press) shows receive quality for other people's tiles and the existing send-quality options for the user's own camera tile and screen share. Each option shows its real height.
- The choice for each tile lasts until the user leaves the call.

## Testing Decisions

- Test external behavior only: what a user sees, what the server returns, and what media actually arrives. Never assert on internal state.
- **Playwright E2E against the dev stack is the primary seam**, with two or three browser contexts where needed:
  - Profile: deep link and reload of `/account/<nickname>`, both `/account/me` redirects, "Profile not found", and the friend button cycle (Add friend, Requested, cancel, Accept, Decline) between two users.
  - Pinned conversations: pin, unpin, pin icon, top position across chat views and segments, the 5-pin limit hint, and persistence after a reload.
  - Message status: one tick, two grey ticks, then two teal ticks for a direct chat, a group (teal only after every member reads), and a meeting chat, with a text message and an attachment.
  - In-room chat: a message sent in a call appears in the conversation; a meeting chat survives leaving and rejoining the same link; a guest can read and send; reopened from meeting history, it is read-only.
  - Zip upload sends and downloads.
  - Appearance: switching and persistence after a reload. Call screen appearance overrides the app's appearance only inside the room.
  - Simulcast: extend the multi-participant media test. Choosing Low on a tile lowers the inbound frame height reported by `getStats`, and Video off stops inbound video while audio continues.
- **Client component and composable tests (second seam)**, only where E2E cannot reach or would be flaky:
  - Call layout state survives the popout round trip. Playwright cannot drive the Document Picture-in-Picture window. Prior art: the call layout state composable test.
  - The poor-connection indicator in the full screen view, popout, and mini call. Prior art: the mini call and call top bar tests.
  - Toast icon and color for each kind. Prior art: the toast store test.
  - Tile menu quality options for own and other tiles, and Auto resolution from tile size and connection quality, as a pure function. Prior art: the participant tile and video quality tests.
- **Server pure unit tests (third seam)**, for the rules only:
  - Message status aggregation across the other members, and across a meeting chat message's recipients.
  - The pin limit.
  - SFU layer forwarding: the selected layer is forwarded, Off forwards nothing, and a switch waits for a keyframe. Prior art: the existing room tests.
- The 2px gap is not tested, because it is purely visual.
- Gates: client type-check, lint, unit and browser tests, and build; server `cargo check` and `cargo test`; the multi-participant media E2E test.

## Out of Scope

- SVG images in chats.
- A setting to turn read receipts off.
- Reordering pinned conversations by drag.
- Keeping the call layout across reloads or between calls.
- Writing in a meeting chat outside a live meeting.
- Meeting chats in the conversations list.
- Appearance in the admin panel.
- Simulcast with 4 fixed layers. Server-side Auto.
- The deferred API redesign (`docs/API_DESIGN.md`). New endpoints follow the current style.

## Further Notes

- From the grilling session of 2026-12-21. Terms used here are defined in `GLOSSARY.md` (full screen view, meeting chat, pinned conversation, message status, appearance, call screen appearance). The simulcast decision is `docs/adr/0003-simulcast-for-per-viewer-quality.md`.
- Ship as separate branches, in this order: (1) quick fixes (popout layout, poor-connection warning, 2px gap, zip, toasts), (2) profile, (3) pinned conversations, (4) message status, (5) appearance and call screen appearance, (6) chat in a room, (7) per-tile quality.
- Highest risk: the guest credential for meeting chats (security) and SFU simulcast forwarding (concurrency and media stability). Each needs its own review before merge.
- Delivery (6) depends on (4) for ticks in the room's chat, and on (5) for the call screen appearance palette.
