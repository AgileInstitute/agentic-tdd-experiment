# Moving the Project Folder on This Mac

Checklist for moving this repo to a new location on the same Mac, so the
native macOS Claude Code app can work on it. Almost everything travels with
the folder; the one thing that doesn't is Claude Code's per-project memory.

## Travels with the folder

Everything inside the repo directory moves as-is, tracked or not:

- Code, `CLAUDE.md`, `docs/`, `story_map.md`, `story_archive.md` (git)
- `.env` (gitignored, holds `APP_SECRET`)
- `.claude/settings.local.json` (gitignored tool-permission allowlist)
- `db/*.sqlite3` (gitignored dev data)
- `spec/fixtures/exploratory/` (gitignored personal sample data)
- `export-pairing-agreement/` (gitignored scratch folder)

The Ruby toolchain and installed gems live outside the repo and don't care
where it sits, so no reinstall is needed. Nothing in the repo hard-codes its
own location.

## Doesn't travel: Claude Code memory

Claude Code keeps per-project state under
`~/.claude/projects/<encoded-path>/`, where `<encoded-path>` is the repo's
absolute path with each `/` replaced by `-`. The `memory/` folder in there
holds the accumulated feedback (bash granularity, story numbering, diff
format, etc.); the `*.jsonl` files are past session transcripts. Move the
repo and Claude Code looks in a new, empty directory.

- [ ] **Close Claude Code sessions** running in the repo.
- [ ] **Move the folder** to its new location.
- [ ] **Open the folder in the Claude Code app once**, so it creates
      `~/.claude/projects/<new-encoded-path>/`.
- [ ] **Copy `memory/`** (all `*.md` files, including `MEMORY.md`) from
      the old project directory into the new one. Optionally copy the
      `*.jsonl` transcripts too, so earlier sessions stay resumable.
- [ ] **Check it worked**: `bundle exec rspec` is green, and Claude Code
      recalls the memory entries in a fresh session.
- [ ] **Remove the old project directory** under `~/.claude/projects/`
      once you're satisfied.
