<!-- cassis:begin v1. Written by `cassis context pull` / `context fmt`; edits inside this section are overwritten. -->
## Cassis context

`cassis/` holds this repository's Cassis context: the business knowledge Cassis's text-to-SQL agent reads to answer data questions. `cassis/AGENTS.md` is the guide to editing it: read it before changing the context.

Work through the `cassis` CLI, from this directory: reading the files and the git history does not tell you what is published, what users hit or whether a change holds. Every command has `--help`; `cassis status` says whether the CLI is installed and signed in.

- `cassis status`: the project, its published version, and whether this checkout contains it.
- Check a change: `cassis context check` (the pull-request gate), `cassis context test -q "<question>"` (ask a question against the local files), `cassis eval run --changed` (the eval cases the change affects).
- Find what to fix: `cassis issues list`, `cassis issues show <id>`, `cassis chats show <id>` (one conversation).
- The warehouse changed (a new DDL export, a renamed or dropped column): `cassis schema plan <ddl file>` previews what it changes, and `cassis schema pull` writes the source schema to grep.
<!-- cassis:end -->
