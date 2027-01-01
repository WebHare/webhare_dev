---
name: devkit-cleanup
description: "Use when asked to clean up, shut down, stop or remove unneeded devkit containers (wh devkit:container, podman wh-devkit-* containers) or git worktrees of the WebHare platform, eg. to free memory or disk space in the podman machine or to get rid of worktrees for merged or abandoned branches."
---

# Clean up devkit containers and worktrees

Feature work on the platform leaves devkit containers (see [devkit-containers](../devkit-containers/SKILL.md)) and git
worktrees behind. This skill finds the ones that are no longer needed, stops or removes them, and leaves everything
that may still be in use alone.

Run `wh` through runkit if that's how this session invokes it. Do all git work in the main checkout.

## 1. Take inventory

```bash
wh devkit:container list                 # containers: state, watcher, checkout
podman ps -a --format '{{.Names}}\t{{.Status}}'   # how long each one has been up or down
git worktree list
git fetch -q origin
gh pr list --state all --limit 200 --json number,headRefName,state \
  --jq '.[] | "\(.headRefName) #\(.number) \(.state)"'
```

For every worktree, also check for uncommitted changes, commits that aren't on GitHub and commits that aren't on any
local branch:

```bash
git -C <worktree> status --porcelain --ignore-submodules=none
git -C <worktree> log --oneline @{u}..      # fails if the branch has no upstream: then nothing is pushed
git branch --contains $(git -C <worktree> rev-parse HEAD)   # empty for a detached HEAD with commits on no branch
```

Include submodules in the status check. A submodule that only shows up as modified (eg.
` M whtree/modules/platform/js/certbot/vendor/acme`) usually just has a different commit checked out. That's not work
you'd lose if that commit is on the submodule's remote and the submodule has no changes of its own:

```bash
git -C <worktree>/<submodule> branch -r --contains HEAD   # must list a remote branch
git -C <worktree>/<submodule> status --porcelain          # must be empty
```

Don't use `git cherry` or `git branch --merged` to decide whether a branch is merged: PRs are often squashed or
rebased, so merged commits still look unmerged. Go by the PR state.

A merged PR's remote branch is usually deleted, so its worktree has no upstream to compare with, and a detached HEAD has
no PR under its own name. For those, list the commits that aren't on main or a release branch, and then which of their
titles aren't there either:

```bash
git log --no-merges --format='%h %s' <commit> --not origin/main --remotes='origin/release/*'

git log --since='6 months ago' --format=%s origin/main --remotes='origin/release/*' > <tempfile>
git log --no-merges --format=%s <commit> --not origin/main --remotes='origin/release/*' | grep -vxFf <tempfile>
```

`<commit>` is the branch or the worktree's HEAD. No output from the last command means that every commit was merged, or
has a merged commit with the same title. A title match doesn't prove that the contents are the same, so say so when you
propose to remove a detached HEAD whose commits are on no branch. Any title it does print is work that wasn't merged
under that title: look into it before you propose removal.

Pass the refs to exclude on the command line, exactly like this. `--not` doesn't apply to refs read with `--stdin`, and
`--remotes=origin/main` without a wildcard matches nothing (git reads it as `origin/main/*`). Both mistakes give no
error, but list commits that are on main as unmerged.

## 2. Classify

| What | Condition | Action |
|------|-----------|--------|
| Running container | Not in use (see below) | **Stop** |
| Container | Its checkout no longer exists, or its branch's PRs are all merged or closed | **Remove** (ask first) |
| Worktree | PR merged or closed, no uncommitted changes, nothing unpushed or unmerged (see step 1) | **Remove** (ask first) |
| Anything else | Open PR, uncommitted changes, unpushed commits, no PR yet | **Keep** |

The user may instead ask to remove every worktree that holds nothing that isn't already on its branch, eg. "remove all
worktrees that don't have anything that isn't in their branch". Removing a worktree doesn't delete its branch, so then
also remove worktrees with an open PR, no PR or unpushed commits, as long as:
- the worktree is on a branch (not a detached HEAD), or its HEAD is on another local branch (`git branch --contains`);
- it has no uncommitted changes, including in submodules (see above).

Keep a detached HEAD with commits that aren't on any branch, and any worktree with uncommitted changes: removing those
loses work. The user's request is the confirmation, so you don't need to ask again per worktree.

A running container may be **in use** when:
- its checkout is a worktree in another Claude Code session's scratchpad directory (eg. `/private/tmp/claude-*/.../scratchpad/...` on macOS),
  ie. another session is working with it;
- it was started or used recently (`Up` for minutes rather than hours or days);
- the user mentioned working on that branch in this session.

Leave those running unless the user says otherwise; mention them in the summary.

A branch can have several PRs (eg. `feature/x` closed and `feature/x-2` merged). Check the PR for the worktree's
actual branch. Never touch the main checkout (the first line of `git worktree list`) or the checkout the host's WebHare
runs from.

## 3. Stop unneeded containers

Stopping is cheap and reversible (`start` resumes, `console --detach` starts WebHare again), so do it without asking:

```bash
wh devkit:container stop <name>
```

This also stops the container's file watcher on the host. Check with `wh devkit:container list` that both state and
watcher are down.

## 4. Remove containers and worktrees (after confirmation)

Removing is not reversible: `remove` deletes the container's volume (`wh-devcontainer-<name>`) with its database and
build directory, and a fresh build takes 10 minutes or more. Present the candidates to the user as a table with the
reason for each (eg. "PR #317 merged", "worktree gone", "PR #243 closed") and let them confirm or pick.

Then, per confirmed item, remove the container first, then the worktree:

```bash
wh devkit:container remove <name>
git worktree remove <worktree>
```

Don't use `--force` to get past uncommitted changes: if `git worktree remove` refuses because of them, report that and
leave the worktree. The one exception is a worktree with submodules (the platform has them), which git always refuses
with "working trees containing submodules cannot be moved or removed". Use `git worktree remove --force` for such a
worktree only right after checking that `git -C <worktree> status --porcelain --ignore-submodules=none` is empty, or
only lists submodules whose commit is on their remote (see step 1).

After that:
- `git worktree prune` cleans up the administration of worktrees whose directory was deleted by hand.
- Only delete the local branch (`git branch -d <branch>`, never `-D`) when the user asked for it. `-d` refuses branches
  that aren't merged locally, which includes squash-merged ones; ask before forcing it.

## 5. Prune images (optional)

Every rebuild of the devcontainer or other images leaves the previous build behind as an untagged `<none>` image.
These are safe to remove, but ask first: the next build may lose cache hits.

```bash
podman image prune -f
```

`podman system df` counts every image without a container as reclaimable and adds up shared layers, so its
"reclaimable" figure overstates what you'll get back. Don't remove tagged images (`podman rmi`) without asking: other
projects may need them, and several tags often name the same image, so removing one tag frees nothing. Never use
`podman rmi -f` or `podman system prune`: they also remove containers and their data.

## 6. Report

End with what was stopped, what was removed, and what was kept and why (eg. "webhare-tasks: in use by another
session", "pdf-metadata-js: PR #316 still open"). `podman system df` shows how much disk space the podman machine uses
afterwards.
