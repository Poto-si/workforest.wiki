# Installation

Requirements: Git and Bun available locally, plus a POSIX shell for the installer. Git is required when running `wf`; Bun is required to build and install it.

Clone the repository first:

```bash
git clone https://github.com/Poto-si/workforest.git
cd workforest
```

### Run locally

Install dependencies with `bun install`, then run the CLI from source with Bun:

```bash
bun src/cli.ts --help
```

### Install with shell script

Install to `~/.local/bin`:

```bash
sh install.sh
```

Override the destination:

```bash
BIN_DIR="$HOME/bin" sh install.sh
```

### Build from source

Install dependencies:

```bash
bun install
```

Build the Bun-targeted bundle:

```bash
bun run build
```

This writes the built artifact to `dist/cli.js`.

Build a standalone `wf` binary:

```bash
bun run build:bin
```

This writes the compiled executable to `./wf`.

Run tests:

```bash
bun test
```

The installer builds a standalone executable. Ensure `~/.local/bin` (or your chosen installation directory) is on your `PATH`.
