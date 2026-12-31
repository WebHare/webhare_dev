---
name: devkit-containers
description: "Use when building, running or testing WebHare platform changes from a git worktree in an isolated Linux (dev)container with wh devkit:container (create, exec, console, start, stop, recreate, remove, list), eg. to run wh make install, wh console or wh runtest for a feature branch without touching the host's own WebHare, or when file changes don't seem to reach a devkit container."
---

# Testing a worktree in a devkit container

`wh devkit:container` runs a WebHare source checkout, usually a git worktree, inside a long-running podman container
based on the devcontainer image. Use it to build and test a branch without touching the WebHare installation the host
runs from. [doc/devkit-containers.md](https://github.com/WebHare/platform/blob/main/doc/devkit-containers.md) in the
WebHare platform repository describes how containers are set up; this skill is the workflow.

`wh devkit:container` was added in WebHare 6.2. Check that `wh devkit:container --help` lists its subcommands before
using it.

Run `wh devkit:container` with the **host's** `wh` (through runkit if that's how this session invokes `wh`). It manages
podman on the host, and its subcommands run commands inside the container for you.

## 1. Check prerequisites

1. `podman machine list` must show a running machine. If not, ask the user to start it.
1. `podman image exists localhost/webhare/platform:devcontainer` must succeed. If not, build the image from the
   worktree with `addons/docker-build/build-devcontainer.sh`. This takes a while; run it in the background.
1. Check for an existing container for the worktree with `wh devkit:container list` and reuse it (`start` it if it's
   stopped) instead of creating a second one.

## 2. Create the container

```bash
git worktree add .claude/worktrees/<topic> feature/<topic>   # if the worktree doesn't exist yet
wh devkit:container create [--ci] <name> .claude/worktrees/<topic>
```

Always add `--ci`, unless you are certain you won't be running any tests from the `webhare_testsuite` module (like
when working on modules). It can't be added later with `recreate`.

`create` initializes the worktree's submodules on the host, creates the container and starts it together with a file
watcher on the host. Never use the checkout the host's WebHare runs from: the build writes Linux binaries into it.
`create` refuses it unless you pass `--force`, which you shouldn't.

### Mounting modules
To test a module against the worktree's WebHare, add `--module <module>` (repeatable). Pass a path to the module, or
the name of a module installed in the host's WebHare to mount the directory it's installed from. Modules are mounted in
`/opt/whmodules/<module>`, and the watcher forwards changes in them like changes in the worktree. Check that WebHare
finds a module with `wh devkit:container exec --no-tty <name> wh getmoduledir <module>`. Modules can be chosen at
`create` time, or added later with `recreate --module`.

### CI mode
Pass `--ci` to `create` to set `WEBHARE_CI=1` in the container, so WebHare behaves as it does on a CI runner.

**Always pass `--ci` when the work involves anything frontend in the platform**: browser or JS tests (`/.system/jstests/`,
`@webhare/test-frontend`), published pages, forms, asset packs, or changes to pages or UI that you will check in a
browser. Also pass it to reproduce a CI-only failure. Leave it out only for command line work. If
you're unsure, pass it; it's cheaper than finding out later that a test only fails (or passes) without it.

### Git inside the container
A worktree's `.git` is a file pointing into the main repository's `.git` directory. `create` mounts that directory
read-only at its host path: `wh make install` needs git to record the commit, branch and origin in its build info, and
fails without it. Git commands that only read (`log`, `show`, `rev-parse`, `diff`) work inside the container; anything
that writes (commit, checkout, branch) fails. `git status` inside the container doesn't work either, because the
submodules' `.git` files hold relative paths that only resolve on the host.

Do all git work on the host, in the worktree: the container sees the same files. Pass `--writable-git` only if
something inside the container must change the repository. Anything run in the container can then change your
repository's branches, index and objects. It can only be chosen at `create` time; to change it, `remove` and `create`
the container again (`remove --keep-volumes` keeps the build and database).

## 3. Build and run WebHare

Use `--no-tty` for every `exec` and `console` call: an agent's shell may look like a terminal but can't interact with
one. Long-running commands should write their output to a file inside the container, so it survives if your session or
the command's process on the host ends:

```bash
wh devkit:container exec --no-tty <name> bash -c 'wh make install > /opt/whdata/make.log 2>&1; echo "make exit=$?" >> /opt/whdata/make.log'
wh devkit:container exec --no-tty <name> tail -5 /opt/whdata/make.log
# make sure NPM packages are installed
wh devkit:container exec --no-tty <name> wh fixmodules
```

The first build compiles everything and takes 10 minutes or more; later builds are incremental.

Start WebHare in the background and wait for it:

```bash
wh devkit:container console --detach <name>
wh devkit:container exec --no-tty <name> wh waitfor poststartdone
wh devkit:container exec --no-tty <name> bash -c 'wh catlog servicemanager | tail -20'
```

`wh devkit:container list` shows the rescue port URL (`http://127.0.0.1:<port>/`) to reach this WebHare from the host.

## 4. Test changes

- Run tests inside the container: `wh devkit:container exec --no-tty <name> wh runtest <test>`.
- Edit files on the host, in the worktree. While WebHare runs in the container, the watcher reports changed, new and
  deleted files to its `watchsourcefiles` service with `wh event invalidate-file`, so WebHare reacts as it would on a
  local install (services restart, siteprofiles recompile).
- A worktree whose branch predates `wh event invalidate-file` won't pick up changes made on the host. Rebase it onto a
  newer main, or restart the affected services yourself.
- A test that fails with `Cannot find module '<package>'` needs the npm packages of the modules in the container (eg.
  `openid-client` for `webhare_testsuite`). Run `wh devkit:container exec --no-tty <name> wh fixmodules` to install
  the missing ones, then run the test again.
- C++ changes, changed dependencies and other build changes need `wh make install` again. Stop WebHare first
  (`wh devkit:container exec --no-tty <name> wh service shutdown` or stop and start the container).

If WebHare doesn't pick up a change, check whether `list` shows the watcher as running (`start` restarts it) and its
log in `$TMPDIR/wh-devkit/<name>.watcher.log` on the host.

## 5. Clean up

- `wh devkit:container stop <name>` stops the container and its watcher. `start <name>` resumes it; WebHare itself
  must be started again with `console`.
- `wh devkit:container remove <name>` removes the container and its volumes: its database, build directory and
  `node_modules`. Add `--keep-volumes` to keep them for a container you'll create again with the same name. The worktree is never touched; remove it with `git worktree remove`
  when the user agrees.
- To find and clean up all containers and worktrees that are no longer needed, see
  [devkit-cleanup](../devkit-cleanup/SKILL.md).

## 6. Modifying the container
- To change the settings of an existing container, use `wh devkit:container recreate <name>` with the desired options.
  This stops the running WebHare, replaces the container with one created from the updated image, and keeps its
  volume (build directory and database) and the worktree. Any changes made inside the container outside its volume
  will be lost.
  Use `--module <module>` to add modules (they can't be removed again) and `--image <image>` to specify
  a custom image.

## Troubleshooting

- **`configure: error: newly created file is older than distributed files`**, or make rebuilding everything: the podman
  VM's clock is behind the host's (`create` and `start` warn about this). Fix it with
  `podman machine ssh "sudo date -u -s @$(date +%s)"` and build again. If the warning says the machine runs a Podman 5
  OS, tell the user it can be fixed for good with `podman machine os apply` (the warning has the exact command). Don't
  run it yourself: it restarts the machine and stops every container in it.
- **`Library modified during compilation process`** during `wh make install`: something compiled HareScript while the
  build was precompiling. Don't run other `wh` commands in the container during a build, then build again.
- **The build needs a newer Node, Emscripten or other prerequisite than the container has**: the devcontainer image is
  outdated. Ask the user to rebuild it with `addons/docker-build/build-devcontainer.sh`, then run
  `wh devkit:container recreate <name>`. That replaces the container with one created from the rebuilt image, with the
  same settings, and keeps its volume (build directory and database) and the worktree. It stops a running WebHare.
