# Flairium-KDE

FlairiumOS's KDE Plasma desktop, KDE apps and configuration as AirCake/AirP
packages. The files were moved out of the FlairiumOS image (`rootfs-kde/`) so
that repository and its build workspace stay small.

Each package is a normal AirP folder package: `packages/<name>/package.json`
plus `packages/<name>/files/` (mirrors `/usr/local`). `index.json` is generated
by `AIRCAKE_INDEX=github:OpenFiddles/Flairium-KDE@main python3 aircake.py index --root .`
from the FlairiumOS repo.

## Packages

| Package | What it carries |
|---|---|
| `flarium-kde-desktop` | Full desktop layer: setup window + QML, desktop launchers. Requires theme, motion and about. |
| `flarium-kde-theme` | Flarium colour scheme, wallpaper, Plasma theme, ember look-and-feel and panel layout, icons, skel config, `flarium-desktop`. Requires motion. |
| `flarium-kde-motion` | `flarium-motion` KWin effect + QML spring presets. |
| `flarium-kde-about` | `flarium-about` window + QML + menu entry. |
| `flarium-kde-mobile` | Plasma Mobile shell overrides, mobiletaskswitcher effect, `flarium-mobile` launcher. Requires theme. |
| `flarium-kde-apps` | Meta package: requires the converted Plasma/KDE app packages (`plasma-desktop`, `dolphin`, `konsole`, `firefox`, ...). |

## Install

AirCake reads this repository through its index. On FlairiumOS the image ships
`/etc/aircake/sources.json` with:

```json
{"sources":[{"name":"flairium-kde","spec":"github:OpenFiddles/Flairium-KDE@main","enabled":true}]}
```

Then:

```sh
aircake update --refresh
aircake -y install flarium-kde-desktop
```

Files install under `/usr/local` (AirCake's current install root). The skel
defaults in `flarium-kde-theme` live at
`/usr/local/share/flarium/skel/config/`; the FlairiumOS image copies them to
`/etc/skel/.config/`.

## Notes

- The KDE application binaries are Alpine `apk` packages on FlairiumOS today.
  `flarium-kde-apps` names them for AirCake/AirP installs once system-scope
  installs exist; the current AirCake installs only under `/usr/local`.
- The FlairiumOS boot/system scripts stay in the FlairiumOS repository.
