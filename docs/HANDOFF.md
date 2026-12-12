# Vibe Change handoff: Peng He Lab website

This document captures project context for the **Vibe Change** from Cursor to Codex. Prefer it when HTML alone is ambiguous. Standing agent rules live in [`AGENTS.md`](../AGENTS.md).

**Live site:** https://peng-he-lab.github.io/  
**Repo:** https://github.com/Peng-He-Lab/Peng-He-Lab.github.io  
**Hosting:** GitHub Pages from `main`, site root `/` (legacy Pages). No custom domain.

## Project purpose and architecture

Public research website for **Peng He’s lab at UCSF**. It presents lab identity, research questions, highlights, people, publications, contact, and research lineage.

### Architecture

Intentionally a **static single-page site**—no framework, bundler, CMS, or build step.

| Path | Role |
|------|------|
| `index.html` | CSS, markup, light JS, Mermaid lineage diagram, people, publications, contact |
| `materials/` | Headshots and static assets (relative paths from `index.html`) |
| `drafts/` | Experiments not on the homepage (e.g. `drafts/pokemon-type-network/`, `noindex`) |
| `README.md` | Short public note + Issues link |
| `docs/HANDOFF.md` | This Vibe Change handoff |
| `AGENTS.md` | Standing instructions for coding agents |

Shipping change = edit `index.html` and/or files under `materials/`, then push `main`.

### Page structure

Sticky nav: Home → People → Research → Publications → Contact.

- Collapsible research questions and alumni section (header toggles `.active`)
- People: `.person-card` grid (photo, role, short bio)
- Alumni: table — Name / Previous Role / Institution / Current Position
- Publications: `.publication-item` (title link, journal/year, authors)
- Research lineage: Mermaid diagram in-page

## Important decisions and rationale

### Authorship markers

Legend on the publications section:

| Marker | Meaning |
|--------|---------|
| `*` | Equal contribution (co-first) |
| `†` | **Lead contact** — not a synonym for co-last / co-senior |
| `✉️` | Corresponding author |

**Corresponding ≠ co-senior.** Apply markers independently after checking the paper (PDF / publisher / Crossref), not author order alone.

**Peng He** is rendered as `<b><u>He P</u></b>`. Current lab members in author lists are often **bold** only.

Settled examples from prior audits:

- Treat lead contact and corresponding as distinct (e.g. fetal lung Cell paper: Rawlins corresponding with `†` where that distinction applies).
- Dev Cell chondrocyte: keep Kimber + Teichmann corresponding as decided; do not “fix” without metadata.

### Alumni “Institution” column

Means **host / training context for that role**, not every lifetime affiliation.

- UCSF rotations / committees → `UCSF`
- Berkeley URAP → `UC Berkeley`
- Visitors may list home school when that matched how they appeared on the site

HTML comment near the alumni table roughly orders UCSF/Berkeley rows: rotation → thesis → qualifying → QBC-only → master → undergrad; earlier/external hosts later.

### Link preferences

Prefer stable public URLs (DOI, journal, bioRxiv, Preprints.org). For some UC-authored pieces, **eScholarship** was preferred when it is the reliable free full text (e.g. batch-correction perspective).

### Visual / scope discipline

The **public site** stays a light academic layout (dark nav, existing cyan hero accents). Do not restyle it to match local IDE themes unless asked. Prefer surgical HTML edits; do not introduce a framework or split `index.html` without an explicit request. Match existing card / table / publication patterns when adding content.

### People lifecycle

When someone leaves: remove their `.person-card` and add an alumni row in the **same** change. Do not leave them in both places. Do **not** re-add **Sijie Li** to current Lab Members (alumni: Westlake PhD).

## Previous unsuccessful approaches

### Bulk manuscript PDFs inside the Pages repo

A local archive of OA/preprint PDFs for recent website papers was useful for the PI, but keeping them under `manuscripts_past_48mo/` inside this repo was a bad fit (size, Pages noise, licensing). PDFs were moved **out** of the git tree.

- Keep manuscript dumps **outside** this public repo.
- A local archive used previously lived next to the repo under Documents as `PengHeLab_manuscripts_past_48mo` (with `MANIFEST.md`)—machine-local, not for commit.
- Simple `curl` to publishers/PMC/EuropePMC/bioRxiv/Preprints.org often fails (403/429/bot checks). First-pass downloads sometimes pulled the **wrong PDF** (wrong bioRxiv version or unrelated paper). Always verify title text inside the file.
- Journal PDFs may be closed (e.g. some Science articles); a matching preprint can be the obtainable copy.

### Authorship and people pitfalls

- Do not treat `†` as co-last.
- Do not reconstruct truncated consortium author lists from memory.
- Committee roles (thesis / qualifying / journal club) are intentional alumni categories—keep wording precise.

### Environment pitfalls

- Cyan editor chrome lives mainly in an external `Peng-He-Lab.code-workspace` (and optionally untracked `.vscode/settings.json`). Opening only the folder without the workspace may not apply that theme—and the theme is **not** the website design system.
- Headless scraping of Preprints.org / major publisher PDF endpoints is unreliable; prefer DOI → OA location → verify.

## Current unfinished work and local changes

Working tree relative to `origin/main` at Vibe Change time (do not assume still true later—re-check `git status`):

### Uncommitted site content (ready to commit when asked)

`index.html` moves to past trainees, not yet live:

- **Bharathi Arivazhagan** — Undergraduate URAP Student, UC Berkeley  
- **Yiye Chi** — Visiting Undergraduate Student, UC Berkeley / CUHK-Shenzhen  
- **Ming Sun** — Visiting Graduate Student, Stanford  

### Untracked / local-only

| Item | Notes |
|------|--------|
| `docs/` (including this file) | New for Vibe Change; commit when owner wants docs on `main` |
| `AGENTS.md` | Standing agent instructions; commit with docs if desired |
| `.vscode/settings.json` | Editor cyan theme only; optional to track or gitignore |
| Manuscript PDF folder outside repo | Local archive; never commit |

### Related in-repo but not homepage

`drafts/pokemon-type-network/` — draft visualization history; do not link from the lab homepage unless asked.

## Recommended next steps

1. **Commit and push** the three alumni moves in `index.html` so Pages matches lab membership.
2. Commit `docs/HANDOFF.md` + `AGENTS.md` (and decide on `.vscode/` track vs ignore).
3. Optional: one-line `README.md` pointer to this handoff for human maintainers.
4. Continue routine updates with existing patterns: new papers at top of Publications; new people as cards; leavers → alumni; verify authorship markers from primary sources.
5. If re-archiving PDFs, write them **outside** the Pages repo and verify titles before trusting files.

## Machine-specific notes (non-secret)

- Repo often lives under a OneDrive-synced Documents path; sync lag or locks can affect git/fs.
- No Node/Python app stack is required to edit or publish the site—only a browser or any static file server for preview, plus git/`gh` for publish/admin.
