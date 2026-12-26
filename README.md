# Teal 95

[![Listed on Omarchy Theme Marketplace](https://themes.omarchy.org/badge-logo.svg)](https://themes.omarchy.org/themes/teal-95)

A dark [Omarchy](https://omarchy.org) theme that remembers the mid-nineties desktop: charcoal grays, silver text, raised edges, navy menu highlights and plenty of teal.

![Teal 95](preview.png)

## Startup intro

![An old PC starts up, then colored pixels fly in and build the flag](screenshots/intro.webp)

Six seconds of nostalgia: a memory test, a loading bar, and a flag that builds itself pixel by pixel, ending exactly on the wallpaper. It plays at login and when you pick the theme or its first wallpaper. [Watch it in 4K](backgrounds/intros/1-teal-desktop.mp4).

To turn off intros, run `omarchy theme bg intro disable`.

## Install

```bash
omarchy theme install https://github.com/JoonasM/omarchy-teal-95-theme
```

Made on Omarchy 4.6.

## Wallpapers

Five wallpapers in 4K. Switch with `omarchy theme bg next`.

| Teal desktop | Startup clouds | Charcoal |
| --- | --- | --- |
| [![Teal desktop](screenshots/teal-desktop.webp)](backgrounds/1-teal-desktop.jpg) | [![Startup clouds](screenshots/startup-clouds.webp)](backgrounds/2-startup-clouds.jpg) | [![Charcoal](screenshots/charcoal.webp)](backgrounds/3-charcoal.jpg) |
| **Flying flags** | **Maze** | |
| [![Flying flags](screenshots/flying-flags.webp)](backgrounds/4-flying-flags.jpg) | [![Maze](screenshots/maze.webp)](backgrounds/5-maze.jpg) | |

Look closely at the flag. It isn't what you think it is.

## Colors

![The Teal 95 palette](screenshots/palette.png)

Everything comes from [`colors.toml`](colors.toml). The navy highlights and raised edges in menus and popups are in [`shell.toml`](shell.toml).

## Update and remove

```bash
omarchy theme update
omarchy theme remove teal-95
```

Switch to another theme before removing this one.

## Optional: raised window edges

Omarchy doesn't install Lua files from shared themes, so windows get a plain teal border. For raised edges, add this to `~/.config/hypr/looknfeel.lua`. It applies to every theme, not only this one.

```lua
hl.config({
  general = {
    border_size = 3,
    col = {
      active_border = { colors = { "rgba(d6fbf9ff)", "rgba(d6fbf9ff)", "rgba(6fe0dcff)", "rgba(1b4f4eff)", "rgba(1b4f4eff)" }, angle = 45 },
      inactive_border = { colors = { "rgba(9a9a9aff)", "rgba(9a9a9aff)", "rgba(1c1c1cff)", "rgba(1c1c1cff)" }, angle = 45 },
    },
  },
})
```

## Credits

- Clouds: [Cloudscape, 2022-06-22, 01 bw](https://commons.wikimedia.org/wiki/File:Cloudscape,_2022-06-22,_01_bw.jpg) by Cbaile19, CC0, tinted and darkened.
- Lettering is set in [Archivo](https://github.com/google/fonts/tree/main/ofl/archivo), [Arimo](https://github.com/google/fonts) and, in the intro, [VT323](https://github.com/google/fonts/tree/main/ofl/vt323).
- The other wallpapers and the intro were made for this theme. The flag is original artwork built around the Omarchy logo. Omarchy and its logo belong to their owners and are not covered by this repository's license.

This is a fan-made theme. It is not affiliated with or endorsed by Omarchy or Microsoft.

## License

[MIT](LICENSE) for the theme files.
