# Commands

Human-readable output reserves green for completed actions, yellow for warnings
and missing worktrees, and red for errors when supported by the terminal.
Headings and main worktree labels are bold; detached labels and bullet markers
are dim. Routine information stays plain.
Set `NO_COLOR=1` to disable colors or
`FORCE_COLOR=1` to request them when piping output (overriding `NO_COLOR`).
`--json` output stays plain.

Initialize a manifest:

```bash
wf init [main-folder]
```

The **main worktree** is Git's original checkout, whose `.git` directory holds
repository metadata. It is independent of the branch name: checking out a
branch named `main` in a linked worktree does not make that worktree the main
worktree. The manifest's `repo.root` is this main worktree and is the source
root for all `shared` entries. Exactly its worktree entry has `isMain: true`.

You can run `wf init` inside either the main or a linked worktree, or pass either
worktree's folder to `wf init [main-folder]`. Both record the same actual main
root. The manifest is written in the directory where you run the command;
initialization refuses to overwrite an existing `workforest.yaml`. Commands
continue to find manifests in the current directory or the existing repository
ancestor locations; initialization in a linked worktree does not create a
central manifest for sibling worktrees.

Workforest supports repositories with an available main checkout and its Git
common directory at `<main-worktree>/.git`. Bare repositories, separate Git
directories, and inconsistent main-worktree registrations are rejected.
Before create or sync changes anything, it verifies that `repo.root` and the
manifest's main marker identify the actual main worktree. If an older manifest
records a linked source root, correct `repo.root` and its `isMain` markers to
match Git, or back up the manifest and reinitialize it, retaining your sharing
entries and exclusions. Sync leaves the main source worktree untouched.

Create a worktree:

```bash
wf create <folder> <branch-name>
```

Sync the manifest and shared links:

```bash
wf sync
```

List manifest worktrees without syncing, including missing paths:

```bash
wf list
wf list --json
```

Check all worktrees or one worktree identified by branch name or path:

```bash
wf status
wf status feature/a
wf status ./feature-a --json
```

Status exits with `0` when healthy, `1` when drift is found, and `2` when the
check cannot run. It does not repair links or refresh the manifest; use `wf sync`
to repair supported drift. Inventory drift uses stable finding codes:
`worktree_branch_mismatch` for a changed branch, `worktree_detached_mismatch`
when the manifest and Git disagree about detachment, and
`worktree_main_mismatch` when the cached main role differs from Git. Status
checks the live main role when deciding which worktree is the shared source;
its JSON remains `{ "level": "...", "findings": [...] }`.

Remove a non-main worktree by branch name or path:

```bash
wf remove feature/a
wf remove ./feature-a --force
wf remove feature/a --delete-branch
```

Removal refuses dirty worktrees unless `--force` is given; force removal discards
their local changes. Branches are kept by default. `--delete-branch` uses Git's
safe deletion check and keeps unmerged branches. An already-missing directory
is pruned from Git and the manifest. The main worktree cannot be removed.

Removal reads current Git registrations before pruning or deleting anything.
If a cached branch target points to a worktree that has switched branches or
detached, the command refuses that obsolete association, even if another
worktree now uses the old branch. Use the intended worktree's path or run
`wf sync` to refresh the inventory before selecting a branch. Path-based
`--delete-branch` acts on the current branch; detached worktrees have no branch
to delete. Safe branch deletion can fail after worktree removal: the branch
is retained, the manifest is reconciled, and the command reports the failure.

For all available flags, run `wf --help` or `wf <command> --help`. See [Worktree hooks](Worktree-hooks) for hook commands and lifecycle behavior.
