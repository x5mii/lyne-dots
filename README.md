# x5mii’s Hyprland desktop

A personal Arch Linux desktop built on [caioax’s Lyne](https://github.com/caioax/lyne-dots). I use it for a keyboard-first workflow with a minimal desktop, flexible numbered workspaces, and dedicated spaces for Spotify and WhatsApp. I keep the choices I want on future machines in the `codex/personal-defaults` branch so friends can read, try, and adapt them.

## What this branch adds

- **Copland** is the starting theme, with the included Lain Entangled wallpaper.
- **Inter Light** is the interface font. Kitty, the terminal, uses CaskaydiaCove Nerd Font at 11 pt.
- **Alt+Tab** raises the next window. **Alt+Shift+Tab** goes back. **Super+1** through **Super+9** switch workspaces. Super is usually the Windows-logo key.

The reference machine is an Arch desktop with an NVIDIA RTX 3060 and two monitors. A Lenovo laptop is a future test target. Running Linux and Hyprland directly on an M4 Pro MacBook Pro is a longer-term goal. These installation instructions cover an existing Arch Linux PC. A fresh install of this personal branch still needs testing.

## Install on a fresh Arch PC

Start from a regular user account with internet access, Git, and permission to use `sudo` for administrator tasks. If Git is missing, install it with `sudo pacman -S --needed git`. Use a fresh account or machine where `~/.lyne-dots` is available. If Lyne already occupies that folder, keep that installation in place and review this branch in a separate development folder.

**1. Download the personal branch.** The command below creates a hidden folder called `.lyne-dots` in your home directory. Specifying the branch selects this fork’s defaults.

```bash
git clone --branch codex/personal-defaults https://github.com/x5mii/lyne-dots.git "$HOME/.lyne-dots"
```

**2. Check the copy you downloaded.** Continue once the clone succeeds. These commands should show `codex/personal-defaults` and the URL for `x5mii/lyne-dots`.

```bash
cd "$HOME/.lyne-dots"
git branch --show-current
git remote get-url origin
```

**3. Start the installer when ready.** You can read the [installer](install.sh) and its [package lists](.install/packages) first.

```bash
./install.sh
```

Select **Fonts** for Inter Light and the terminal font, and **Terminal** for the Kitty configuration. Review the graphics, login screen, reboot, and file replacement choices before confirming. The installer can install system packages and drivers, change your login shell, and link settings into your home folder. It saves displaced configuration files under `~/.lyne-dots-backup/` and its log under `~/.cache/lyne/`. Those file backups cover configuration files only.

After logging into Hyprland, check that Settings shows Copland and Inter Light. Open two windows on the same workspace and try Alt+Tab in both directions. Set monitor positions and scaling for that machine in Settings.

## Find your way around in VS Code

Open the repository folder with **File → Open Folder**. For development, use a separate checkout so you can review edits before they reach your running desktop.

| To review or change | Open in VS Code |
| --- | --- |
| Starting theme, wallpaper and interface font | [Desktop defaults](.data/quickshell/defaults.json) |
| Copland colors and background image | [Theme](.data/themes/copland.json) · [Wallpaper](.data/wallpapers/themes/copland/lain-entangled.png) |
| Terminal font | [Kitty settings](kitty/.config/kitty/kitty.conf) |
| Window shortcuts | [Hyprland keybindings](hyprland/.config/hypr/conf/keybinds.lua) |

Keep reusable defaults in the files above. Keep display layouts and graphics choices local to each device. Review individual files before committing so account credentials, private keys, and personal app sessions stay private.

## Publish and update

In VS Code’s **Source Control** view, inspect each change, stage the files you want, and commit on `codex/personal-defaults`. **Push** sends that commit to your fork. On a machine installed from this branch, `lyne update status --fetch` checks for published changes. When ready, `lyne update` applies them and runs any pending setup changes.

The original Lyne project is the **upstream**. Review its changes separately before bringing them into your personal branch. Once you publish the combined changes to your fork, your other installations can pick them up. [Compare upstream and the personal branch](https://github.com/caioax/lyne-dots/compare/main...x5mii:lyne-dots:codex/personal-defaults)

## Reference

<details>
<summary><b>lyne CLI</b></summary>

`lyne` is installed to `~/.local/bin`. Run `lyne <command> --help` for subcommands.

| Command | Description |
| --- | --- |
| `lyne theme` | Show the theme; `list`, `set <name>`, `auto` (Material You), `scheme dark\|light` |
| `lyne update` | Update to the channel's version, sync `state.json`, run migrations, reload Quickshell; `status`, `channel stable\|latest` |
| `lyne reload` | Restart Quickshell |
| `lyne cursor` | Cursor theme and size; `list`, `set <theme> [size]`, `install <archive>` |
| `lyne icons` | Icon theme (dark and light variants follow the theme); `list`, `set <theme>` |
| `lyne sddm` | The lyne-sddm login screen; `install`, `apply`, `status` |
| `lyne nvim` | `open <file> [line]` in the project's Neovim, inside tmux |
| `lyne state` | Edit `state.json`; `sync`, `rebuild` |
| `lyne migrate` | `list`, `run`, `done` for migrations |
| `lyne link` | Each dotfiles package, linked or not; `lyne link <package>` links one the install left out |
| `lyne unlink` | Removes a package's links and brings back your files from the backup |
| `lyne monitors` | Monitor rules from Settings; revert a trial or reset them |
| `lyne workspaces` | Each monitor's workspace blocks |
| `lyne keyboard` | Layouts, options and per-keyboard layouts |
| `lyne autostart` | What starts at login |
| `lyne gpu` | GPUs found; `order`, `links` |
| `lyne nvidia` | NVIDIA driver status; `install` installs or fixes it |
| `lyne zen` | Zen Browser profiles that follow the theme |
| `lyne whatsapp` | Open WhatsApp Web (the app of the WhatsApp special) |
| `lyne welcome` | Open the welcome screen again |
| `lyne git` | Run git in the dotfiles repository |

</details>

<details>
<summary><b>Keybindings</b></summary>

Every bind below can be changed or turned off in Settings › Hyprland › Keybinds, where you can also add your own. Prefer the arrow keys over H / J / K / L? Pick Arrows (or Both) under Navigation keys there. <kbd>Super</kbd> + left / right drag moves / resizes windows.

<!-- keybinds:start -->

**Apps**

| Keys | Action |
| --- | --- |
| <kbd>Super</kbd> + <kbd>Enter</kbd> | Terminal |
| <kbd>Super</kbd> + <kbd>D</kbd> | File manager |
| <kbd>Super</kbd> + <kbd>Z</kbd> | Browser |

**Windows**

| Keys | Action |
| --- | --- |
| <kbd>Super</kbd> + <kbd>Q</kbd> | Close window |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>Space</kbd> | Toggle floating |
| <kbd>Super</kbd> + <kbd>F</kbd> | Fullscreen |
| <kbd>Alt</kbd> + <kbd>Tab</kbd> | Next window |
| <kbd>Alt</kbd> + <kbd>Shift</kbd> + <kbd>Tab</kbd> | Previous window |
| <kbd>Super</kbd> + <kbd>Tab</kbd> | Split / swap with main / column width |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>Tab</kbd> | Previous column width (scrolling) |
| <kbd>Super</kbd> + <kbd>Ctrl</kbd> + <kbd>Tab</kbd> | Next window layout |
| <kbd>Super</kbd> + <kbd>,</kbd> | Swap column left (scrolling) |
| <kbd>Super</kbd> + <kbd>.</kbd> | Swap column right (scrolling) |
| <kbd>Super</kbd> + <kbd>[</kbd> | Join / leave previous column (scrolling) |
| <kbd>Super</kbd> + <kbd>]</kbd> | Join / leave next column (scrolling) |
| <kbd>Super</kbd> + <kbd>C</kbd> | Center column (scrolling) |
| <kbd>Super</kbd> + <kbd>R</kbd> | Fit visible columns (scrolling) |
| <kbd>Super</kbd> + <kbd>H / L / K / J</kbd> | Focus left / right / up / down |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>H / L / K / J</kbd> | Move window left / right / up / down |
| <kbd>Super</kbd> + <kbd>Alt</kbd> + <kbd>H</kbd> | Shrink width |
| <kbd>Super</kbd> + <kbd>Alt</kbd> + <kbd>L</kbd> | Grow width |
| <kbd>Super</kbd> + <kbd>Alt</kbd> + <kbd>K</kbd> | Shrink height |
| <kbd>Super</kbd> + <kbd>Alt</kbd> + <kbd>J</kbd> | Grow height |

**Workspaces**

| Keys | Action |
| --- | --- |
| <kbd>Super</kbd> + <kbd>1–0</kbd> | Go to workspace 1–10 |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>1–0</kbd> | Move window to workspace 1–10 |
| <kbd>Super</kbd> + <kbd>Ctrl</kbd> + <kbd>L</kbd> | Next workspace |
| <kbd>Super</kbd> + <kbd>Ctrl</kbd> + <kbd>H</kbd> | Previous workspace |
| <kbd>Super</kbd> + <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>L</kbd> | Move window to next workspace |
| <kbd>Super</kbd> + <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>H</kbd> | Move window to previous workspace |

**Media**

| Keys | Action |
| --- | --- |
| <kbd>Volume Up</kbd> | Volume up |
| <kbd>Volume Down</kbd> | Volume down |
| <kbd>Mute</kbd> | Mute |
| <kbd>Mic Mute</kbd> | Mute microphone |
| <kbd>Brightness Up</kbd> | Brightness up |
| <kbd>Brightness Down</kbd> | Brightness down |
| <kbd>Next</kbd> | Next track |
| <kbd>Pause</kbd> or <kbd>Play</kbd> | Play / pause |
| <kbd>Previous</kbd> | Previous track |

**Shell**

| Keys | Action |
| --- | --- |
| <kbd>Super</kbd> + <kbd>=</kbd> | Zoom in |
| <kbd>Super</kbd> + <kbd>-</kbd> | Zoom out |
| <kbd>Super (tap)</kbd> | App launcher |
| <kbd>Super</kbd> + <kbd>V</kbd> | Clipboard history |
| <kbd>Print</kbd> | Screenshot |
| <kbd>Super</kbd> + <kbd>End</kbd> | Power menu |
| <kbd>Super</kbd> + <kbd>Esc</kbd> | Lock screen |
| <kbd>Super</kbd> + <kbd>B</kbd> | Wallpaper picker |
| <kbd>Super</kbd> + <kbd>I</kbd> | Settings |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>R</kbd> | Reload Quickshell |

**Keyboard**

| Keys | Action |
| --- | --- |
| <kbd>Super</kbd> + <kbd>Space</kbd> | Next keyboard layout |

**Special workspaces**

| Keys | Action |
| --- | --- |
| <kbd>Super</kbd> + <kbd>W</kbd> | Toggle WhatsApp |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>W</kbd> | Move window to WhatsApp |
| <kbd>Super</kbd> + <kbd>M</kbd> | Toggle Music |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>M</kbd> | Move window to Music |

<!-- keybinds:end -->

</details>

<details>
<summary><b>Repository layout</b></summary>

Each top-level folder is a [GNU Stow](https://www.gnu.org/software/stow/) package linked into `$HOME`: `quickshell/`, `hyprland/` and `local/` always, the others with their installer category (`lyne link` shows which are linked). The repo doesn't have to stay at `~/.lyne-dots`: the `lyne` command, the session and the shell follow where it really is.

| Folder | Contents |
| --- | --- |
| `quickshell/` | The shell: bar, launcher, dashboard, notifications, OSD, lock, power, screenshots, Settings |
| `hyprland/` | Hyprland config in Lua (`conf/`), plus `local/` for per-machine files |
| `kitty/`, `zsh/`, `tmux/`, `nvim/` | Terminal, shell (Oh My Zsh + Powerlevel10k), multiplexer, editor |
| `theming/`, `kde/` | GTK 3/4, Qt 5/6 and KDE color settings |
| `fastfetch/` | System info |
| `local/` | Scripts, the `lyne` command, themes and wallpapers (`~/.local/`) |
| `.install/` | Installer libraries, package lists and setup |
| `.data/` | Default themes, wallpapers and their generator, state defaults, CLI commands and migrations |

</details>

<details>
<summary><b>Customization</b></summary>

- **Settings first.** Almost everything is in Settings (<kbd>Super</kbd> + <kbd>I</kbd>). Its values live in `~/.config/quickshell/state.json`; `lyne state` opens it.
- **Language**: English or Português (Brasil), in Settings › Profile & Region (Automatic follows your system). Dates and numbers follow it.
- **Machine-specific Hyprland files** live in `~/.config/hypr/local/` (not tracked). Settings writes `settings.lua`, `monitors.lua` and `gpus.lua` there; any other `.lua` file you add is loaded too.
- **Themes** are JSON files in `~/.local/themes/`. Create one in Settings › Theme › New theme, or copy a file from `.data/themes/`.
- **Wallpapers** live in `~/.local/wallpapers/`, with each theme's in `themes/<theme>/`. `.data/wallpapers/generator/generate.py --theme-file <json>` renders the contour wallpaper for any palette.

</details>

<details>
<summary><b>Languages and translations</b></summary>

The shell speaks English and Português (Brasil). Every string goes through an `I18n` singleton with one JSON file per language in `quickshell/.config/quickshell/i18n/`, so a new language needs no code:

```sh
node tools/i18n.js add de "Deutsch"   # creates i18n/de.json, every value empty
node tools/i18n.js extract            # after translating: refresh the language list
node tools/i18n.js check              # placeholders, plural forms, files up to date
```

Partial translations work (untranslated strings show in English). [i18n/README.md](quickshell/.config/quickshell/i18n/README.md) has the rules (placeholders, plurals, contexts, date formats), how to try a language live and the pseudo-language for finding untranslated or cut text.

</details>

## Credits

- [Caelestia shell](https://github.com/caelestia-dots/shell): inspiration for many of the shell's panels and its Settings
- [HyprQuickFrame](https://github.com/Ronin-CK/HyprQuickFrame): the screenshot tool's starting point
- [DankMaterialShell](https://github.com/AvengeMedia/DankMaterialShell): inspiration for the installer's TUI layout and its questions before installing
- [Quickshell](https://quickshell.org), [Hyprland](https://hypr.land), [matugen](https://github.com/InioX/matugen), [awww](https://codeberg.org/LGFae/awww), [cliphist](https://github.com/sentriz/cliphist), [cava](https://github.com/karlstav/cava), [tesseract](https://github.com/tesseract-ocr/tesseract)
- Weather from [Open-Meteo](https://open-meteo.com); lyrics from [LRCLIB](https://lrclib.net) and NetEase
- Wallpapers in the screenshots: [rose-pine/wallpapers](https://github.com/rose-pine/wallpapers), [dracula/wallpaper](https://github.com/dracula/wallpaper), [orangci/walls-catppuccin-mocha](https://github.com/orangci/walls-catppuccin-mocha), [linuxdotexe/nordic-wallpapers](https://github.com/linuxdotexe/nordic-wallpapers), [AngelJumbo/gruvbox-wallpapers](https://github.com/AngelJumbo/gruvbox-wallpapers), [D3Ext/aesthetic-wallpapers](https://github.com/D3Ext/aesthetic-wallpapers), [FrenzyExists/wallpapers](https://github.com/FrenzyExists/wallpapers), [dharmx/walls](https://github.com/dharmx/walls); all credit to their artists

## License

[GPL-3.0](LICENSE)
