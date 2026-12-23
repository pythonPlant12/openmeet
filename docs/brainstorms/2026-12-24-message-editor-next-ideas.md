---
date: 2026-12-24
topic: message-editor-next-ideas
status: not started
---

# Message Editor: Ideas for the Next Iteration

Input for a later grilling session, to start once message formatting and editing is deployed. Nothing here is decided. The first version is described by `docs/adr/0004-messages-stored-as-strict-markdown.md` and the conversation terms in `GLOSSARY.md`.

## What the First Version Has

Bold, italic, underline, strikethrough, link, inline code, clear formatting; text, to-do list, bulleted list, numbered list, quote, code block. The menu opens on a text selection, and on a long press on phones.

## Left Out

### Working to-do checkboxes

Boxes are display-only today.

- Who may tick a box: the sender only, or everyone in the conversation?
- Is a tick an edit? If it is, every tick marks the message "Edited" and unread again. That seems wrong, so ticks probably need their own state beside the text.
- Do two people ticking at the same time both succeed?
- Does anyone get a notification?

### Text colour

- Which colours? They must be readable on both bubble colours, in light and dark appearance, so a fixed set of named colours fits better than a free choice.
- The stored form has no notation for colour. It needs one that older clients show acceptably.

### Maths

- Is there a real need among current users?
- A maths library adds much to the download, so it should load only when a message has maths.
- How is it typed: `$...$`, or an item in the menu? `$` is common in ordinary text.

### Comments on a part of a message

- How does it differ from a reply with a quote, which exists already?
- What happens to a comment when the text under it is edited?

### Skills and "Edit with AI"

- Which provider, who pays, and what is the limit for each user?
- Message text would leave OpenMeet. The user must know and agree, and in group chats the text may quote other people.
- Does it change only the draft, never a sent message, until the user accepts?

## Constraints That Stay

- Messages are never treated as HTML.
- The client's and the server's readers of the stored form change together.
- The phone menu stays clear of the system's own Cut, Copy, and Paste bubble.
