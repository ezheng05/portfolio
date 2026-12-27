# Portfolio

## Git identity

Commit and push as Ellen, not as Claude:

- Author: `ezheng05 <ellen.xyz829@gmail.com>` (run `git config user.name "ezheng05"` and `git config user.email "ellen.xyz829@gmail.com"` before committing)
- Never use the old `ezpro23` / `23ezheng@unis.org` identity; that email is no longer accessible.
- Don't add `Co-Authored-By: Claude` or `Claude-Session` trailers to commit messages.

## Branching

Commit and push directly to `main`. Don't create feature branches or PRs unless asked.

- Keep `main` as the only branch on GitHub. Don't push copies of `main` to session branches (such as `ez/<random-name>` or `claude/<random-name>`), even if the session suggests one.
- If a branch is ever needed, give it a short descriptive name (e.g. `about-gallery`), never a random generated one, and delete it locally and on GitHub once it's merged.
- At the end of a session, delete any branch other than `main` that this session created or that is fully contained in `main`.
