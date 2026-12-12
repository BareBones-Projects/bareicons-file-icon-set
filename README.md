# BareIcon³ - File Icon Set | v0.4.1

Description: Release overview and installation guide for the folded-paper Linux MIME icon theme.

![BareIcon release title](docs/title.png)

**BAREBONES PROJECTS®** · `CULTURE BY CONCEPT`

41 SVG masters and 41 transparent 512px PNGs; 59 MIME names/fallbacks exported from those masters. Phase 01 establishes the repository contract. Phase 02 implements a local palette-aware MIME theme exporter. 40 original icons remain unchanged; the BareBones file now uses the supplied geometric skull.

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

The exporter changes only glyph/label color and opacity. This is a CLI bridge, not an installed native editor plugin. Omarchy 4.6 launcher icon sets are separate from file-manager MIME icons; Folio adoption is not verified. Unknown MIME icons inherit Adwaita/hicolor. Figma and BareBones masters remain standalone artwork where no verified MIME exists. The BareBones file uses the supplied geometric skull path, with theme-controlled gray and opacity.

## v0.4.1 branding

The skull master is stored in `assets/brand/`; its path geometry and even-odd fill are preserved. `assets/svg/icon-file-barebones.svg` applies a uniform scale and translation only. The other 40 icons and 59 MIME mappings remain unchanged. Display name updated; stable `BareIcon` directory and repository slug retained.

Regenerate previews with `python3 tools/render_previews.py` (development dependencies: Pillow and CairoSVG).

## Development

```sh
python3 -B -m unittest discover -s tests -v
python3 tools/inventory.py
python3 tools/inventory.py --check
```

See [roadmap](docs/roadmap.md), [security](docs/security.md), [skills registry](docs/skills.md), [developer rules](AGENTS.md), [integration](docs/integration.md), and [folder structure](folder-structure.txt). GitHub target: BareBones-Projects/BareIcon (not verified/created). Native Folio, dark paper, live animation and extended types are later phases.

© 2026 BareBones Projects®. All rights reserved. Client logos, brand marks, and featured project deliverables remain the property of their respective owners.
