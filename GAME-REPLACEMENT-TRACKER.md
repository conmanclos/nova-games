# NOVA Local Game Replacement Tracker

This file is the source of truth for the project that finds offline/local versions of games already present in the NOVA collection.

## Starting state

- Games found: **0**
- Games confirmed as already local in NOVA: **0 recorded in this tracker**
- Replacement candidates: **0**
- Games verified and ready to replace: **0**
- NOVA collection inventory: **not yet imported**
- Research status: **just started**

These are project-tracking counts, not claims about the actual size or current contents of the NOVA library. The NOVA collection inventory must be added before we can calculate coverage or how many games remain.

## Goal

For every game in the NOVA collection, find a legally usable offline/local game build that can replace the current hosted or online version. A candidate only counts as **found** after its identity, source, and local/offline viability have been checked.

## Rules to prevent duplicate and incorrect counts

1. Every NOVA collection game gets one stable entry, keyed by its NOVA game name or ID.
2. A candidate must map to a specific NOVA game it could replace.
3. Do not count a game that is already available locally in NOVA as a newly found replacement.
4. Do not count the same candidate more than once, even if it appears in multiple repositories, mirrors, folders, or research sessions. Record alternate sources on the same entry.
5. Similar names are not enough to establish a match. Check the actual game/title/content.
6. A repository listing or filename alone is only a lead. It is not proof that the game runs offline.
7. Keep unverified leads separate from confirmed offline replacements.
8. Never mark a game as replaceable until its local files/dependencies and offline operation have been checked.
9. Preserve source URLs and exact paths so findings can be revisited.
10. Update the totals in this file whenever entries change.

## Status definitions

- **Not researched** — no search has been done for this NOVA game.
- **Lead found** — a possible source or matching game was located, but not verified.
- **Candidate verified** — the game identity matches and the source contains the expected game files; offline behavior may still need testing.
- **Offline verified** — the game runs locally without depending on the original hosted game site.
- **Already local** — NOVA already has a local copy; do not count it as a new find.
- **No match found** — researched, but no suitable candidate has been found yet.
- **Blocked** — a candidate exists but cannot currently be used (missing files, external dependencies, licensing concern, etc.).

## Collection inventory

Import the actual NOVA game list here before calculating the total collection size.

| NOVA game name / ID | Current NOVA source or path | Current implementation | Status | Notes |
|---|---|---|---|---|
| _Inventory not imported yet_ | — | — | Not researched | — |

## Replacement research log

Add one row per NOVA game. Put multiple candidate repositories/sources in the same row when they contain the same game.

| NOVA game to replace | Candidate game / match | Source repository or URL | Exact file / folder path | Already local in NOVA? | Offline test | Status | Notes / alternate sources |
|---|---|---|---|---|---|---|---|
| _No entries yet_ | — | — | — | Unknown | Not tested | Not researched | — |

## Duplicate check

Before adding a candidate, compare:
- NOVA game name and known aliases
- Candidate game title and actual gameplay/content
- Repository URL and exact file path
- Any previously recorded alternate source

If it is the same game as an existing entry, update that entry with the new source instead of adding another find.

## Progress totals

| Metric | Count |
|---|---:|
| Total NOVA games inventoried | 0 |
| Games researched | 0 |
| Leads found | 0 |
| Candidate matches verified | 0 |
| Offline replacements verified | 0 |
| Already local (excluded from new finds) | 0 |
| No match found | 0 |
| Blocked | 0 |
| **New replacement games found** | **0** |

**Counting rule:** “New replacement games found” means unique NOVA games with a confirmed matching local/offline replacement. Leads, duplicate sources, and games already local do not increase this number.

## Research session log

| Date | Repositories / sources checked | NOVA games reviewed | New unique leads | New verified replacements | Notes |
|---|---|---:|---:|---:|---|
| 2026-12-15 | Project initialized | 0 | 0 | 0 | Clean restart. No previous findings imported. |
