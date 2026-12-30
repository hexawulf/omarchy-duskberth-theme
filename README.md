<div align="center">

# Duskberth — 暮汐舷光

A dark [Omarchy](https://omarchy.org/) 4.6 theme built from a dusk coastal landing scene. It ships native `colors.toml` support, a walk-in intro and animated coastal loop, a standalone [Ghostty](https://ghostty.org/) theme, and a custom [Fastfetch](https://github.com/fastfetch-cli/fastfetch) pixel-art sprite.

[![Listed on Omarchy Theme Marketplace](https://themes.omarchy.org/badge-logo.svg)](https://themes.omarchy.org/themes/duskberth)

[![Omarchy 4.6](https://img.shields.io/badge/Omarchy-4.6-E59557?style=flat-square&labelColor=10161F)](https://omarchy.org/)
[![Dark Mode](https://img.shields.io/badge/Mode-Dark-7EB9CA?style=flat-square&labelColor=10161F)](#color-palette)
[![WCAG 2.1 AAA](https://img.shields.io/badge/WCAG%202.1-AAA%20text-A6B186?style=flat-square&labelColor=10161F)](#color-palette)
[![Ghostty Extra](https://img.shields.io/badge/Ghostty-Extra-6E95D1?style=flat-square&labelColor=10161F)](#ghostty-theme)
[![Fastfetch Extra](https://img.shields.io/badge/Fastfetch-Extra-E3B664?style=flat-square&labelColor=10161F)](#fastfetch-layout)
[![Walk-In Intro & Loop](https://img.shields.io/badge/Wallpaper-Walk--In%20%26%20Loop-E06658?style=flat-square&labelColor=10161F)](#animated-intro-and-loop)
[![MIT License](https://img.shields.io/badge/License-MIT-8694A8?style=flat-square&labelColor=10161F)](LICENSE)

</div>

![Duskberth live desktop with Fastfetch, Neovim, and btop](screenshots/desktop-hero.png)

## Sector Seven

At last light, the coastal shuttle INOS rests on the damp beach past Sector Seven. Salt spray streaks its cream hull, and rust climbs the twin orange tail fins above the clouds. Red wingtip lights blink against the slate sky as the ocean tide draws thin white lines across the shoal.

A second ship waits on the far beach with warm landing lamps lit below its belly. Inside the main hull, yellow service bulbs warm the lowered ramp and spill across the sand. No harbor crane waits on this shore. Ground crews turn the craft around with hand tools before the tide rises.

The pilot walks up from the dunes with a scarred field case in one hand. Her white suit catches the glow from the open ramp. In ten minutes, the turbines will wake, and the sand will clear before night closes in.

## Gallery

| Ghostty, Neovim, ANSI swatches, and btop | Tiled workflow with Omarchy menu and notification |
|---|---|
| ![Ghostty coding workspace](screenshots/ghostty-coding.png) | ![Tiled workflow with Omarchy menu](screenshots/workflow-tiled.png) |

### Animated intro and loop

This theme pairs `backgrounds/01-duskberth.jpeg` (2688x1512) with two matching motion clips:

- `backgrounds/intros/01-duskberth.mp4` (2560x1440, `24 fps`, `8.2 seconds`, no audio): the dusk beach starts empty, then the pilot walks in from the lower-right foreground and stops by the warm ramp glow.
- `backgrounds/loops/01-duskberth.mp4` (2560x1440, `24 fps`, `8.0 seconds`, no audio): coastal surf rolls across the right shore and fades into the sand, and dune grass sways on the left. Red beacons pulse softly while the INOS hull and pilot stay still.

You can [toggle the animated wallpaper off or on](#toggle-the-animated-wallpaper-on-or-off) with one command.

| Walk-in intro preview | Animated coastal loop preview |
|---|---|
| ![Duskberth walk-in intro preview](screenshots/intro-preview.webp) | ![Duskberth animated coastal loop preview](screenshots/loop-preview.webp) |

### Palette card

![Duskberth palette card](screenshots/palette.png)

## Toggle the animated wallpaper on or off

Copy one of these commands into a terminal. You do not need to download anything first.

**Off** (show the still wallpaper):

```bash
curl -fsSL https://raw.githubusercontent.com/hexawulf/omarchy-theme-extras/main/loop.sh | bash -s off
```

**On** (play the animated wallpaper again):

```bash
curl -fsSL https://raw.githubusercontent.com/hexawulf/omarchy-theme-extras/main/loop.sh | bash -s on
```

The switch works for every Omarchy theme with an animated wallpaper. It stays set after a restart, a theme change, or a theme update. The intro still plays once.

## Color palette

The surfaces, ink, and accents come from sampled regions in `backgrounds/01-duskberth.jpeg`. The canvas (`#10161F`, `OKLCH L=0.199`) anchors in the upper dusk sky so dark windows sit naturally against the slate clouds.

Body text reaches 13.38:1 on the canvas, which passes WCAG 2.1 AAA without harsh glare. Selected text reaches 9.54:1 on its slate-navy selection wash (1.64:1 against the canvas). All six normal ANSI colors pass AA at 5.37:1 or higher, with a 35.6 degree minimum OKLCH hue separation. Every pair among the six ANSI colors stays at least 7.8 apart (OKLab distance x 100) in simulated deuteranopia, and 6.4 in protanopia. Top-bar accent (7.91:1) and muted icons (6.15:1) pass AA on `dark_background`.

### Surfaces, ink, and borders

| Token | Use | Hex | OKLCH | On canvas | On bar | Artwork source |
|---|---|---|---|---|---|---|
| `background` | Main canvas | `#10161F` | `oklch(0.199 0.0204 258.3)` | 1.00:1 | 1.04:1 | Deep dusk zenith sky |
| `lighter_background` | Cards and tooltips | `#18212E` | `oklch(0.245 0.0282 257.5)` | 1.12:1 | 1.17:1 | Shaded hull steel and cloud dark |
| `dark_background` | Top bar and Chromium frame | `#0C1118` | `oklch(0.176 0.0166 256.8)` | 1.04:1 | 1.00:1 | Night sky above the tail fins |
| `darker_background` | Tracks and recessed wells | `#080C12` | `oklch(0.153 0.0146 257.6)` | 1.08:1 | 1.03:1 | Deep nacelle intake shadow |
| `selection` | Selected text and menu rows | `#2B3D54` | `oklch(0.355 0.0466 254.9)` | 1.64:1 | 1.71:1 | Mid dusk slate cloud body |
| `selection_foreground` | Text on a selection | `#F1EEE6` | `oklch(0.949 0.0111 89.7)` | 15.66:1 | 16.33:1 | Sunlit cream hull highlight |
| `foreground` | Body text | `#E0DDD5` | `oklch(0.898 0.0113 89.7)` | 13.38:1 | 13.95:1 | Weathered cream shuttle plating |
| `bright_foreground` | Strong text | `#F1EEE6` | `oklch(0.949 0.0111 89.7)` | 15.66:1 | 16.33:1 | White suit and surf foam |
| `light_foreground` | Secondary text | `#C2C7CE` | `oklch(0.828 0.0112 256.7)` | 10.68:1 | 11.14:1 | Weathered aluminum hull trim |
| `muted` | Comments and dim labels | `#8694A8` | `oklch(0.662 0.0339 257.3)` | 5.89:1 | 6.15:1 | Distant shuttle and cloud midtone |
| `accent` | Focus, cursor, and icons | `#E59557` | `oklch(0.739 0.1242 57.0)` | 7.58:1 | 7.91:1 | Warm tungsten ramp spill |
| active border, start | Focused window | `#E59557` | `oklch(0.739 0.1242 57.0)` | 7.58:1 | 7.91:1 | Tungsten ramp glow |
| active border, end | Focused window | `#7EB9CA` | `oklch(0.751 0.0655 217.8)` | 8.37:1 | 8.73:1 | Coastal surf blue |
| inactive border | Other windows | `#344459` | `oklch(0.382 0.0416 255.4)` | 1.83:1 | 1.91:1 | Shadowed slate cloud edge |

### Semantic and ANSI 16 colors

| Slot | Name | Hex | OKLCH | On canvas | On bar | Artwork source |
|---|---|---|---|---|---|---|
| `0` | Black | `#18212E` | `oklch(0.245 0.0282 257.5)` | 1.12:1 | 1.17:1 | Shaded hull steel |
| `1` | Red | `#E06658` | `oklch(0.656 0.1553 28.6)` | 5.37:1 | 5.60:1 | Terracotta tail fin and beacon light |
| `2` | Green | `#A6B186` | `oklch(0.740 0.0606 119.6)` | 8.00:1 | 8.34:1 | Dune grass olive, lifted for contrast |
| `3` | Yellow | `#E3B664` | `oklch(0.800 0.1131 81.0)` | 9.63:1 | 10.05:1 | Tail fin ochre warning stripe |
| `4` | Blue | `#6E95D1` | `oklch(0.666 0.0998 258.8)` | 5.95:1 | 6.21:1 | Dusk sky blue, lifted for contrast |
| `5` | Magenta | `#CC799D` | `oklch(0.676 0.1119 353.0)` | 5.87:1 | 6.12:1 | Sunset cloud rose, lifted for contrast |
| `6` | Cyan | `#7EB9CA` | `oklch(0.751 0.0655 217.8)` | 8.37:1 | 8.73:1 | Coastal surf blue, lifted for contrast |
| `7` | White | `#C2C7CE` | `oklch(0.828 0.0112 256.7)` | 10.68:1 | 11.14:1 | Weathered aluminum trim |
| `8` | Bright black | `#8694A8` | `oklch(0.662 0.0339 257.3)` | 5.89:1 | 6.15:1 | Cloud midtone slate |
| `9` | Bright red | `#F08678` | `oklch(0.732 0.1322 28.6)` | 7.25:1 | 7.56:1 | Glowing wingtip beacon halo |
| `10` | Bright green | `#B9CAA6` | `oklch(0.816 0.0525 128.1)` | 10.43:1 | 10.88:1 | Pale dune grass tip |
| `11` | Bright yellow | `#F0CD84` | `oklch(0.862 0.0997 84.8)` | 11.91:1 | 12.42:1 | Service bulb reflection on cockpit |
| `12` | Bright blue | `#8EB2E8` | `oklch(0.757 0.0876 258.3)` | 8.37:1 | 8.73:1 | High twilight sky break |
| `13` | Bright magenta | `#D3A6BD` | `oklch(0.773 0.0608 346.5)` | 8.61:1 | 8.98:1 | Pale rose cloud edge |
| `14` | Bright cyan | `#98D2E4` | `oklch(0.830 0.0644 219.1)` | 10.96:1 | 11.43:1 | Pale surf highlight |
| `15` | Bright white | `#F1EEE6` | `oklch(0.949 0.0111 89.7)` | 15.66:1 | 16.33:1 | Pilot flight suit white |
| `orange` | Orange | `#E59557` | `oklch(0.739 0.1242 57.0)` | 7.58:1 | 7.91:1 | Tungsten ramp glow and sunset strip |
| `brown` | Brown | `#B88664` | `oklch(0.661 0.0778 55.1)` | 5.73:1 | 5.98:1 | Damp dusk beach sand and rust |

## What this theme includes

A Marketplace install copies only the core theme files: `colors.toml`, `backgrounds/`, `backgrounds/intros/`, `backgrounds/loops/`, `preview.png`, `README.md`, and `LICENSE`. Duskberth is complete from those core files because Omarchy generates every app config from `colors.toml` and ships zero executable root configs.

A direct Git install or clone also includes the color-only configs (`shell.toml`, `btop.theme`, `chromium.theme`) and the data-only `extras/` folder. All helper scripts and theme-set hooks live in [omarchy-theme-extras](https://github.com/hexawulf/omarchy-theme-extras). Those scripts download any extra files missing after a Marketplace install.

| Path | Content |
|---|---|
| `colors.toml` | Core dark palette for Omarchy 4.6 (self-sufficient, zero denied root configs) |
| `shell.toml` | Omarchy Shell bar, launcher, menu, notification, tooltip, polkit, and lock colors |
| `btop.theme` | Matching dusk slate, surf blue, and tungsten amber gradients for btop |
| `chromium.theme` | Browser frame color (`12,17,24`) matching `dark_background` |
| `backgrounds/01-duskberth.jpeg` | Dusk coastal landing wallpaper, 2688x1512 |
| `backgrounds/intros/01-duskberth.mp4` | Animated pilot walk-in intro, 2560x1440, 24 fps, 8.2 seconds, no audio |
| `backgrounds/loops/01-duskberth.mp4` | Animated coastal surf and dune-grass loop, 2560x1440, 24 fps, 8.0 seconds, no audio |
| `preview.png` | Desktop hero preview for Omarchy Marketplace |
| `extras/ghostty/duskberth` | Standalone Ghostty 16-color theme with 1:1 parity to `colors.toml` |
| `extras/fastfetch/` | Full and compact 36x32 pixel-art Fastfetch layouts (data files only) |
| `screenshots/` | Desktop hero, coding, tiled workflow, intro and loop WebP previews, and palette card |

## Install

### Omarchy Linux 4.6

Install with the full Git URL from either the [Omarchy Theme Marketplace](https://themes.omarchy.org/) or a terminal:

```bash
omarchy theme install https://github.com/hexawulf/omarchy-duskberth-theme
```

You can also open **Install > Style > Theme** in the Omarchy menu and paste the same URL. Omarchy applies the theme right away. To activate it later, run `omarchy theme set duskberth`.

### Extras

Clone the helper scripts repository first:

```bash
git clone https://github.com/hexawulf/omarchy-theme-extras.git
cd omarchy-theme-extras
```

Each install script supports `--dry-run` to preview actions before it edits any file.

#### Ghostty theme

Install the standalone Ghostty theme and theme-set hook:

```bash
./ghostty-theme.sh install duskberth --dry-run
./ghostty-theme.sh install duskberth
```

To use the Ghostty theme without Omarchy, clone this repository and copy `extras/ghostty/duskberth` to `~/.config/ghostty/themes/duskberth`:

```bash
git clone https://github.com/hexawulf/omarchy-duskberth-theme
mkdir -p ~/.config/ghostty/themes
cp omarchy-duskberth-theme/extras/ghostty/duskberth ~/.config/ghostty/themes/duskberth
```

Then add `theme = duskberth` to `~/.config/ghostty/config`.

#### Fastfetch layout

The custom Fastfetch layout draws the INOS shuttle, twin orange tail fins, white roundels, tungsten ramp glow, and pilot in 36x32 pixel art. It needs a Nerd Font and a true-color terminal.

```bash
./fastfetch-theme.sh install duskberth --dry-run
./fastfetch-theme.sh install duskberth
```

For smaller terminals (61 columns by 18 rows), add `--compact`:

```bash
./fastfetch-theme.sh install duskberth --compact
```

The script saves your existing layout as `default.jsonc` and restores it when you switch to another theme.

#### Animated intro and loop

Omarchy plays `backgrounds/intros/01-duskberth.mp4` on login and theme switches, then hands off to `backgrounds/loops/01-duskberth.mp4`. You do not need an install step. To render a 60 fps camera zoom intro instead, run:

```bash
./render-intro.sh duskberth --res 3840x2160
```

To disable all Omarchy intros, run `omarchy theme bg intro disable`.

#### Remove the extras

```bash
./ghostty-theme.sh uninstall duskberth
./fastfetch-theme.sh uninstall duskberth
```

## Credits and license

Artwork: `Duskberth / 暮汐舷光` (`backgrounds/01-duskberth.jpeg`).

Google Veo 3.1 generated the 1080p walk-in and coastal surf clips from the artwork, composited onto native 2560x1440 Lanczos plates with local navigation beacon pulses.

Created by **Erling Wulf Weinreich (0xWulf)** (`dev@0xwulf.dev`) for [Omarchy Linux](https://omarchy.org), [Ghostty](https://ghostty.org), and [Fastfetch](https://github.com/fastfetch-cli/fastfetch). Licensed under the [MIT License](LICENSE).
