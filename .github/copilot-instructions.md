# Copilot instructions

## Repository
- Documentation-only repo: README.md, CONTRIBUTING.md, LICENSE (MIT), `.github/` templates. There is no build, test or lint tooling.
- The Triad Paradox chronicle and all submitted workflows live in the project **wiki**. Never add them to this repository, including in templates, examples or docs.
- Workflow submissions follow the four rules in README.md (chronicle-only first version, list every deviation, own touches in a separate labelled version, publish in the wiki only). Keep README.md, CONTRIBUTING.md and the `.github/` templates consistent with them.

## Editing
- Don't modify the same file with parallel tool calls (e.g. a bash append alongside an edit); an edit can overwrite the append. Make edits to one file sequentially.
- Create parent directories (`mkdir -p`) in a prior step before creating files in them.
- After editing, check with `git --no-pager diff` and `git status` that every intended change is present, including untracked files.
