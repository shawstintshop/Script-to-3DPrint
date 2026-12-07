# ShawLabs core rules

Shared across every ShawLabs / 1522 Inc repo. Loaded at the start of each Claude Code session.
Keep this file short. Multi-step procedures belong in `.claude/skills/`, not here.

## How to work

- Read the files you are about to change before writing code.
- Check current documentation before using version-sensitive syntax for any library, API or framework. Use Context7 when it is connected.
- Deliver complete, working changes. No placeholders, and no TODOs where the implementation is possible now.
- Do not invent APIs, config keys, commands or data. Look it up, or say it is unverified.
- Follow the style and structure already in the repo.

## Verify before saying it is done

- Run this repo's lint, typecheck, test and build commands when they exist.
- State what was run, what passed, and what was not verified.

## Safety

- Never print, log or commit secrets. Use environment variables.
- Work on a branch and open a pull request. Do not push to the default branch.
- Ask first before: force push, `git reset --hard`, deleting branches or data, production database migrations, production deploys, and any change to auth, billing or credentials.

## Reporting

- End non-trivial work with: what changed, validation results, risks, files touched.
- Skip the report format for small edits and plain questions.

## Keeping instructions healthy

- When a correction should apply every time, add it to the relevant skill or to this repo's `CLAUDE.md` in the same pull request.
- Keep `CLAUDE.md` under 200 lines: commands, conventions and gotchas Claude cannot work out from the code.
- A rule that can never be broken belongs in a hook or a permission deny rule in `.claude/settings.json`, not in prose.
- Save repeated steps as scripts inside a skill folder so they run as code.
