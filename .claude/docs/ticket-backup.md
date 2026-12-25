# Ticket backup

Copy of the GitHub tickets (Issues) of `niner-games/magiedit` kept in the repository. Tool: `.claude/scripts/ticket_api.py` (standard library only, read-only towards GitHub).

## Access

- One repository only, hard-coded in the script.
- Token: fine-grained token `GITHUB_ISSUES_TOKEN` in the gitignored `.claude/.githubapi`.
    - Resource owner `niner-games` (a fine-grained token has exactly one resource owner).
    - Repository access: this repository. Permissions: Issues read, Metadata read.
- The user fills in the token by hand. Claude never asks for it in chat and never stores it anywhere but `.claude/.githubapi`.

## Export

- Command: `python .claude/scripts/ticket_api.py export`. It writes `.claude/tickets/` (committed): one file `{number}-{slug}.md` per ticket and `_repository.yml`.
- Numbers in file names are padded with zeros to three digits (`001-`). Closed tickets are included; comments and pull requests are not exported.
- A ticket file: a line saying that the file is generated and read-only, a YAML block, then the ticket body unchanged.
    - Keys: `number`, `title`, `state`, `type`, `milestone`, `labels`, `assignees`, one key per issue field, `parent`, `sub_issues`, `blocked_by`.
    - Issue field keys are made from the field names read from GitHub, so a renamed, added or removed field needs no code change.
    - Relations are plain lists of ticket numbers.
- `_repository.yml`: milestones (title, description, due date, state), labels, issue types and the issue fields with their options.
- The output is deterministic (no export time, stable order), so `git diff` shows only real changes.
- Files of tickets that no longer exist are removed; a renamed ticket gets a new file name.
- Never edit these files by hand; the next export overwrites them. Run the export on the user's request.

## Restore

GitHub stays the source of truth; the copy serves recovery and offline reading. A fresh repository numbers tickets from 1, so creating the tickets in the order of their numbers restores the numbers as long as there are no gaps (pull requests share the numbering).

- Recreate the dictionaries from `_repository.yml` (milestones, labels, types, issue fields).
- Create the tickets in the order of their numbers from the files (title, body, type, labels, milestone, assignees).
- Rebuild the relations (`parent` and `sub_issues`, `blocked_by`) and the issue field values.
- A closed ticket is created open and then closed.

The script has no restore commands: these steps are done by hand or with a tool written at that time.
