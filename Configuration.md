# Configuration

The parser supports the manifest structure shown below, rather than the full
YAML language. Quote source names containing colons or spaces. Double-quoted
keys and values use JSON string escapes; single-quoted strings escape an
apostrophe by doubling it (`'owner''s:settings'`). Rewrites preserve these
names, descriptions, sharing options, and exclusions, using double quotes where needed.

Example `workforest.yaml`:

```yaml
version: 1
repo:
  name: main
  root: /path/to/repo/main
worktrees:
  - path: /path/to/repo/main
    branch: main
    isMain: true
  - path: /path/to/repo/feature-a
    branch: feature/a
    isMain: false
    description: "Experiment with the new login flow"
    ignoreShared:
      - .env
shared:
  .env: .env
  assets/:
    target: assets/
  .env.local:
    target: .env.local
    copy: true
```

Behavior:

- `shared` accepts both `source: target` and `source:` with a nested `target` key; both create symlinks by default
- Add `copy: true` to a nested entry to copy a file or directory instead of linking it; `copy: false` creates a symlink
- `wf create` and `wf sync` create missing copies from the main worktree and preserve existing targets, so worktree edits remain independent
- `wf sync --refresh` replaces all copied targets; `wf sync --refresh .env.local` refreshes only the given source or target path (also supports individual files within a glob)
- `wf status` checks that copies exist and match the source's file or directory type; it does not compare their contents
- `description` is an optional note for each worktree; create, sync, and remove preserve it when rewriting the manifest
- Use a quoted string for descriptions with punctuation; multiline notes can use `\n` escapes inside double quotes (YAML block scalars such as `|` are unsupported)
- `ignoreShared` lets one worktree opt out of specific `shared` entries
- glob-style shared entries such as `node_modules/**/*` are supported

Shared globs match files, including hidden entries. `*` matches within one path
segment: `assets/*.txt` selects text files directly inside `assets`, without
recursing or selecting JSON files. A complete `**` segment matches zero or more
segments: `assets/**/*.txt` also selects nested text files. Targets must end in
`/`; paths below the directory preceding the first wildcard retain their
hierarchy. Literal prefixes within wildcard segments work too, such as
`assets/report-*.txt`. Missing source directories produce no shared targets.
Create, sync, and status use the same matching rules. Exclusions match the exact
source key, and selective copy refresh accepts an individual source or target
path within the selected files.

Question-mark wildcards, character classes, brace expansion, extglobs, escaped
wildcards, and embedded double stars such as `file**.txt` are unsupported and
produce an explicit configuration error. Workforest does not expand these forms
into a directory selection.

Copy refresh prepares a complete replacement beside the destination before
moving its old contents. If preparation fails, the old copy remains untouched.
If installation fails after the old target was moved aside, Workforest restores
that target, including a destination symlink without changing its referent.
If restoration or cleanup fails, the error identifies the retained recovery
paths and what to inspect or restore. A cleanup error can occur after the new
copy was installed; the diagnostic states that the target was replaced. After
correcting a source or filesystem problem, retry `wf sync --refresh` (or select
one source or target). This preservation applies to each copy independently;
earlier completed entries and Git operations are not rolled back as a group.

Sharing destinations must be strictly inside their destination worktree. Targets
cannot be the worktree root, contain a `.git` component, alias Git metadata,
overlap any shared source, or overlap another planned target. Existing ancestor
symlinks are resolved during validation, so a directory link cannot redirect a
write outside the worktree or onto source data. A target symlink itself can be
replaced safely: its referent is preserved. External shared sources remain
supported when these destination and source-preservation rules hold.

Create validates the configuration before creating a branch or worktree. Sync
validates every available destination before pruning or changing shared files.
Sharing rechecks the complete plan against the filesystem immediately before
application, including ancestors materialized by a new checkout. A checkout
that introduces an unsafe ancestor can therefore fail after Git creation; it
is retained for inspection and recovery. These checks do not coordinate with
concurrent filesystem changes and do not make Git and filesystem operations a
transaction.
