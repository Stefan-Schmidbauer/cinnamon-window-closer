# Window Closer - Cinnamon Applet

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Cinnamon 5.4+](https://img.shields.io/badge/Cinnamon-5.4%2B-brightgreen.svg)](https://github.com/linuxmint/cinnamon)

A Cinnamon desktop applet that lets you quickly close multiple windows from a visual overview.

![Window Closer](assets/screenshots/screenshot.png)

## Features

- Click the panel icon to open a fullscreen overlay with all open windows
- Each window is shown as a card with a **live thumbnail** preview, app icon, and title
- Click any card to **close that window** instantly
- The overlay stays open so you can close multiple windows in a row
- Cards turn red on hover to indicate which window will be closed
- Card size **adapts to resolution and pixel density**, staying readable on HiDPI and 4K screens
- With many windows open the grid **scrolls** instead of shrinking the cards — mouse wheel,
  arrow keys, **Page Up/Down**, **Home/End** or **Space**
- On **multi-monitor** setups the overlay opens on the monitor holding the panel, and the
  backdrop dims every screen
- Press **Esc** or click the dark background to dismiss the overlay

## Installation

### From Cinnamon Applet Manager (recommended)

1. Right-click the Cinnamon panel
2. Select **Applets**
3. Switch to the **Download** tab
4. Search for **Window Closer** and install it

### From the Cinnamon Spices website

Download directly from the [Cinnamon Spices website](https://cinnamon-spices.linuxmint.com/applets/view/444).

### From source

```bash
git clone https://github.com/Stefan-Schmidbauer/cinnamon-window-closer.git
cd cinnamon-window-closer
cp -r window-closer@stefan-schmidbauer/files/window-closer@stefan-schmidbauer ~/.local/share/cinnamon/applets/
```

Then reload Cinnamon (**Alt+F2** > type `r` > Enter) and activate the applet:
1. Right-click the Cinnamon panel
2. Select **Applets**
3. Find **Window Closer** and enable it

## Requirements

- Linux Mint / Ubuntu with **Cinnamon 5.4+** desktop environment
- No external dependencies

## License

MIT License © 2026 Stefan Schmidbauer — see [LICENSE](LICENSE) for details. Built with assistance from [Claude Code](https://claude.ai/claude-code).

Private project, not part of any commercial offering; provided free of charge and as is, without warranty or support commitment.
