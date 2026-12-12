# Project Memory Skill

## Decisions
- 2026-07-30: Decided to create a `project-memory` skill that records every decision and path a project takes. Why: future sessions need a lightweight way to restore context without re-deriving it.
- 2026-07-30: Decided project memory lives one per project in a `project.md` in the project's working directory. Why: each project keeps only its own history; chose over a single global file.
- 2026-07-30: Decided recording triggers on significant decisions during any session, as they happen, plus a quick end-of-session pass. Why: decisions captured while fresh are accurate; chose over recording only at session end.
- 2026-07-30: Decided to keep the skill simple and skip formal test cases/evals. Why: it is a lightweight workflow skill; heavy evaluation adds little value.
- 2026-07-30: Decided failed paths are NOT recorded, only chosen paths. Why: the file is a record of where the project is going, not where it has been; leaving failures out keeps history lean and trustworthy.
- 2026-07-30: Ran a "commits today" sweep across all git repos under `~/code/` (via `git log --since=midnight` per repo). Only `~/code/docs/` had commits: 4 (7052 wip 17:46, e91e update git in notes 18:09, 4a83 GFM 18:18, 5bce pdf 18:31). Why: lightweight recurring task; pattern worth remembering for reuse.

## Current state
The skill is written and live at `~/dotfiles/opencode/skills/project-memory-skill/SKILL.md` (renamed 2026-12-11 from `project-memory`). This memory file now lives at `~/dotfiles/opencode/projects/project-memory.md` — it is project memory, not a skill file. The skill records decisions into a per-project `project.md` (created if missing) and reads it at session start.

## Paths chosen
- Skill lives at `~/dotfiles/opencode/skills/project-memory-skill/SKILL.md` with frontmatter name + description and a body covering when to record, how to record, file format, and guiding principles.
- 2026-12-11: memory files for non-project things (like this skill) still live in `~/dotfiles/opencode/projects/`, named after the subject (`project-memory.md`), never in the home directory. Why: `~` had been holding a stray copy; one canonical location only.
- File format: `# Project Name`, `## Decisions` (date-stamped bullets: decision + one-line why), `## Current state`, `## Paths chosen`.

## Project Summary or Memory
- 2026-09-05: Created `~/delete_files.zsh` — deletes all files in the current directory (or a target dir passed as $1) except `*.qmd`, listing files and asking for confirmation before deleting. Written per zsh skill (strict mode, `(@f)` newline splitting). Verified working with 'n' and 'y' runs in a temp dir.
