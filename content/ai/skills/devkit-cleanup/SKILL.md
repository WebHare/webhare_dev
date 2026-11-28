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

For every worktree, also check for uncommitted changes and commits that aren't on GitHub:

```bash
git -C <worktree> status --porcelain --ignore-submodules | wc -l
git -C <worktree> log --oneline @{u}..      # fails if the branch has no upstream: then nothing is pushed
```

Don't use `git cherry` or `git branch --merged` to decide whether a branch is merged: PRs are often squashed or
rebased, so merged commits still look unmerged. Go by the PR state.

## 2. Classify

| What | Condition | Action |
|------|-----------|--------|
| Running container | Not in use (see below) | **Stop** |
| Container | Its checkout no longer exists, or its branch's PRs are all merged or closed | **Remove** (ask first) |
| Worktree | PR merged or closed, no uncommitted changes, nothing unpushed | **Remove** (ask first) |
| Anything else | Open PR, uncommitted changes, unpushed commits, no PR yet | **Keep** |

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
git worktree remove <worktree>       # never --force; if it refuses, report why and leave it
```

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
