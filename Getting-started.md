# Getting started

## Install

Install Git and Bun, then clone and install Workforest:

```bash
git clone https://github.com/Poto-si/workforest.git
cd workforest
sh install.sh
wf --help
```

The installer places `wf` in `~/.local/bin`. Add that directory to your `PATH` if needed. See [Installation](Installation) for other options.

## Initialize your project

From your project's original Git checkout:

```bash
wf init
```

This creates `workforest.yaml`. The original checkout is the **main worktree**, regardless of its branch name. Its files provide the sources for sharing.

## Configure shared files

Keep the generated `repo` and `worktrees` entries. Add a `shared` section like this, using files that already exist in the main worktree:

```yaml
shared:
  .env: .env
  .env.local:
    target: .env.local
    copy: true
```

`.env` is symlinked into linked worktrees, so edits affect the shared source. `.env.local` is copied; each worktree can edit its own copy. Ordinary sync preserves existing copies. Use [Configuration](Configuration) for exclusions, directories, globs, and copy refresh.

## Create and inspect a worktree

Run these commands from the main checkout containing your manifest. Choose an unused branch name and a sibling folder that does not exist:

```bash
wf create ../feature-login feature/login
wf list
wf status
```

You can now work in `../feature-login` while keeping your original checkout available. Return to the manifest directory to run the remaining examples.

## Reconcile changes

After editing sharing configuration or changing worktrees with Git, refresh the manifest and shared links:

```bash
wf sync
```

`wf status` checks for drift without changing anything. See [Commands](Commands) for exit codes and target selection.

## Remove a finished worktree

When the worktree has no local changes:

```bash
wf remove feature/login
```

The branch is kept. Use `--delete-branch` to request Git's safe branch deletion check. See [Troubleshooting](Troubleshooting) if an operation partially completes.
