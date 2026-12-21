dotfiles
========

My system configuration.

---

## Usage

The vim plugins are git submodules. Clone with `--recurse-submodules`, or
fetch them once in a clone made without it:
```bash
git submodule update --init
```

Install UNIX and OSX binaries with [brew](https://brew.sh/):
```bash
brew bundle
```

Configure individual packages with [stow](https://www.gnu.org/software/stow/).
Stow `claude`, `ghostty` and `macos` with `--no-folding`, so that `~/.claude`,
`~/.config` and `~/Library/LaunchAgents` stay real folders:
```bash
stow -t $HOME zsh git tmux vim
stow --no-folding -t $HOME claude ghostty macos
```

`.zshrc` loads `~/.zshrc.local` when it exists. Keep settings for one machine
there, such as work tools, so that they stay out of this repo.

Install `tmux` plugins with [tpack](https://github.com/tmuxpack/tpack). After
stowing `tmux`, install them once:
```bash
tpack install
```

## macOS

`macos` holds a launchd job, `com.local.KeyRemapping`, that maps Caps Lock to
Left Control with `hidutil` at each login. It takes effect at the next login
after you stow `macos`. To check it:
```bash
hidutil property --get UserKeyMapping
```

It also holds `disk-guard`, which removes old build caches once a week: unused
pre-commit repos, the uv and npm caches when they are over 10 GB, Cargo output
folders (`target*`) with no change in 14 days, unused Docker images more than 14
days old and all Docker build cache. Docker containers and volumes stay. The
comment at the top of the script has the details. After you stow `macos`,
install its launchd job:
```bash
disk-guard install
```

The install also runs it once, right away. Run the install again after you move
the repo. The log is `~/Library/Logs/disk-guard.log`.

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
