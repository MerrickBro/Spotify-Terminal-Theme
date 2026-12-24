# Spotify Terminal Theme

A retro CRT terminal theme for Spotify, built with [Spicetify](https://spicetify.app). It's the Spotify version of my [Discord Terminal Theme](https://github.com/MerrickBro/Discord-Terminal-Theme) and is styled after [merrickbro.org](https://merrickbro.org).

![Preview](previews/playlist.png)

## Features

- 3270 terminal font, square corners, framed panels and dashed dividers
- `> ` header prompts, `[ ]` timestamps, outlined filter chips, and a blinking `_` cursor on hover
- Colors that follow the album cover of the song that's playing
- A blurred copy of the album cover as the background
- Boot screen, CRT flicker on menus and an occasional scanline sweep
- Two static color schemes: `Terminal` (blue) and `Terminal-Mint`

## Install

### Spicetify Marketplace

Search for **MerrickBro Terminal** in the Marketplace's Themes tab and install it.

### Manual

1. Install [Spicetify](https://spicetify.app/docs/getting-started).
2. Copy `user.css`, `color.ini` and `theme.js` into a new folder named `MerrickBroTerminal` in your Spicetify Themes folder:
   - Windows: `%LOCALAPPDATA%\spicetify\Themes\MerrickBroTerminal`
   - Linux / macOS: `~/.config/spicetify/Themes/MerrickBroTerminal`
3. Run:

```
spicetify config current_theme MerrickBroTerminal color_scheme Terminal
spicetify config inject_theme_js 1
spicetify apply
```

## Settings

- `theme.js`: set `DYNAMIC_COLORS` or `COVER_BACKGROUND` to `false` to turn off the album colors or the cover background.
- `user.css` (top of the file):
  - `--mb-boot-screen: none` turns off the boot screen.
  - `--mb-cover-opacity` changes how see-through the panels are. With `COVER_BACKGROUND` off, use `--mb-panel-opacity` instead.
  - `--mb-cover-blur` and `--mb-cover-brightness` change how blurred and how bright the cover background is.
  - `--mb-scanline-display: block` turns on scanlines.
