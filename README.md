# bmoi

**Keeps a folder of dotfiles and the live files in your home in step — and knows which side you
edited, so it never has to ask.**

[Install on Ubuntu](#install-on-ubuntu) · [Use](#use) · [Watch](#watch) · [Build and test](#build-and-test)

![Title card for bmoi](assets/social-preview.png)

*A generated title card from this repo, not a screenshot of a run: a `dot_bashrc` entry in the
dotfiles folder flowing to `~/.bashrc`.*

Point bmoi at one dotfiles folder and it syncs the files listed there with the copies in your home.
It remembers the hash of the last live bytes it saw for each file, so the side you changed wins: a
live edit is copied back into the repo, a repo edit is written to your home, and the repo copy is
backed up before it is replaced. No runtime helper is required, there is no question it can ask,
and with no saved record it reports the difference and leaves both copies alone until you pass
`--adopt`. Blood is pre-alpha and this is a young personal tool: keep your dotfiles in Git.

## How a run decides

| What bmoi sees | What it does |
|---|---|
| Live bytes and mode match the repo | Nothing |
| Bytes match but the execute bit or owner-only mode is wrong | Fixes the mode in place |
| Live still matches its recorded hash, so the repo changed | Writes the repo version to the live file |
| Live changed since the record (plain file or link) | Copies the live edit into the repo, after backing up the repo file |
| Live template differs from its recorded render | Leaves it alone and reports `live file is not template source` |
| No record for the file | Leaves the live file alone and reports it; `--adopt` replaces a regular file or template after a backup |
| Live bytes look like a GitHub, OpenAI, Slack or AWS key, or a private key block | Keeps the live file and reports it instead of copying it into the repo |

The no-record and secret rows are deliberate: without a record, writing either side would overwrite
an edit or invent one, and `--adopt` is the explicit first-copy opt-in. State and backups live in
`$XDG_STATE_HOME/bmoi/` (`~/.local/state/bmoi/` when unset).

## Use

```sh
bmoi --adopt --repo ~/linux-config    # bootstrap: adopt differing live files
bmoi --repo ~/linux-config            # sync the listed files
bmoi --repo ~/linux-config --dry-run  # show what would change
bmoi --repo ~/linux-config ~/.bashrc  # sync one listed file or folder
bmoi                                  # use the repo from the config file
```

`--adopt` is for the first run on a machine: it writes a differing live file even when bmoi has no
saved record for it, after copying the old live file into the backup folder. Without it, a differing
file with no record is left alone and reported. `--plain` drops the emoji from normal output.

| Exit code | Meaning |
|---|---|
| 0 | everything settled |
| 1 | a file failed or the sync list was refused; the rest still ran |
| 2 | bad arguments |
| 3 | finished, but some live files were left alone |

## Watch

`bmoi watch [--repo DIR] [--plain]` keeps syncing: it scans the repo and every listed live file
every second, waits for 300 ms of quiet, then runs the same locked sync. It pauses while the repo is
not on `main` or while git holds a merge, rebase, cherry-pick or index marker; worktrees are not
watched. SIGINT and SIGTERM stop it cleanly, and `sync-paths` is reloaded when it changes, so added
or removed lines take effect without a restart. A service health check can read
`~/.local/state/bmoi/watch.heartbeat`, rewritten every scan tick.

## Tech stack

| Layer | Choice | Why |
|---|---|---|
| Language | Blood 0.0.25, built with clang 19 | Compiles to one native binary; the pin matches the toolchain the bootstrap installs, and the target needs no interpreter |
| Sync list | `sync-paths`, JSON Lines exact allowlist | No globs or folder scans; an unsafe entry is refused by file and line |
| Change detection | Per-file content hash in the state file | Tells a live edit from a repo edit without trusting timestamps or inotify history |
| File operations | POSIX primitives through Blood's standard library | Atomic staging writes, symlinks, execute bits and a 0700 backup folder |
| Watch | One-second stamps, a 300 ms quiet window, one locked sync | Idempotent rescans; pauses on git operations instead of fighting them |
| Tests | Blood unit tests plus pytest end-to-end tests | Every end-to-end case gets a real binary, a throwaway home, a state folder and a `PATH` with no `chezmoi` |
| Packaging | Bash `scripts/build` and `scripts/install` | One reproducible build path and one Ubuntu bootstrap path |

## Install on Ubuntu

One opinionated command bootstraps a fresh Ubuntu machine with this tool and the default
`Kevin-Mok/ai-cli-workflow` dotfiles checkout at `~/linux-config`: apt dependencies, the Blood
0.0.25 toolchain, a `bmoi` build, the bmoi config, `bmoi --adopt --repo ~/linux-config`, fish as
the login shell and generated aliases. It overwrites live files after backing them up, so it is
meant for a fresh machine or your own setup; `chezmoi` is not needed.

```sh
curl -fsSL https://raw.githubusercontent.com/Kevin-Mok/bmoi/main/scripts/install | bash
```

`scripts/install --dry-run` prints the plan. `--yes` uses passwordless sudo; `--no-ai`,
`--no-services`, `--no-shell` and `--no-dotfiles` skip phases; `--plain`, `--quiet` and `--json`
change only the reporting. `--blood-apps` clones the Blood dev tree and builds the Blood CLI apps
with `blood-cli`; `--blood-projects` builds every Blood project in `~/coding` with
`build-blood-projects`, which keeps going when one project fails. [docs/cli-setup.md](docs/cli-setup.md)
records what the setup is and the manual steps that remain (sudo password once, log out for the new
login shell, credentials).

## Where the dotfiles are

`--repo DIR` wins. Without it, bmoi reads `$XDG_CONFIG_HOME/bmoi/config.toml`
(`~/.config/bmoi/config.toml` when unset):

```toml
repo = "~/linux-config"

[data]
hostname = "nzxt"
gui = true
```

With no repo set it stops with a message naming both. `~` is expanded and a relative path resolves
from the working folder. The `[data]` table feeds templates with strings, integers and booleans;
flat keys are read as `.key`, and a nested lookup such as `.a.b` reads the flat key `"a.b"`.
Built-ins are `.chezmoi.homeDir`, `.chezmoi.sourceDir`, `.chezmoi.os`, `.chezmoi.username` and
`.chezmoi.hostname`. Malformed data fails the run with the config path and line.

## What syncs: `sync-paths`

`sync-paths` in the dotfiles folder is the only list. It is JSON Lines, not globs: line 1 must set
`"default": "deny"` and `"format": "exact-allowlist"`, and every later non-blank line is one JSON
string holding a source-relative path. Nothing outside the list syncs, nothing is scanned, a listed
path that is missing is skipped quietly, deletes are never synced in either direction, and a list
with no path lines is refused.

The list is refused, naming the file and line, when an entry is absolute or has a `..`, `.` or
empty component; repeats an earlier target; has a parent folder that is a symlink; carries an
attribute bmoi does not handle (`encrypted_`, `readonly_`, `run_`, `external_`, `remove_`,
`modify_`, `create_`, `exact_`, `empty_`, `.literal` and the rest); or names a link template
(`symlink_*.tmpl`), since template sources are plain files only.

Names follow [chezmoi](https://github.com/twpayne/chezmoi)'s scheme: `dot_bashrc` is `~/.bashrc`,
`private_`, `executable_`, `symlink_` and `literal_` mean what they do there, and `.tmpl` marks a
template. A `.tmpl` source is rendered before syncing and its rendered bytes are what bmoi compares
and writes. Templates support literal text, `{{ expr }}`, `{{ if }}`/`{{ else if }}`/`{{ else }}`/
`{{ end }}`, `.key` and `.a.b` variables, double-quoted strings, `eq`, `and`, `or`, `not` and
parentheses — no trim markers, pipes or includes. A missing key or malformed template fails that
one file and the rest of the run continues; a live file that differs from its recorded render is
left alone (edit the template or the data instead). Rendering happens once per scan, so a data edit
is noticed by `bmoi watch`.

## Build and test

Linux, Blood 0.0.25 (the projects' pin) and clang 19:

```sh
scripts/build      # installs ~/.local/bin/bmoi; BMOI_DEST overrides the path
```

If your default `blood` is newer than 0.0.25, prefix the command with `BLOOD_TOOLCHAIN=0.0.25`; the
pin refuses to build otherwise. `BLOOD_CC` overrides `clang-19`.

```sh
(cd src && PATH="$HOME/.blood/bin:$PATH" BLOOD_TOOLCHAIN=0.0.25 BLOOD_CC=clang-19 blood test)
PATH="$HOME/.blood/bin:$PATH" BLOOD_TOOLCHAIN=0.0.25 python3 -m pytest tests
PATH="$HOME/.blood/bin:$PATH" BLOOD_TOOLCHAIN=0.0.25 BMOI_E2E=1 python3 -m pytest tests/test_install.py   # Docker, throwaway user
```

The end-to-end tests build the real binary, give every run a throwaway home, state folder and `PATH`,
and assert that no `chezmoi` is called. `test_install.py` also has the opt-in Docker test that runs
`scripts/install` as a temporary Ubuntu user and checks the login shell, aliases, `PATH`,
`AGENTS.md`, skills and bmoi state.

## Honest limits

- It never deletes files in either place, never decrypts or fetches anything, never runs `chezmoi`,
  `git` or another external program during a sync (`bmoi watch` calls `notify-send` only to report a
  failed sync), and never commits or pushes.
- A live file with no recorded hash stays reported until you compare the two copies and choose; a
  retry does not invent a baseline. A state file from the previous build still loads.
- A live edit whose bytes look like a GitHub, OpenAI, Slack or AWS key, or a private key block, is
  left in place and reported instead of copied into the repo.
- Blood is pre-alpha, so small gaps can still surprise you.

## Credit and license

The file-naming scheme and the idea come from chezmoi by Tom Payne, which does far more. bmoi is
separate, shares no code with it, does not need it at runtime and is not affiliated with it.
[MIT](LICENSE).
