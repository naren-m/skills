---
name: ingest-skill
description: Use when adding a GitHub skill URL to the personal or work catalog, ingesting a skill from github.com, or installing a catalog skill on this host.
---

# Ingest a skill

Use one upstream clone for source inspection and installation. Use the ingest script for all catalog changes.

## Catalogs

| Input | Checkout | Clone when the directory is missing |
| --- | --- | --- |
| `personal` | `/data/hdd/naren-m-skills` | `https://github.com/naren-m/skills.git` |
| `work` | `/data/hdd/skills` | `git@github.com:nmudivar_cisco/skills.git` |

## Inspect and ask once

1. Normalize the requested GitHub URL to the skill directory. Accept a `tree` URL of the skill directory or a `blob` URL ending in `SKILL.md` or `SKILL`.
2. Clone the upstream repo once into a temporary directory using `git clone --no-checkout https://github.com/OWNER/REPO.git`. Check out the requested ref with `git checkout --detach REF` in that clone. Keep the clone until ingestion finishes.
3. Read the requested skill's `SKILL.md` and linked instructions in the clone. Follow explicit references to other skills in the same source repo and verify each target has a `SKILL.md`. Inspect referenced skills before asking so one prompt includes any further references. Visit each skill path once. Skip candidates already in the selected catalog from the same source. Report unresolved references.
4. Ask once which candidates to add. Give their GitHub URLs and why each is referenced. Wait for explicit approval before including any candidate. If the user declines or there are no candidates, ingest only the requested skill.
5. Pass the same checkout, the requested URL, and only the approved URLs to one script invocation. Use the same repo and ref in all URLs. Clean up the temporary directory when done.

```sh
python3 /data/hdd/naren-m-skills/ingest-skill/ingest_skill.py personal \
  --source-checkout "$checkout" \
  'https://github.com/OWNER/REPO/tree/REF/path/to/requested-skill' \
  'https://github.com/OWNER/REPO/tree/REF/path/to/approved-skill'
```

The script fast-forwards the selected catalog's clean `main` checkout and stops if the origin differs, the worktree is dirty, or a skill name already has a different URL. It adds the selected skills together to `skill-catalog.json`, installs from the existing clone into `~/.cursor/skills`, and links `~/.codex/skills` and `~/.agents/skills` where needed. It preserves locally edited installs. It commits and pushes once. Personal uses the `naren-m` login from `gh`. Work uses the checkout's `origin`.

Return the catalog lines and any install errors.
