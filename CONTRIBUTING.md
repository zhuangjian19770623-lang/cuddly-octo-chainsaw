# Contributing

## Development workflow

1. Start from an up-to-date `master` branch.
2. Create one focused branch per task using `codex/<short-description>`.
3. Use a separate Git worktree for parallel agent or component work.
4. Keep commits scoped and descriptive.
5. Open a pull request instead of pushing feature work directly to `master`.
6. Merge only after CI, visual checks, and the Vercel preview pass.

## Worktrees

```bash
git fetch origin
git worktree add ../worktrees/<task> -b codex/<task> origin/master
```

Run each agent in its assigned worktree. Do not let multiple agents edit the
same files concurrently. Merge completed branches in the coordinating
worktree, resolve conflicts there, and remove finished worktrees.

```bash
git worktree remove ../worktrees/<task>
git branch -d codex/<task>
```

## Required checks

Before opening or updating a pull request:

```bash
npm ci
npm run check
```

For UI changes, verify the affected page in a real browser at desktop and
mobile widths. Compare it with the target reference and check layout,
typography, assets, interaction states, console errors, and responsive
behavior.

## Pull requests

- Explain the user-visible change and implementation approach.
- Link the target URL or design reference for reconstruction work.
- Include desktop and mobile screenshots for visual changes.
- Include the Vercel preview URL when available.
- Call out known differences, follow-up work, or untested paths.
