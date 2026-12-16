# NOVA Games

A research and source archive for finding, evaluating, and preparing replacements for the NOVA game library.

## Start here

- [Source origins index](./SOURCE-INDEX.md) — upstream repositories associated with NOVA titles.
- [Game replacement tracker](./GAME-REPLACEMENT-TRACKER.md) — the complete 108-title inventory, per-game candidate register, evidence, blockers, and research history.

## Current repository contents

The repository currently contains the research tracker and source-origin documentation. It does **not** yet contain imported game builds. Finding a repository is only the first step: game identity, completeness, dependencies, redistribution rights, and launch behavior still need to be checked.

## Status guide

| Status | Meaning |
|:--|:--|
| Already local | NOVA already has a local game build/path. |
| Lead found | Possible repository, filename, or folder match; not yet validated. |
| Candidate verified | Relevant game files have been inspected; play testing may still be pending. |
| Playable verified | Successfully launched and played through NOVA. |
| Blocked | A technical, licensing, permission, or dependency blocker remains. |
| No match found | Research found no suitable exact replacement. |

## Target layout for future imports

```text
games/
  <game-slug>/
    README.md          # origin, license, attribution, local changes, test status
    index.html         # entry point, when applicable
    ...                # game files and vendored dependencies
licenses/
  THIRD-PARTY-NOTICES.md
SOURCE-INDEX.md
GAME-REPLACEMENT-TRACKER.md
```

This is the intended layout for future legally usable game imports, not a claim that game builds are already present.

## Import rules

- Preserve upstream author credits, copyright notices, and license files.
- Record the exact source repository and file/folder path for every import.
- Check game-code licensing separately from third-party art, audio, fonts, models, and other assets.
- Vendor runtime dependencies only when permitted; document services that remain online.
- Never mark a game offline or playable without actually testing it.
- Do not import material with unclear redistribution rights until permission or a suitable license is established.

See [SOURCE-INDEX.md](./SOURCE-INDEX.md) for the source repository list.
