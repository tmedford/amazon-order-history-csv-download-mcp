# Claude AI Assistant Guide

This file redirects to the authoritative AI assistant documentation.

**Please see: [AGENTS.md](AGENTS.md)**

All AI assistant instructions, development guidelines, and project context
are maintained in AGENTS.md to ensure a single source of truth.

## Claude review loop (required for every pull request)

Use this loop for every pull request in this repo. Do not ask the owner to review or merge until it is finished.

1. Open the PR, then comment `@claude review` on it. The `claude-review` workflow answers with findings for the commit it names.
2. Read every finding in that reply. Fix each real one on the same branch, commit, and push.
3. Comment `@claude review` again on the new head commit. Repeat steps 2 and 3 until the latest review for the current head commit reports no findings.
4. Confirm the review names the current head SHA before you trust it. A review of an older commit does not count.
5. Only then ask the owner to merge. Never merge yourself, and never bypass review requirements with an admin override unless the owner names that exact override.

If the repo has no `claude-review` workflow, say so and stop. Do not invent a substitute review.
