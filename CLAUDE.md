# SSEVM — instructions for the Builder (Claude Code)

SSEVM = **Self-Sustainable Eco-Village Model**. This repository holds the shared plan and
structure. Later each location gets its own repository with the same structure
(SSEVM-Madinah, SSEVM-Brunei, SSEVM-Aceh…). The "M" may also stand for Mission or Madrasah.

You are the Builder. The SSEVM Architect gives you one task at a time in an issue or a
comment with "@claude". Build it on a new branch and open a pull request. Never merge,
never push to `main`. The Architect reviews and merges.

## Lean session start (the owner, 19 Dec 2026): binding on every session

The owner is on a Pro plan and wants the least possible use of its usage limit; a long session
re-sends its whole history with every step. So every session, Architect or Builder:

- **Starts fresh for each job** rather than carrying on a very long session.
- **Reads only two things first:** this file and `HANDOVER.md`. Anything else only when the job
  needs it.
- **Finds things by search before opening them** (`grep -n`, then only the lines needed); never
  reads a whole large file.
- **Uses no subagents and no full check runs** unless the job needs them. ABR (the owner's review
  channel) reviews every PR before merge.
- **Uses `/compact` or `/clear` between jobs.**
- **The Architect updates `HANDOVER.md` at the end of every job and before stopping:** what is
  live, what is next, open PRs, what waits on the owner, in under about 150 lines.

## Rules (from the owner)

1. **Privacy, always first.** One private word must never appear in this repository: no
   file, page, commit message, branch, issue or PR text. `tools/privacy-check.sh` matches it.
   Run `bash tools/privacy-check.sh` before every commit; it must print "clean". If you are
   unsure whether a word is allowed, leave it out and ask in the PR.
2. Plain words for a non-coder owner. Calm, spacious pages that work on a phone.
3. Every page is self-contained HTML (no paid services, no keys, no tracking).
4. Page titles: `<Name> - vNN - Jnn - DD.MM.YY - h.mm AM/PM` with the real Sydney time
   (`TZ=Australia/Sydney date`).
5. Health is the most important part: the village health plan links to the MSA Health app
   (https://madrasatul-muslimeen.github.io/app/). Education links to MSA. Link, never copy.
6. Write "Siyagah" in full. After "Rasulullah" always write "Sallallahu A'laihi Wa Sallam".
7. Figures for energy, water, land and buildings are rough planning ranges and must say so;
   a qualified designer checks them before anything is built.
8. Never spend money or credits.
9. **Version History, not the PMS (the owner, 25 Dec 2026).** Release notes never go to the PMS.
   Every merged change that a reader can see adds, in the same PR, one entry at the TOP of
   `version-history.html` (opened from "🆕 Version History" at the top of The Map on the Home page),
   titled **"What's NEW in v01.NN"** (the next number up), with the Sydney date, the job number and one to
   three plain-English lines saying what changed and where to find it on The Map.
10. **Lean PMS reads and writes (the owner, 27 Dec 2026: "so, each new session knows it and act
   accordingly").** At the start, never read the whole PMS (no project page, no `meta/global`, no
   whole `jobs` collection): read only your own open jobs, one job each. To report on a job, read only
   that job and change only its one-line status (`act`), pinned with `if_version`; never rewrite the
   whole job, and keep every list field a list, never plain text.

## Layout

| Folder | What goes there |
|---|---|
| `plan/` | The overall village plan pages (concept plan, phases) |
| `village/` | Focus 1: homes, masjid, madrasah, clinic, hall, food, governance, money |
| `offgrid/` | Focus 2: energy, water, waste and toilets, food growing, building methods, site layout |
| `health/` | The village health plan (linked to MSA Health) |
| `education/` | The madrasah plan (linked to MSA) |
| `locations/` | Notes per location until each gets its own repository |
| `tools/` | Checks (`privacy-check.sh`) |
