# Micro-Learning Standard — source of truth

`microlearning-standards.md` is the canonical, enforceable standard for our micro-learning modules (design + browser build). **This repo is the single source of truth.** Do not copy-paste the standard into other repos by hand — wire them up to sync from here (below).

## Versioning

Every change ships as a Git tag / release (e.g. `v1.1.0`). Consumer repos **pin to a tag**, so a new release never silently changes a module's behavior — it surfaces as a pull request you review and merge.

To publish a change:

```bash
# edit microlearning-standards.md, then:
git add microlearning-standards.md
git commit -m "standard: <what changed>"
git push
gh release create v1.2.0 --title "v1.2.0" --notes "<summary>"
```

## How a module repo consumes this

Each module (consumer) repo carries a small scaffold under `.github/`:

| File | Purpose |
|---|---|
| `.github/standards.env` | Points at this repo (owner/name) and the `applyTo` glob |
| `.github/standards.ref` | The pinned release tag (e.g. `v1.1.0`) |
| `.github/scripts/build-instructions.sh` | Regenerates the instructions file from this repo at the pinned tag |
| `.github/instructions/microlearning.instructions.md` | **Generated** — the file GitHub Copilot actually reads. Never hand-edited. |
| `.github/workflows/standards-check.yml` | Fails CI if the generated file drifts from the pinned tag |
| `.github/workflows/sync-standards.yml` | Opens a PR to bump to the latest release |

The scaffold and setup steps live in the project handoff notes. Copilot reads the generated `*.instructions.md` on GitHub.com, the cloud agent, and IDE chat/agent — not inline ghost-text completions.
