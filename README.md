# flupapp/.github

Organization-wide defaults: community files, issue forms, PR template, workflow template and custom agents. The organization profile is in `profile/README.md`. Full rules are in [CONTRIBUTING.md](CONTRIBUTING.md).

## Branches

- `dev` is the default branch. Feature PRs target it and are squash merged. It requires a PR but no approval.
- `main` is production. It changes only through a promotion PR from `dev`, after the required CI checks pass and with one approval, except PRs merged by Niller2005. Agents must not use that exemption unless the user asks for it.
- Repositories with only a `main` branch open PRs to `main`.

## Worktrees

`git worktree add ../feature-xyz feature/xyz` gives each task its own checkout.

## Issues

- Native statuses. Open: Draft → Backlog → Todo → In progress → In review. Closed: Done, Not planned, Duplicate.
- Native "blocked by" relationships record hard dependencies.
- Milestones group work that ships together.
- Exactly one `priority:` label per issue.

## Stacked PRs

Use `gh stack` (`gh extension install github/gh-stack`) for dependent changes within one repository. Merge bottom-up.

## CI, runners and Vercel

- CI must pass before promotion.
- Jobs run on GitHub-hosted runners by default. Private repositories use the self-hosted runners (`self-hosted`, `Linux`, `X64`) only for jobs that need KVM or Nix (`kvm`, `nix`) or are measured to finish sooner there; public repositories always use GitHub-hosted runners. Never run fork PR code on self-hosted runners.
- Vercel projects rely on the `Vercel` check for builds and deploys. Actions keep only what Vercel does not do, such as unit tests, lint and security checks.
- Start a new workflow from the **Organization CI** template.

## Secrets

No secrets in code, issues, PRs or logs.
