# magiedit

## GitHub tickets

- `.claude/docs/ticket-backup.md` - the backup copy of the GitHub tickets (access, export, restore); read when the task concerns it.
- `.claude/tickets/` is a generated copy of the tickets. Do not read it and do not include it in searches (Grep, Glob, agents). Read the files only when the task is the export itself (comparing or restoring).
- NEVER close or reopen a GitHub ticket, by any means: only the user does it.
- Secrets: `.claude/.githubapi` (GitHub token) is filled in by the user and is gitignored. Never put secrets anywhere else in `.claude`.
