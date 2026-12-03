# caelestia-hexwall

An animated hexagonal-grid wallpaper for the [Caelestia](https://github.com/caelestia-dots/shell) shell. Caelestia
only supports still images as wallpapers; hexwall draws an abstract hex grid in code, with no video.

```
brew install manefunction/tap/caelestia-hexwall && hexwall activate
```

hexwall patches a tiny shader right into your shell.

![](https://raw.githubusercontent.com/wiki/ManeFunction/caelestia-hexwall/dark.png)
[> watch animated video (~4.5 Mb)](https://raw.githubusercontent.com/wiki/ManeFunction/caelestia-hexwall/dark.mp4)
 
![](https://raw.githubusercontent.com/wiki/ManeFunction/caelestia-hexwall/light.png)
[> watch animated video (~4.5 Mb)](https://raw.githubusercontent.com/wiki/ManeFunction/caelestia-hexwall/light.mp4)

You can change hexes `--size`, vertical `--shift` or pin your favourite random pattern with `--seed`:
![](https://raw.githubusercontent.com/wiki/ManeFunction/caelestia-hexwall/big-hex.png)

## Features

- **Hexagonal grid** with light running along the hex edges, in greys with black accents. The pattern is new at
  every launch, or the one you keep with `--seed`.
- **Power aware:** by default it animates (about 30 fps) only on AC power and freezes the picture as it is on
  battery, while Caelestia's game mode is on, or while a window is fullscreen on that monitor. `--animate on|off` overrides that.
- **Follows the theme:** by default it switches between light and dark palettes when Caelestia is in light or dark mode accordingly.
  `--theme light|dark` forces one.
- **Light on the system:** one shader pass, no video, no extra daemon. It is drawn by the shell itself, replacing
  your normal wallpaper.
- **Easy to remove:** `hexwall deactivate` puts the shell back exactly as it was.

## Installation

Install **caelestia-hexwall** with `brew` if you can: it also keeps it up to date.

1) **brew (Recommended for Linux users with Homebrew)**
    - Run `brew tap manefunction/tap && brew trust manefunction/tap` in your terminal to add my tap (app source), if you haven't already.
    - Run `brew install caelestia-hexwall` to install the app. The package is called `caelestia-hexwall`; the command is `hexwall`.
    - Verify the installation with `hexwall --version`.
    - Run `hexwall activate` to add the wallpaper to your Caelestia shell.
    - That's it: run `hexwall` from any folder to change the wallpaper settings.
2) **Install script (for users without Homebrew)**
    - Clone the repository or download the source code from GitHub.
    - Go to the folder with the code in your terminal and run `./install.sh`. The script installs the command into
      `~/.local/bin` and activates the wallpaper in your Caelestia shell.
    - Verify the installation with `hexwall --version`.

## Usage

```bash
hexwall activate                  # add the wallpaper
hexwall activate --theme dark     # force the dark palette
hexwall activate --animate on     # animate on battery too
hexwall activate --size 2         # hexes twice as big
hexwall activate --shift 0.5      # the whole pattern half a hex lower
hexwall activate --seed 41234     # keep one pattern instead of a new one at every launch
hexwall activate --config path    # take the options from a file
hexwall status                    # is it active, with which options and which seed
hexwall deactivate                # disable hexwall
```

- `--theme`: `light`, `dark`, or `auto` (follow the Caelestia light/dark mode). Default: `auto`.
- `--animate`: `on` (always), `off` (still picture), or `auto` (only on AC power, frozen on battery, in game
  mode and behind fullscreen windows). Default: `auto`.
- `--size`: hex size, from `0.25` to `8` (`1.5` works too). `2` makes the hexes twice as big; the lines and the
  light keep their width. Default: `1`.
- `--shift`: moves the whole pattern down by a part of a hex height, from `0` to `1` (one whole hex), e.g. `0.5`.
  Default: `0`.
- `--seed`: the hex pattern. `random` picks a new one at every launch, a different one on each monitor. A number
  from `0` to `65535` keeps that pattern on every monitor, through restarts and reboots. Default: `random`.
  `hexwall status` shows the seed each monitor uses, so you can keep a pattern you like:
  ```
  seed: random
  Monitor eDP-1:
    seed: random, now 41234
  ```

Every `activate` sets all the options; the ones you leave out go back to their defaults.

**Config file**

`--config FILE` reads the options from a text file instead of the command line, one `key = value` per line.
The keys are the option names without the dashes: `theme`, `animate`, `size`, `shift`, `seed`, `shell-dir` and
`no-restart` (`yes` or `no`). With several monitors, a `[monitor NAME]` section sets `size`, `shift` and `seed` for
that monitor alone; the rest of the monitors use the values above the sections.

```ini
# ~/.config/hexwall.conf
theme = auto
animate = auto
size = 1
seed = random

[monitor eDP-1]
size = 1.5
seed = 41234

[monitor HDMI-A-1]
size = 2
shift = 0.5
```

- [`hexwall.conf.example`](hexwall.conf.example) has every option with its explanation; copy it and edit the copy.
- Lines starting with `#` or `;` are comments; values may be in quotes.
- Monitor names are the ones `hyprctl monitors` shows (and `hexwall status` lists as `Monitor NAME:`).
- Options also given on the command line win over the file: `hexwall activate --config FILE --theme dark`.
- A relative `shell-dir` starts at the config file's folder; `~` is your home folder.
- `hexwall status` lists under `Monitor NAME:` only the settings that differ from the main ones on that monitor.
- The file is read only by `activate`; after editing it, run `hexwall activate --config FILE` again.

`activate` and `deactivate` restart the shell (`caelestia shell -r -d`) so the change shows at once. Open panels
and notifications disappear when it restarts. With `--no-restart` the tool leaves it to you and prints the command.

**Removing it**

- Installed with brew: run `hexwall deactivate` first, then `brew uninstall caelestia-hexwall`
  (brew does not know about the changes inside your Caelestia folder).
- Installed with the script: `./install.sh --uninstall` deactivates the wallpaper in Caelestia and
  removes the command itself.

**Things to know**

- The shell folder is `~/.config/quickshell/caelestia`, or `$CAELESTIA_SHELL_DIR`, or `--shell-dir DIR`.
- If you use the packaged Caelestia (for example the Fedora COPR build in `/etc/xdg/quickshell/caelestia`), there is
  no personal copy yet: `activate` makes one and puts the wallpaper into it. A personal copy takes precedence over
  the system one, so after upgrading Caelestia re-create it (delete `~/.config/quickshell/caelestia`, then run
  `activate` again). If you already keep your own copy there, only the wallpaper is added to it.
- Needs a Caelestia version whose `modules/background/Background.qml` has the `Visualiser` block. If the file
  looks different, `activate` stops and changes nothing.

## How it works

`activate` copies `HexWallpaper.qml` and the compiled shaders `hexgrid.vert.qsb` and `hexgrid.frag.qsb` into
`modules/background/` of the shell and inserts one `Loader` (marked with `caelestia-hexwall:begin/end` comments)
into `Background.qml`. `deactivate` removes exactly that block and those files. The wallpaper writes the seed it
uses to `$XDG_RUNTIME_DIR/caelestia-hexwall/<monitor>.seed` (emptied at logout), where `status` finds it. The
animation clock stops while UPower reports that the machine runs on battery or Caelestia's game mode is on, and the
colours follow Caelestia's `Colours.light`.

## Development

```bash
bash tests/test.sh      # runs against a fake Caelestia folder
shellcheck bin/hexwall install.sh tests/test.sh shader/build.sh
shader/build.sh         # after editing the shaders: recompiles share/caelestia-hexwall/*.qsb (needs Qt's qsb)
```

## Notes

hexwall is built on [Quickshell](https://quickshell.org/) and the Caelestia shell. It is an unofficial add-on and is
not affiliated with the Caelestia project. I tested it on Hyprland with the Fedora build of Caelestia 2.5.0 on Intel
graphics; other setups are untested.

## Author

caelestia-hexwall is made by Ilia Petrov-Komotskii ([Mane Function](https://github.com/ManeFunction)). If you like it, you can [support me on GitHub Sponsors](https://github.com/sponsors/ManeFunction).

## Repository info

This repo follows the [Conventional Commits](https://www.conventionalcommits.org/) specification.

[![GitHub release (latest by date)](https://img.shields.io/github/v/release/ManeFunction/caelestia-hexwall)](https://github.com/ManeFunction/caelestia-hexwall/releases/latest)
[![GitHub All Releases](https://img.shields.io/github/downloads/ManeFunction/caelestia-hexwall/total)](https://github.com/ManeFunction/caelestia-hexwall/releases)
[![GitHub Sponsors](https://img.shields.io/github/sponsors/ManeFunction?label=Sponsor&logo=GitHubSponsors&style=flat)](https://github.com/sponsors/ManeFunction)
