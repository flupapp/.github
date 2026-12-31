# Contributing

Applies to all repositories in the `flupapp` organization.

## Workflow

1. **Issue first.** Open an issue using a form. Every change starts from one.
2. **Branch** as `<type>/<issue#>-<slug>`, e.g. `fix/42-login-redirect`.
3. **Commit** with [Conventional Commits](https://www.conventionalcommits.org/): `feat:`, `fix:`, `docs:`, `chore:`, `ci:`, `refactor:`, `test:`.
4. **Open a draft PR** whose body contains `Closes #N`.
5. **Pass checks**, then mark ready for review.
6. **Squash merge.** The squash subject is a Conventional Commit.

Promotion: feature PRs target `dev`, which is the default branch. Release is a PR from `dev` to `main` (release/production) that requires the configured CI checks and one approval, except PRs merged by Niller2005. A new push dismisses earlier approvals. Agents must not use that exemption unless the user asks for it. Never open feature PRs directly to `main`.

`dev` requires a PR but no approval. Agents must not use any ruleset bypass unless the user asks for it.

## Labels

- Priority: exactly one of `priority: urgent`, `priority: high`, `priority: medium`, `priority: low` per issue.
- Type: `bug`, `enhancement`, `documentation`, `chore`, `ci`, `security`, `accessibility`.
- Status labels: `status: in progress`, `status: on hold`, `status: blocked`. They are used alongside the native [issue status](#issue-status).
- When work on an issue starts, set its native status to `In progress` and label it `status: in progress`.
- Agent work: `agent-task` marks well-scoped work suitable for a coding agent.
- Cross-repo: `cross-repo`, plus `consumer: <repo>` on the issue in the repo that owns the work.

Issue forms add the type label. Triage adds the priority label, since forms cannot set it.

## Issue status

Use GitHub's native issue status.

- Open: `Draft` → `Backlog` → `Todo` → `In progress` → `In review`.
- Closed: `Done`, `Not planned`, `Duplicate`.

## Planning

- Group work that ships together in a milestone.
- Record hard dependencies as native "blocked by" relationships between issues.

## Worktrees

Work on parallel branches in separate worktrees, so one task does not disturb another:

```sh
git worktree add ../feature-xyz feature/xyz             # existing branch
git worktree add -b feat/42-slug ../feat-42 origin/dev  # new branch from dev
git worktree remove ../feature-xyz                      # when merged
```

## CI, runners and Vercel

- Required checks must pass before promotion to `main`.
- Private repositories run every job that does not need a VM in Docker on self-hosted runners (labels `self-hosted`, `Linux`, `X64`): a `container:` job with a version- and digest-pinned image, or `docker run` when the job needs the Docker daemon. Jobs that need a VM or the host (KVM, NixOS VM tests, Nix builds; labels `kvm`, `nix`) run on the runner itself.
- Public repositories use GitHub-hosted runners, including for heavy jobs.
- The self-hosted runners share one user and one Docker daemon: published ports and `services:` are unreachable, `container:` jobs have no Docker socket, containers that write to the workspace run as root, and container, volume and image names must be unique per run.
- Never run code from fork pull requests on self-hosted runners.
- For Vercel projects, do not duplicate builds, preview deployments or production deployments in Actions. Keep the checks Vercel does not run, such as unit tests, lint and security checks.

## Secrets

Never commit, print or log secret values. Secrets are managed outside the repository.

## Cross-repo work

- File the issue in the repo that owns the work. For example, a new shared UI element goes in the shared component library repo.
- Add `consumer: <repo>` to that issue and `cross-repo`.
- Use GitHub issue dependencies ("blocked by") only when the consuming issue cannot be completed without the other issue. Otherwise just reference it as `org/repo#N`.
- Merge and release the provider first, then update the consumer.
- Public repositories must not reference private repository details. Use generic wording such as "the shared component library".

## Stacked PRs

Use stacks only for dependent changes within one repository. Do not stack across repositories or forks.

- Requirements: `gh` 2.90.0 or newer, `git` 2.36 or newer.
- Install: `gh extension install github/gh-stack`.
- Commands: `gh stack init <branch>`, `gh stack add <branch>`, `gh stack submit`, `gh stack view`, `gh stack sync`, `gh stack rebase`.
- One layer per concern. A layer may depend on the same or a lower layer, for example schema/types, then API, then UI.
- Merge bottom-up. Remaining layers are rebased and retargeted automatically.
- Keep stacks shallow. Independent changes target `dev` separately.
- Reference: https://docs.github.com/en/pull-requests/get-started/about-stacked-prs
