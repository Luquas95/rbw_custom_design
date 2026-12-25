# rbw_custom_design

[![Release](https://img.shields.io/github/v/release/Luquas95/rbw_custom_design)](https://github.com/Luquas95/rbw_custom_design/releases)
[![Platform](https://img.shields.io/badge/platform-Sway%20%2F%20wlroots-blue?logo=linux&logoColor=white)](https://swaywm.org/)
[![Shell](https://img.shields.io/badge/language-bash%20%2B%20python-green)](https://www.gnu.org/software/bash/)
[![License](https://img.shields.io/badge/license-MIT-yellow)](https://opensource.org/license/MIT)
[![Stars](https://img.shields.io/github/stars/Luquas95/rbw_custom_design?style=social)](https://github.com/Luquas95/rbw_custom_design)

A custom Bitwarden menu built on top of [`rbw`](https://github.com/doy/rbw) (the
unofficial Bitwarden CLI) for Sway/wlroots, using
[`wofi`](https://hg.sr.ht/~scoopta/wofi) as the frontend, with a
black-and-green "retro" look for the password prompt.

A keybinding opens a floating menu listing folders, with fuzzy search across
the whole vault; from an entry you can copy the password/username/TOTP, edit
it, or delete it. `rbw` stays the single source of truth (vault, sync,
locking) — this repo is just a UI layer on top of it.

![Screenshot of the menu (fake demo data)](docs/screenshot.png)

> Earlier versions (up to `1.0.0`) used `walker` + `elephant`
> (`elephant-bitwarden` provider). That frontend was dropped: it needed a
> persistent daemon that had to be restarted after every vault change and
> caused most of the bugs described under "Known issues". The old scripts are
> still in the git history.

## Architecture

```
$mod+b (Sway)
  -> bin/bitwarden-launcher
       -> bin/bitwarden-wofi
            rbw unlock                      (pinentry, see below)
            rbw list --raw                  (read fresh on every open,
                                             nothing is written to disk)
            wofi, root level:
              Synchronizovat / Generovat heslo / Přidat novou položku
              folders (A-Z), "Bez složky"
              every entry as "Folder / Name — user"  -> typing searches
                                                        the whole vault
            -> folder: its entries -> action menu
            -> entry:  action menu (copy username/password/TOTP, edit, delete)
            Esc = one level back
```

### Optional wofi extensions

`bitwarden-wofi` works with stock wofi. Two things improve if your `wofi`
supports them; without them the menu behaves as described above.

- **Entries only while searching.** The root level passes
  `-D search_only_from=N` (N = number of commands and folders). A wofi build
  that understands this option hides the entries until you start typing, so
  the root shows just the commands and folders. Stock wofi ignores the option
  and lists every entry below the folders.
- **Clicking outside closes the menu.** If `wofi` on your `PATH` is a wrapper
  that closes the menu on a click outside of it, let it exit with status `3`.
  `bitwarden-wofi` then quits completely instead of treating the click like
  Esc (one level back).

Actions on an entry call `bin/bitwarden-menu-copy <id> <action>`, which does a
direct `rbw get`/`rbw code`/`rbw edit`/`rbw remove` call and sends the value to
the clipboard via `wl-copy --sensitive` (auto-clearing the clipboard after 45s
for passwords).

`bin/bitwarden-generate` (`$mod+Shift+g`) and `bin/bitwarden-add`
(`$mod+Shift+a`) ask for their inputs through small wofi prompts
(`bin/.bitwarden-lib.sh`).

Icons: if `~/.config/sway/scripts/menustyle.py` exists (a shared icon-style
helper from the author's Sway setup), `bitwarden-wofi` uses it to prefix
entries with icons. Without it, the menu shows plain text — nothing else
changes. The menu look itself comes from your normal wofi
`~/.config/wofi/style.css`.

`bin/rbw-rofi-menu` is an older alternative frontend (rofi script-mode) —
functional, but not wired to any keybinding. Kept for reference.

## Dependencies

- `rbw` (Bitwarden CLI) + `pinentry-gtk`
- `wofi`, `python3`
- `jq`, `wl-clipboard`, `libnotify` (`notify-send`), `foot` (for `rbw edit`)
- Sway/wlroots (the floating rule and the fullscreen handling in
  `pinentry-rbw` use `swaymsg`)

## Installation

1. Copy `bin/bitwarden-*`, `bin/.bitwarden-*` and `bin/rbw-rofi-menu` to
   `~/.local/bin/` (keep them executable; `.bitwarden-lib.sh` and
   `.bitwarden-editor-fill` must keep their leading dot — they're used by
   exact name).
2. Install the pinentry wrappers **as root** (the master password goes
   through them, so they should not be writable by your user):

   ```
   sudo install -m755 -o root -g root bin/pinentry-rbw bin/pinentry-rbw-orig /usr/local/bin/
   ```
3. Copy `themes/pinentry-green/gtk-3.0/gtk.css` to
   `~/.themes/pinentry-green/gtk-3.0/gtk.css`.
4. Add `sway/rbw-bitwarden.conf` to `~/.config/sway/config` (include it or
   copy its contents in manually).
5. Use `rbw/config.example.json` as a template for `~/.config/rbw/config.json`
   (fill in your own email; `"pinentry": "/usr/local/bin/pinentry-rbw"` is the
   important part).
6. Copy `systemd/rbw-agent.service` (and `systemd/rbw-agent.service.d/`) to
   `~/.config/systemd/user/`, then:

   ```
   systemctl --user daemon-reload
   systemctl --user enable --now rbw-agent.service
   ```
7. `rbw config set email <your-email>`, `rbw login`.

### Upgrading from the walker/elephant version

Remove the files this version no longer uses:

```
rm ~/.local/bin/bitwarden-generate-menus ~/.local/bin/wait-for-elephant
rm -r ~/.config/systemd/user/elephant.service.d ~/.config/systemd/user/walker.service.d
systemctl --user daemon-reload
```

and drop the `[providers.sets.bitwarden]` section from
`~/.config/walker/config.toml` (or walker/elephant altogether if nothing else
uses them).

## Known issues, and why the scripts look the way they do

### 1. `rbw-agent` should have its own systemd unit

`rbw-agent` is auto-started on the first `rbw` call and inherits the **cgroup
of whoever started it**. If that is a service with the default
`KillMode=control-group`, every restart of that service kills the agent and
locks the vault — the master password prompt then keeps coming back. This was
the main bug of the walker/elephant version (the elephant `bitwarden` provider
made the first `rbw` call, and elephant had to be restarted after every vault
change).

**Fix:** `systemd/rbw-agent.service` gives the agent its own cgroup
(`Type=forking`, since `rbw-agent` ignores arguments and always daemonizes
itself). Check with:

```
cat /proc/$(pgrep -x rbw-agent)/cgroup     # must say rbw-agent.service
```

### 2. `pinentry-gtk` can't unlock the vault on Sway/wlroots

Two independent causes, both fixed by `bin/pinentry-rbw-orig`:

- **Global X11 grab.** `pinentry-gtk` grabs the keyboard/pointer globally by
  default (via XWayland), which conflicts on wlroots compositors ("could not
  grab keyboard: already grabbed", "it took 4097 tries to grab the pointer")
  and the unlock ends up as "pinentry cancelled". Fixed with
  `--no-global-grab` (grabs only while the window is focused).

- **`rbw-agent` always passes `--display :1`.** That forces GTK onto the
  X11/XWayland backend and the window never maps at all. The wrapper filters
  this flag out and sets `GDK_BACKEND=wayland` explicitly.

### 3. The password prompt hides behind fullscreen windows

Sway keeps floating windows (including pinentry) behind a fullscreen window on
the same workspace, so the prompt was invisible while e.g. a fullscreen
browser was focused. `bin/pinentry-rbw` (the entry point `rbw` calls)
temporarily turns fullscreen off for the focused window, runs
`pinentry-rbw-orig`, and turns fullscreen back on when the prompt closes.

### 4. The green look (`themes/pinentry-green`)

Adwaita-dark draws the entry focus ring (`entry:focus`) with a hardcoded blue
(`box-shadow: ... #15539e`), not through a theme variable
(`@theme_selected_bg_color`) — so a generic black-and-green override doesn't
catch it. A separate GTK theme (`GTK_THEME=pinentry-green`, set in
`pinentry-rbw-orig`) imports Adwaita-dark and overrides only
`entry:focus`/`selection`/`.suggested-action`, without touching the selection
color anywhere else on the system.

### 5. wofi prompts without a list

wofi doesn't show the prompt text (`-p`) when the list is empty, so the
free-text prompts in `.bitwarden-lib.sh` show one hint line
(`⏎ potvrdit · Esc zrušit`) and use `-e` so Enter returns the typed text.
Pressing Enter on an empty field returns the hint itself, which the scripts
turn back into an empty string.

## What's deliberately NOT in this repo

`~/.config/rbw/config.json` with a real email, and anything from the vault.
The menu reads `rbw list` fresh on every open and keeps nothing on disk. The
screenshot above was captured with a fake `rbw` returning demo data.
