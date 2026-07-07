# Second Brain — Pipeline Vault

This is an Obsidian vault managed with Claude Code. Knowledge flows through **stages**, not topic folders. A note's location tells you its maturity, never its subject.

## The pipeline

```
inbox/  →  projects/  →  output/  →  wiki/
capture     work         ship        distill
```

| Stage | What lives here | How it gets here |
|---|---|---|
| `inbox/` | Raw captures: thoughts, links, quotes, half-ideas | You dump it. Zero friction, zero organizing. |
| `projects/` | Active work-in-progress, **one file per project** | Promoted from inbox when you decide to act on something |
| `output/` | Shipped artifacts: published posts, released code, sent docs | Copied/finalized from a project when it ships |
| `wiki/` | Distilled, evergreen knowledge | **Harvested from finished projects only** — see The Rule |

## The Rule (non-negotiable)

**Wiki articles are harvested from finished projects. They are never written directly.**

- Knowledge earns its way into `wiki/` by surviving contact with real work.
- If you're tempted to write a wiki page from scratch, that idea goes in `inbox/` instead. If it matters, it will become a project.
- The only sanctioned path into `wiki/` is the `/harvest` command run against a project that has shipped something to `output/`.

## Conventions

### Files
- Plain markdown only. No plugins, no Dataview, no templater syntax.
- Filenames: `kebab-case.md`. No dates in filenames except inbox captures.
- Inbox captures may be named anything — friction there is the enemy. `YYYY-MM-DD-whatever.md` is a fine default.
- Every folder has an `_index.md` that maps its contents. Update it when files are added, moved, or removed. The `_index.md` is the folder's table of contents, not an essay.

### Links
- Use standard markdown links with relative paths: `[note](../wiki/some-note.md)`. They work in Obsidian and on GitHub.
- Wiki notes should link liberally to each other and back to the project + output they were harvested from (provenance).

### Note structure
- `inbox/`: no required structure. A single line is a valid note.
- `projects/`: one file per project, containing goal, status line, working notes, and a log. Append; don't polish.
- `output/`: the artifact itself (or a stub linking to where it lives — repo, URL) plus a short header: what shipped, when, from which project.
- `wiki/`: one concept per file. Written to be true in five years. Includes a `Harvested from:` line pointing at the source project.

### Stage transitions (Claude's responsibilities)
1. **inbox → projects**: when the user decides to act on a capture, create/extend a project file, fold the capture in, delete it from inbox, update both `_index.md` files.
2. **projects → output**: when something ships, record the artifact in `output/`, mark the project's status accordingly, update indexes.
3. **projects → wiki**: only via `/harvest`. Never otherwise.
4. Never move a note "for tidiness." Movement means a real state change.

### Hygiene
- Inbox is allowed to be messy but not stale: during any session, flag captures older than ~30 days for promote-or-delete.
- A project with no log entries in ~60 days gets flagged as dormant in its status line.
- Nothing in `wiki/` is ever deleted casually — deprecate with a note explaining why.

## Commands

- `/harvest <project>` — distill wiki articles from a finished project. See `.claude/commands/harvest.md`.
