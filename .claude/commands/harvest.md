---
description: Distill wiki articles from a finished project (the only way content enters wiki/)
argument-hint: <project-name> (optional — omit to scan for harvestable projects)
---

Harvest distilled knowledge from a finished project into `wiki/`.

Project to harvest: $ARGUMENTS

## Procedure

1. **Identify the project.**
   - If an argument was given, find the matching file in `projects/`.
   - If no argument, list projects in `projects/` whose artifacts appear in `output/` and haven't been harvested yet, and ask which to harvest.

2. **Verify eligibility. Refuse politely if not met:**
   - The project must have shipped: at least one artifact in `output/` traces back to it.
   - If nothing shipped, stop — per CLAUDE.md, wiki articles come only from finished projects. Suggest what remains to ship instead.

3. **Read the whole project file** plus its artifacts in `output/`. Identify knowledge worth keeping for five years:
   - lessons learned, techniques that worked, dead ends worth remembering
   - concepts you had to figure out that you'd otherwise re-derive
   - reusable checklists, decision rationales
   Skip anything project-specific with no future value.

4. **Draft each wiki article** (usually 1–3 per project, sometimes zero — an honest zero is fine):
   - One concept per file, `kebab-case.md`, plain markdown.
   - Written timelessly: no "currently", no WIP language.
   - End with a provenance block:
     ```
     ---
     Harvested from: [project-name](../projects/project-name.md)
     Shipped as: [artifact](../output/artifact.md)
     Harvested: YYYY-MM-DD
     ```
   - If an article on the concept already exists in `wiki/`, merge/update it rather than duplicating, and append the new provenance line.

5. **Show the user the drafts before writing** anything into `wiki/`. Apply their edits.

6. **Bookkeeping after approval:**
   - Write articles to `wiki/` and add them to `wiki/_index.md`.
   - In the project file, add a `Harvested → ...` line listing the wiki articles.
   - Move the project's entry to "Finished (shipped & harvested)" in `projects/_index.md`.
   - Do NOT delete the project file — it is the provenance record.
