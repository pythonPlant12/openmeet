# Formatted messages are stored as a strict Markdown text of our own

A formatted message is stored in the existing `content` text column, in a small and strict form of Markdown, and marked `formatted`. The client writes, reads, and draws this form itself (`openmeet-client/src/lib/message-format.ts`). The server only turns it into plain text for previews and notifications (`openmeet-server/src/social/messages/formatting.rs`). Messages without the mark are plain text, so everything sent before formatting existed still shows as typed.

A message is never treated as HTML: the client builds each element from the parsed form, so text in a message cannot become markup.

## Considered Options

- **The editor's own document as JSON**: exact, but it ties every stored message to one editor library, and search, previews, and other clients would need to understand it.
- **HTML**: every client would have to clean it before showing it, and one mistake there lets a sender run code in a reader's app.
- **The editor library's Markdown package**: we tried it. It reads HTML inside messages and loses text that only looks like Markdown, such as a typed `# ` or `- `.

## Consequences

- The client and the server each have a reader for this form. A change to the form changes both.
- Every character with a meaning is escaped with a backslash, so stored text can be a little longer than what the sender sees. The length limit applies to the stored text.
- A new kind of formatting must stay readable to older clients, which show what they do not know as text.
