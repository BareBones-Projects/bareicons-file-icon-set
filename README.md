![BareIcon release title](docs/title.png)
# BareIcon³ - File Icon Set | v0.4.1

Description: Release overview and installation guide for the folded-paper BareBones icons.

**BAREBONES PROJECTS®** · `CULTURE BY CONCEPT`

41 SVG masters and 41 transparent 512px PNGs.  

![image](assets/preview-all.png)

## Install (Arch Linux / Linux)

Python 3.11+ required; no third-party runtime dependencies or sudo. Extract the ZIP, open its root directory and run:

```sh
python3 tools/bareicon.py --color '#929292' --alpha 0.86
```

This writes `BareIcon` under `$XDG_DATA_HOME/icons` (default `~/.local/share/icons`). Select BareIcon³ - File Icon Set in a desktop that supports freedesktop icon themes (e.g. XFCE Appearance); GTK applications may use `gsettings set org.gnome.desktop.interface icon-theme BareIcon` when that schema exists. Record the previous value first. This is not an automatic global switch. To revert, select the previous theme. To regenerate, rename your existing BareIcon directory or export to a different `--output` directory. No files are overwritten. Optional: `gtk-update-icon-cache -f ~/.local/share/icons/BareIcon` if supported.

To import the accent from an Omarchy theme, point to the real theme file:

```sh
python3 tools/bareicon.py --omarchy-colors /path/to/colors.toml --alpha 0.65
```

© 2026 BareBones Projects®. All rights reserved. Client logos, brand marks, and featured project deliverables remain the property of their respective owners.
