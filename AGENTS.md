# AGENTS.md — standing instructions for coding agents

This repository is the **Peng He Lab** public GitHub Pages site.  
For project history, rationale, unfinished work, and Vibe Change context, read **[`docs/HANDOFF.md`](docs/HANDOFF.md)** first.

These rules apply to future agents (including after the **Vibe Change** from Cursor to Codex).

## Mission

Maintain a correct, up-to-date **static lab website**. Prefer small, reviewable HTML/asset edits over architecture changes.

## Working style (owner preferences)

- **Commit and push only when explicitly asked.** Do not auto-commit or auto-push.
- Do **not** force-push to `main` / `master`; warn if requested.
- Do **not** amend commits that are already pushed; avoid interactive git (`rebase -i`, `add -i`).
- Do **not** update git config or skip hooks unless asked.
- When committing (if asked): short message focused on *why*; stage only relevant files; never commit secrets or bulk PDFs.
- When opening PRs (if asked): use `gh`; include a short summary and a test plan.
- Communicate **concisely**; lead with the answer; use bold sparingly.
- Prefer **surgical diffs**. No drive-by refactors, dependency additions, or file splits unless requested.
- Use absolute paths when operating on this tree if the environment is OneDrive-synced or multi-root.

## Website design and coding conventions

### Stack

- Single primary page: `index.html` (inline CSS/JS).
- Assets: `materials/`.
- No required build toolchain. Do not introduce React/Next/etc. unless the owner explicitly wants a redesign/migration.

### Match existing patterns

- **New lab member:** `.person-card` with image under `materials/`, role, short bio (degrees / one-liners as peers do).
- **Someone leaves:** remove card **and** add alumni table row in the same change.
- **New paper:** `.publication-item` near the **top** of Publications (reverse chronological).
- **Highlights:** keep Research / Review highlight blocks consistent with existing markup and linking style.

### Authorship and emphasis

- Legend: `*` co-first; `†` **lead contact** (not “co-last”); `✉️` corresponding.
- Peng He: `<b><u>He P</u></b>`.
- Current lab members in author lists: often `<b>…</b>` only.
- Verify markers against the paper/metadata before changing them. Corresponding ≠ co-senior.

### Alumni table

Columns: Name | Previous Role | Institution | Current Position.  
**Institution** = host/training context for that role (see `docs/HANDOFF.md`). Keep role labels precise (URAP, visiting, rotation, thesis committee, etc.).

### Design system caution

- Preserve the established light academic look of this site.
- If asked to redesign: avoid generic “AI aesthetic” defaults (purple gradients, cream+terracotta brochure kits, dense broadsheet pastiche, emoji clutter, card-everything heroes). Prefer one clear composition and real imagery.
- Local IDE cyan theme ≠ public site branding. Do not restyle the homepage to match the editor.

### Drafts

- `drafts/` is not the lab homepage. Do not promote draft experiments into nav/sections unless asked.

## Preview, testing, and deployment

### Preview

```bash
cd /path/to/Peng-He-Lab.github.io
python3 -m http.server 8000
# http://localhost:8000/
```

Or open `index.html` in a browser and confirm `materials/` images load.

### Sanity checks before claiming done

- People: no duplicate current + alumni entries; photos resolve.
- Publications: link works; author markers and He P highlighting look right.
- Collapsibles and Mermaid lineage still behave if those regions were touched.
- Mobile: spot-check that the layout is not broken (site is simple CSS; avoid introducing fixed desktop-only widths).

### Deploy

```bash
git push origin main
```

GitHub Pages publishes from `main` `/`. Expect a short rebuild lag; confirm https://peng-he-lab.github.io/ after Pages shows built.

## Things to avoid

- Committing **bulk manuscript PDFs** or other large binaries into this Pages repo.
- Re-adding alumni (e.g. Sijie Li) to current Lab Members.
- Inventing authorship markers (`†` as co-last, etc.) without sources.
- Expanding truncated consortium author lists from memory.
- Framework migrations, CSS redesigns, or repo restructures without an explicit request.
- Scraping publisher PDFs as a “feature” of the website workflow; OA download is a separate local archival task (see handoff).
- Force-push, secrets in repo, or committing `.env` / credentials (none are needed for this static site).
- Modifying git config; skipping hooks; amending published history.

## Pointer

**Vibe Change context, decisions, failed approaches, and unfinished local work:** [`docs/HANDOFF.md`](docs/HANDOFF.md)
