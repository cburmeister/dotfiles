dotfiles
========

My system configuration.

---

## Usage

Install UNIX and OSX binaries with [brew](https://brew.sh/):
```bash
brew bundle
```

Configure individual packages with [stow](https://www.gnu.org/software/stow/):
```bash
stow -t $HOME zsh
```

Install `tmux` plugins with [tpack](https://github.com/tmuxpack/tpack). After stowing `tmux`, install them once:
```bash
tpack install
```

## Claude Code

Stow `claude` with `--no-folding` to avoid linking the rest of `~/.claude`:
```bash
stow --no-folding -t $HOME claude
```

Add this to `~/.claude/settings.json`:
```json
{
  "statusLine": {
    "type": "command",
    "command": "bash ~/.claude/statusline-command.sh",
    "hideVimModeIndicator": true
  },
  "theme": "custom:catppuccin-mocha"
}
```

## Disk space

`disk-guard` removes old build caches once a week: unused pre-commit repos, the
uv and npm caches when they are over 10 GB, Cargo output folders (`target*`)
with no change in 14 days, unused Docker images more than 14 days old and all
Docker build cache. Docker containers and volumes stay. The comment at the top
of the script has the details. Put it on your `PATH` and install its launchd
job:
```bash
stow --no-folding -t $HOME macos && disk-guard install
```

The install also runs it once, right away. Run the install again after you move
the repo. The log is `~/Library/Logs/disk-guard.log`.
