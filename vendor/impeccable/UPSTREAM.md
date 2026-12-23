# Upstream

The instructions of https://github.com/pbakaus/impeccable, commit 3c761b60f7ef4c27c8254692b7138b63ff9a90df
(4.13.20), folder `.claude/skills/impeccable`. Apache 2.0.

Changes: without `scripts/` (its launcher downloads a program from the project's releases and adds
hooks that run it after every edit) and without the references that need it (`live`, `live-setup`,
`generate`, `hooks`, `doctor`). `SKILL.md`: the setup, the command table and the utilities no longer
call it. To update, copy the folder again, read the diff, and make the same changes.
