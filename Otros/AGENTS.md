## Creating notes

- **Location:** by default create notes at the root of the vault, which is my inbox.
- **Diagrams:** make them with Mermaid blocks, not ASCII art.
- **Headings:** leave one blank line after each heading.
- **Inline math:** don't use `\frac`; write fractions as `a/b` or negative powers.

## Projects

A project `P` is either a single note `Proyectos/P.md` or, for several notes, a folder `Proyectos/P/` with a note `P.md` inside. That note is the project note, and every note inside the folder, at any depth, belongs to the project.

## Agent instructions in notes

These parts of a note are additional instructions for you, if they exist:
- A section titled `Agents`.
- A section, a block (paragraph or list), or the whole note, if tagged `#agents`.

If the note belongs to a project, combine them with those in the project note; if they conflict, the note's win.

## Content referenced in notes

Notes may reference content that you sometimes need to explore to answer my questions. For a note in a project, this also includes what the project note references. Some tips:

- **Books/Bibliography:** use the `books` skill to search them; if you can't find them, let me know.
- **Links:** download them with `curl`. If the note requires it, also download related pages (for example, the chapters of an online book), but only within the same site. If they are under about 40 KB, read them in full; otherwise search with `grep` and read only the relevant blocks. When citing, prefer the most specific section possible, linked with its anchor (`url#id`) taken from the HTML; if there is no anchor, link the page.
- **GitHub repos:** if other resources are not enough to answer precisely, you may need to clone the repository and infer the answer from its code.

Keep whatever you download or clone cached, at least for the session, in `$TMPDIR` (or another temporary location). Never leave it in a persistent location.

## Related notes

When a question needs the context around a note, look for related notes in the graph with the `obsidian:obsidian-cli` skill: links, backlinks, the same tag, different subtags of the same parent tag, the same folder, the project note, etc. Use your judgment based on the query you need to answer.

## Finding chats related to a note

When I ask you to find conversations related to the current note, use the `chats` skill to search for those that mention the current note or its related notes (see [[#Related notes]]).

User messages include `<linked_content path="Note.md" />` when the note was open as context: those chats are more strongly associated with the note than the ones that only mention it.
