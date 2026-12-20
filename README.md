<p align="center">
  <img src="https://raw.githubusercontent.com/Stanislas-Poisson/dotfiles/main/assets/banner.png" width="720" alt="dotfiles: the shell setup of Stanislas Poisson" />
</p>

# dotfiles

**A thin Bash setup for Debian on WSL2: one file per topic, and secrets that never reach the shell.**

[![CI][ci-badge]][ci]
[![License][license-badge]][license]

The shell setup of Stanislas Poisson (Debian on WSL2): a thin `~/.bashrc` that loads one file per topic from `~/.bashrc.d/`, a prompt that shows the state of the repository at a glance, and the small tooling that keeps secrets out of the shell and out of Git.

## The principle

- **No secret in this repository.** Tokens live outside, in `~/.config/tokens/`, one file each, readable by the owner only. A pre-commit hook and the CI refuse anything that looks like a secret.
- **A token reaches only the process that needs it.** `claude`, `ghp`, `ghz`, `gha` and `ghr` load the tokens in a sub-shell for one command. The terminal itself never holds them.
- **One topic per file, loaded once.** The files can be sourced again safely: PATH entries are deduplicated and the prompt hook is added once.
- **Expiry is tracked.** A list of names and dates warns when a secret expires soon.

## Install

```bash
git clone git@github.com:Stanislas-Poisson/dotfiles.git ~/code/Stanislas-Poisson/dotfiles
~/code/Stanislas-Poisson/dotfiles/install.sh
exec bash
```

`install.sh` links `~/.bashrc`, `~/.bashrc.d` and `store-token`, `gsync` and `ovh-status` in `~/.local/bin` to the repository, creates `~/.config/tokens` (mode 700), enables the pre-commit hook, and creates `~/.config/tokens/expiry.list` from the example when it is missing. An existing file is moved to `<name>.bak-<date>`, never deleted. The script can be run again safely.

Requires bash 5 and git. The commands below also use `claude`, `gh` and `ssh`.

## Layout

| Path | Purpose |
| :--- | :--- |
| `bashrc` | Linked as `~/.bashrc`. Interactive guard, loads `~/.bashrc.d/*.sh` in order, then the optional `~/.bash_aliases` (local, not versioned). |
| `bashrc.d/00-env.sh` | Environment, PATH, history, colors, `shopt` options, arrow-key history search. |
| `bashrc.d/10-prompt.sh` | Prompt: time, user and host, exit code on failure, shortened path, cached git status. |
| `bashrc.d/20-aliases.sh` | Aliases (ls, git, docker, safety, navigation). |
| `bashrc.d/30-functions.sh` | `maj`, `mkcd`, `extract`, `psg`, `serve`, `vps-clear`, `myip`. |
| `bashrc.d/40-wsl.sh` | WSL only: `explore`, `open`. |
| `bashrc.d/50-tools.sh` | Bash completion. Node is the system package, there is no version manager. |
| `bashrc.d/60-ai-tokens.sh` | `claude`, `ghp`, `ghz`, `gha`, `ghr`: load tokens for one process only. |
| `bashrc.d/70-token-expiry.sh` | `tokens` command and the warning shown when a secret expires soon. |
| `bin/store-token` | Stores a secret in `~/.config/tokens/<NAME>.env` without showing it. |
| `bin/ovh-status` | Lists the OVHcloud services with their expiry and renewal mode (read only, needs the OVH API token in `~/.config/tokens`). |
| `bin/gsync` | Fetches and fast-forwards every Git repository under the roots of `~/.config/gsync.json` (local, not versioned), skips the `ignore` list, prints one line per repository. `-n` changes nothing, `--clean` also deletes the local branches whose remote is gone and already merged. |
| `tokens/expiry.list.example` | Format of the expiry list (names and dates only). |
| `scripts/check-secrets.sh` | Secret scanner, run by the pre-commit hook and by the CI. |
| `install.sh` | Links everything into `$HOME`. |

## Prompt

```text
(18:34:36) user@host ✗ 1
~/code/project
git: main +2 ~1 ?3 📦1 ↑1 ↓2
>
```

| Symbol | Meaning |
| :--- | :--- |
| `✗ N` (red) | The last command failed with exit code N. Hidden on success. |
| `+N` | N staged files. |
| `~N` | N modified, unstaged files. |
| `?N` | N untracked files. |
| `📦N` | N stashes. |
| `↑N` | N commits to push. |
| `↓N` | N commits to pull. |
| `✓` | Clean working tree. |

The git status is cached for 2 seconds to keep large repositories fast.

## Commands

| Command | What it does |
| :--- | :--- |
| `claude` | Starts Claude Code with the tokens of `~/.config/tokens/*.env` loaded into that process only (sub-shell and `exec`). |
| `ghp ...` / `ghz ...` / `gha ...` / `ghr ...` | Runs `gh` with the personal, Zairakai, archived-organisation or The-White-Rabbits token, for one command. |
| `tokens` | Lists the secrets with the days left before expiry (red under 15 days, yellow under 31). |
| `store-token NAME` | Stores a secret read silently into `~/.config/tokens/NAME.env`. |
| `ovh-status` | OVHcloud services with the days left before expiry; a service renewed by hand and close to expiry is marked. |
| `maj` | Updates Debian (apt) and the global npm tools. |
| `mkcd`, `extract`, `psg`, `serve`, `myip` | Small helpers. |
| `vps`, `vps-clear` | SSH to the host `vps` of `~/.ssh/config`, forget its known_hosts entry. |
| `reload` | Restarts the shell (`exec bash`). |

Shell options: `autocd` (type a directory to enter it), `cdspell` (fixes small `cd` typos), `globstar` (`**` matches recursively). The Up and Down arrows search the history for what is already typed. The history is written after every command, so terminals share it.

## Secrets

- Each secret is one file `~/.config/tokens/<NAME>.env` (mode 600, directory mode 700), created with `store-token`. Only `claude`, `ghp`, `ghz`, `gha` and `ghr` load them, for the duration of the command.
- `~/.config/tokens/expiry.list` holds `NAME YYYY-MM-DD description` lines. At shell start, a single line is printed when something expires within 14 days. `tokens` shows the full list.
- `scripts/check-secrets.sh` blocks a commit that contains a known token format, a private key header or a hard-coded password assignment. It only warns about public IPv4 addresses. Run it on the whole repository with `scripts/check-secrets.sh --all`.
- Tokens are created with an expiry (90 days to 1 year): the list above reminds the date.

## Node

Node.js is the system package from NodeSource (current LTS), kept up to date by `maj`. Global npm tools install in `~/.local` (`prefix` in `~/.npmrc`), so neither `sudo` nor a version manager is involved. `~/.npmrc` also sets `fund=false` and `update-notifier=false` to keep the output quiet.

## Uninstall

Remove the links (`~/.bashrc`, `~/.bashrc.d`, and `store-token`, `gsync`, `ovh-status` in `~/.local/bin`) and move back the `*.bak-<date>` files that `install.sh` created. Nothing else is touched.

## Development

ShellCheck and the secret scan run in the CI and must stay clean. The workflow and the commands are in [CONTRIBUTING.md](CONTRIBUTING.md). Security reports: [SECURITY.md](SECURITY.md).

## Statistics

<details>
<summary>Show the statistics</summary>

<p>
  <img src="https://raw.githubusercontent.com/Stanislas-Poisson/Stanislas-Poisson/main/assets/projects/dotfiles.svg" width="416" alt="Statistics of dotfiles" />
  <img src="https://raw.githubusercontent.com/Stanislas-Poisson/Stanislas-Poisson/main/assets/charts/projects/dotfiles/activity.svg" width="416" alt="Activity of dotfiles" />
  <img src="https://raw.githubusercontent.com/Stanislas-Poisson/Stanislas-Poisson/main/assets/charts/projects/dotfiles/punch-card.svg" width="416" alt="Punch card of dotfiles" />
  <img src="https://raw.githubusercontent.com/Stanislas-Poisson/Stanislas-Poisson/main/assets/charts/projects/dotfiles/releases.svg" width="416" alt="Releases of dotfiles" />
</p>

</details>

## License

[MIT](LICENSE). Copyright (c) 2026 Stanislas Poisson.

[ci]: https://github.com/Stanislas-Poisson/dotfiles/actions/workflows/ci.yml
[ci-badge]: https://github.com/Stanislas-Poisson/dotfiles/actions/workflows/ci.yml/badge.svg
[license]: LICENSE
[license-badge]: https://img.shields.io/github/license/Stanislas-Poisson/dotfiles
