# Light OS — Environment Variables and Shell Configuration

## Reading variables

```bash
echo "$HOME"
printenv PATH
env | sort            # everything
```

## Setting variables

```bash
MYVAR=hello           # only in this shell
export MYVAR=hello    # also inherited by programs you start
unset MYVAR

# Just for one command
LANG=C ls --help
```

## Making them permanent

| File | When it is read |
|------|-----------------|
| `~/.bashrc` | Every interactive bash shell |
| `~/.bash_profile` / `~/.profile` | Login shells (console login, `su -`) |
| `~/.xprofile` | Start of the graphical session |
| `/etc/profile.d/*.sh` | Login shells, all users (root only) |

Light OS already uses `/home/guest/.xprofile` for display tweaks such as the
DVI-to-VGA adapter fix, so append to it rather than replacing it.

```bash
echo 'export EDITOR=nano' >> ~/.bashrc
source ~/.bashrc      # apply now
```

## Extending PATH

```bash
mkdir -p ~/bin
echo 'export PATH="$HOME/bin:$PATH"' >> ~/.bashrc
```

Put your own scripts in `~/bin` and they can be run by name.

## Useful variables

| Variable | Purpose |
|----------|---------|
| `PATH` | Where commands are looked up |
| `HOME` | Your home directory |
| `EDITOR` / `VISUAL` | Editor used by `crontab -e`, `git`, etc. |
| `LANG`, `LC_*` | Language and formats, see [Keyboard and locale](keyboard-locale.md) |
| `TZ` | Time zone override, see [Date and time](date-time.md) |
| `DISPLAY` | X display, e.g. `:0` |
| `http_proxy`, `https_proxy` | Proxy for command-line tools |

## Aliases

```bash
# In ~/.bashrc
alias ll='ls -lh --color=auto'
alias ..='cd ..'
alias df='df -h'
```

## Persistence

In a LIVE session edits to dot-files are lost at reboot. Use
[persistence](persistence.md), or keep your dot-files in a module or a git
repository and copy them in at login.
