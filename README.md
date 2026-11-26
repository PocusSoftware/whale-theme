# Whale

The Pocus Software color theme for [Zed](https://zed.dev). It uses the same
colors as [pocus.software](https://pocus.software) and our apps.

It comes in four variants:

- **Whale Dark**: solid background.
- **Whale Dark (Blur)**: translucent window with the desktop blurred behind it.
- **Whale Light**: light background with darker syntax colors that keep
  readable contrast.
- **Whale Light (Blur)**: translucent white window with the desktop blurred
  behind it.

## Install

Copy `themes/whale.json` into `~/.config/zed/themes`, then pick a Whale theme
with `theme selector: toggle`.

To install it as an extension instead, clone this repo and run
`zed: install dev extension` on the folder.

## Syntax colors

| Token | Dark | Light |
| --- | --- | --- |
| Keywords, operators, tags | `#749afa` | `#2f55d4` |
| Types, properties, attributes | `#a4bcfd` | `#4f6182` |
| Strings | `#7fd1c8` | `#0d7a70` |
| Numbers, booleans, constants | `#b6a6f0` | `#7150cc` |
| Functions | `#f6f7f8` | `#0e1013` |
| Text, variables | `#dcdedf` | `#2b2f33` |
| Comments | `#6f757c` | `#656b71` |
| Punctuation | `#7a7d80` | `#696d72` |
| Escapes, warnings | `#e8a33d` | `#9a5b00` |
| Added | `#7ccf8f` | `#1f7a3a` |
| Removed | `#f37370` | `#c42f2c` |
| Code background | `#0f1011` | `#f1f3f5` |

The full palette is on [pocus.software/branding](https://pocus.software/branding).

## Credits

Based on the structure of [Hearth](https://github.com/ryanfurrer/hearth-theme)
by Ryan Furrer (MIT), recolored to the Pocus palette. The blurred variant
follows the approach of [Catppuccin Blur](https://github.com/jenslys/zed-catppuccin-blur).
