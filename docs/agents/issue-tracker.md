# Issue tracker: Linear

Issues and specs for this repo live in Linear, not GitHub Issues. Use the `linear` CLI (3.x) for all operations.

## Where they live

- **Workspace:** `huypx-personal` — https://linear.app/huypx-personal
- **Team:** `HUYPX` (Huypx-personal). Pass `--team HUYPX` on create/list/query.
- **Issue IDs:** `HUYPX-123`
- **Auth:** `linear auth login` (already configured). `LINEAR_API_KEY` also works.
- Optional: `linear config --team HUYPX` writes a `.linear.toml` setting the default team.

## Conventions

- **Create an issue**: `linear issue create --team HUYPX --title "..." --description-file -` (pipe a Markdown body via stdin), or `--description "..."`.
- **Read an issue**: `linear issue view HUYPX-123 --json` (add `--no-comments` to skip threads).
- **List issues**: `linear issue list --team HUYPX --all-states --json`, with `--state <type|name>`, `--label`, `--project`, `--assignee @me`, `--unassigned`, or `--limit all` as needed.
- **Search**: `linear issue query --team HUYPX --search "text" --json` (add `--search-comments` to include comments).
- **Update**: `linear issue update HUYPX-123 --add-label "..." --state "..."`; repeatable `--add-label` / `--remove-label` keep the rest, while `-l/--label` replaces all labels.
- **Comment**: `linear issue comment add HUYPX-123 --body "..."`; `linear issue comment list HUYPX-123`.
- **Close**: move to a completed/canceled state with `linear issue update HUYPX-123 --state completed` (or `canceled`). Post the explanation as a comment first.
- **Start work**: `linear issue start HUYPX-123` checks out the issue branch and marks it started.

## Sub-issues and blocking

Linear's native parent/child and relation model is canonical.

- **Child of a map**: `linear issue create --team HUYPX --parent HUYPX-<map> ...`
- **Blocked by**: `linear issue relation add HUYPX-<child> blocked-by HUYPX-<blocker>`
- **List relations**: `linear issue relation list HUYPX-123`
- A ticket is unblocked when every `blocked-by` issue is completed/canceled.

## Wayfinding operations

Used by `/wayfinder`. The **map** is one issue; tickets are its children.

- **Map**: an issue labelled `wayfinder:map` holding Notes / Decisions-so-far / Fog.
- **Child ticket**: create with `--parent <map>` and a `wayfinder:<type>` label (`research`/`prototype`/`grilling`/`task`).
- **Claim**: `linear issue update HUYPX-123 --assignee @me` — the session's first write.
- **Frontier**: list the map's open children (`linear issue query --team HUYPX --json`), keep those with no assignee and no open `blocked-by`, first match wins.
- **Resolve**: comment the answer, set state `completed`, then append a context pointer (gist + link) to the map's Decisions-so-far.

## Pull requests as a triage surface

**PRs as a request surface: no.** GitHub PRs on the upstream `briankendall/proxy-audio-device` repo are not a queue for this workspace. Work is requested through Linear issues only.

## When a skill says "publish to the issue tracker"

Create a Linear issue in team `HUYPX`.

## When a skill says "fetch the relevant ticket"

Read it with `linear issue view HUYPX-<n> --json`.
