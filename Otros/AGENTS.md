# Creating notes

- **Location:** if I don't tell you where a new page goes, create it at the root of the vault, which is my inbox.
- **Diagrams:** make them with Mermaid (```` ```mermaid ```` blocks), not ASCII art.
- **Headings:** leave one blank line after each heading.
- **Inline math:** don't use `\frac`; write fractions as `a/b` or negative powers, like `(1 + s/\omega_c)^{-1}`.

# Agent instructions per note

These parts of a note are additional instructions for you, if they exist:
- A section titled `Agents`.
- A section, a block (paragraph or list), or the whole note, if tagged `#agents`.

# Content referenced in notes

Notes may reference various content that you sometimes need to explore to answer my questions. Some tips:

- **Books/Bibliography:** use the `books` skill to search them; if you can't find them, let me know.
- **Links:** download them with `curl`. If the note requires it, also download related pages (for example, the chapters of an online book), but only within the same site. If they are under about 40 KB, read them in full; otherwise search with `grep` and read only the relevant blocks. When citing, prefer the most specific section possible, linked with its anchor (`url#id`) taken from the HTML; if there is no anchor, link the page.
- **GitHub repos:** if the note's PDFs and URLs are not enough to answer precisely, you may clone the repository and infer the answer from the code.

Keep whatever you download or clone cached, at least for the session, in `$TMPDIR` (or another temporary location). Never leave it in a persistent location.

# Finding chats related to a note

When I ask you to find conversations related to the current note, use the `chats` skill to search for those that mention the current note and those that mention nearby notes in the graph. For that, use the `obsidian:obsidian-cli` skill and check links, backlinks, the same tag, different subtags of the same parent tag, folder, etc. Use your judgment based on the query you need to answer.

The `user` role messages include `<linked_content path="Note.md" />` in their text when the note was open as context. The association of these chats with the note is stronger than when they only include raw mentions.
