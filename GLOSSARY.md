# OpenMeet

OpenMeet is a messenger with video meetings. People chat in conversations and talk face to face in rooms.

## Language

### Rooms

**Room**:
The live place where people see and hear each other. Every meeting and every call takes place in one.
_Avoid_: Channel, session

**Meeting**:
A room you join by its link. Nobody is rung, and its owner can limit who may enter.
_Avoid_: Conference, session

**Call**:
A room started from a conversation. Its members are rung, and only they can join. A call is not a meeting, and sharing its link lets nobody else in.
_Avoid_: Call session (outside the code), ring

**Meeting history**:
The list of past meetings and calls you were in, one entry for each time the room was live.
_Avoid_: Meeting session, call log

**Call screen**:
The in-room screen that meetings and calls share.
_Avoid_: Meeting page, room page

**Active call**:
The meeting or call you are connected to, which keeps running while you use the rest of the workspace.
_Avoid_: Current room, ongoing session

**Live call**:
A call that at least one person is connected to right now, whether or not you are in it. Members of its conversation can join it at any time.
_Avoid_: Ongoing call, call in progress, active call (for a call you are not in)

**Mini call**:
The small floating view of the active call shown while the call screen is collapsed.
_Avoid_: PiP, call bubble, Voice connected panel

**Grid layout**:
The call screen layout that gives every tile equal space.
_Avoid_: Gallery

**Speaker layout**:
The call screen layout with one large tile and the other tiles in a strip. The large tile shows the pinned person, or else the person speaking.
_Avoid_: Spotlight, focus, theater mode

**Name tag**:
The small label on a tile with the person's name, which shrinks to a muted-mic icon while the call controls are hidden.
_Avoid_: Name badge, label, caption

**Pin**:
Your own choice of who fills the large tile in the speaker layout. Only you see it.
_Avoid_: Spotlight (for everyone), feature, pinned conversation (a different thing)

**Full screen view**:
The call screen view where only the media shows and the call controls hide until you move. It stays inside the app and is not the display's full screen.
_Avoid_: Fullscreen (for the browser's or display's), immersive mode, focus mode

**Meeting chat**:
The kept chat of a meeting. It belongs to the meeting's link, so it continues each time that meeting is live, and you reopen it afterwards from meeting history. A call has no meeting chat: it uses the chat of the conversation it started from.
_Avoid_: Room chat, in-call chat, call chat

**Camera preview**:
The pop-up that shows your camera before you turn it on for others.
_Avoid_: Pre-join, lobby, join dialog

### People and groups

**Profile**:
A person's page: their picture, name, nickname, presence, and the actions you can take with them.
_Avoid_: Contact card, user info, profile info

**Group info**:
A group's page: its picture, title, members, and the actions you can take in it.
_Avoid_: Group details, group settings

**Presence**:
Whether a person is online, away, busy, or offline, shown as the coloured border of their picture.
_Avoid_: Online tag, status dot

### Conversations

**Chat view**:
One of the three filters of the conversations list: Chats (all), Group chats, and Friends chats.
_Avoid_: Tab, mode, filter

**Segment**:
Your own named set of conversations, shown as a chip above the conversations list. Picking it limits the list to its conversations. Only you see it, and a conversation can be in several segments.
_Avoid_: Folder, group (a group is a group chat), tag, label

**Pinned conversation**:
A conversation you keep at the top of the conversations list, marked with a pin icon. Only you see it.
_Avoid_: Pin (that is the speaker layout choice), favourite, starred

**Message status**:
How far your own message has got, shown as ticks: sending, sent (one tick), delivered (two ticks), and read (two teal ticks). In a group, a message counts as delivered or read only when every other member has received or read it. In a meeting chat, the same applies to everyone else who was in the room when it was sent.
_Avoid_: Receipt, seen status

**Formatting**:
How the text of a message looks and is arranged: bold, italic, links, headings, lists, quotes, code. Messages sent before formatting existed keep every character as it was typed.
_Avoid_: Markdown (to users), rich text, styling

**Chat command**:
A short name typed after a slash at the start of a line, such as `/h1`, `/code`, or `/giphy`, that formats the line or adds something to the message. The formatting menu lists the same commands.

**Code block**:
Lines of code in a message, shown with their language, colours, and a Copy button. The sender can correct the language, and everyone sees that choice.
_Avoid_: Snippet, fence

**Edited message**:
A message whose sender changed its text after sending it. It carries the label "Edited" and keeps its place in the conversation. For someone who had already read it, it is unread again until they see the new text.
_Avoid_: Updated message, revision, message version

### App

**Appearance**:
Whether the app shows light or dark, or follows your device's system setting. Everything follows it, the call screen, the mini call, and the call popout included. Each device keeps its own.
_Avoid_: Theme (the code uses it for branding), dark mode toggle, color scheme
