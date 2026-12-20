<p align="center">
  <img src="https://raw.githubusercontent.com/Stanislas-Poisson/dotfiles/main/assets/banner.png" width="720" alt="DotFiles: the shell setup of Stanislas Poisson" />
</p>

# DotFiles

**A thin Bash setup for Debian on WSL2: one file per topic, and secrets that never reach the shell.**

[![CI][ci-badge]][ci]
[![License][license-badge]][license]

The shell setup of Stanislas Poisson (Debian on WSL2): a thin `~/.bashrc` that loads one file per topic from `~/.bashrc.d/`, a prompt that shows the state of the repository at a glance, and the small tooling that keeps secrets out of the shell and out of Git.

Nothing secret is stored here. The tokens live outside the repository, one file each, and a token reaches only the process that needs it: `claude` and the `gh` functions (`ghp`, `ghz`, `gha`, `ghr`) get theirs for one command, the terminal itself never holds them.

## Install

```bash
git clone git@github.com:Stanislas-Poisson/dotfiles.git ~/code/Stanislas-Poisson/dotfiles
~/code/Stanislas-Poisson/dotfiles/install.sh
exec bash
```

Requires bash 5 and git. What the installer links, the prompt, the commands, the secrets and how to uninstall: see the [HOWTO](HOWTO.md).

## Develop

Plain Bash, one file per topic. ShellCheck and the secret scan run in the CI and must stay clean; the workflow and the commands are in [CONTRIBUTING.md](CONTRIBUTING.md), and security reports go through [SECURITY.md](SECURITY.md).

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

## Statistics

<details>
<summary>Show the statistics</summary>

<p>
  <img src="https://raw.githubusercontent.com/Stanislas-Poisson/Stanislas-Poisson/main/assets/projects/dotfiles.svg" width="416" alt="Statistics of DotFiles" />
  <img src="https://raw.githubusercontent.com/Stanislas-Poisson/Stanislas-Poisson/main/assets/charts/projects/dotfiles/activity.svg" width="416" alt="Activity of DotFiles" />
  <img src="https://raw.githubusercontent.com/Stanislas-Poisson/Stanislas-Poisson/main/assets/charts/projects/dotfiles/punch-card.svg" width="416" alt="Punch card of DotFiles" />
</p>

</details>

## License

MIT - see [LICENSE](LICENSE).

<img src="https://avatars.githubusercontent.com/u/3681410" width="80" height="80" alt="Stanislas Poisson" />

### Stanislas Poisson - Zairakai

*Software developer who streams on Twitch as **Zairakai**, mixing code and
games with the chat.*

[![GitHub](https://img.shields.io/badge/GitHub-Stanislas--Poisson-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Stanislas-Poisson)
[![GitLab](https://img.shields.io/badge/GitLab-Stanislas--Poisson-FC6D26?style=flat-square&logo=gitlab&logoColor=white)](https://gitlab.com/Stanislas-Poisson)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-stanislasp-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/stanislasp/)
[![Twitch](https://img.shields.io/badge/Twitch-zairakai-9146FF?style=flat-square&logo=twitch&logoColor=white)](https://twitch.tv/zairakai)
[![Linktree](https://img.shields.io/badge/Linktree-Zairakai-43E55E?style=flat-square&logo=linktree&logoColor=white)](https://linktr.ee/Zairakai)
[![Support the stream](https://img.shields.io/badge/Support-the_stream-FF5A5F?style=flat-square)](https://pots.lydia.me/collect/pots?id=18363-dons-stream)

<!-- Badges -->

[ci]: https://github.com/Stanislas-Poisson/dotfiles/actions/workflows/ci.yml
[ci-badge]: https://github.com/Stanislas-Poisson/dotfiles/actions/workflows/ci.yml/badge.svg
[license]: LICENSE
[license-badge]: https://img.shields.io/github/license/Stanislas-Poisson/dotfiles
