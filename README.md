# Teal 95

A dark [Omarchy](https://omarchy.org) theme that remembers the mid-nineties desktop: charcoal grays, silver text, raised edges, navy menu highlights and plenty of teal.

![Teal 95](preview.png)

## Install

```bash
omarchy theme install https://github.com/JoonasM/omarchy-teal-95-theme
```

## Wallpapers

1. **Teal desktop**: look closely at the flag.
2. **Startup clouds**
3. **Charcoal**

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
- Lettering is set in [Archivo](https://github.com/google/fonts/tree/main/ofl/archivo) and [Arimo](https://github.com/google/fonts).
- The flag is original artwork built around the Omarchy logo. Omarchy and its logo belong to their owners and are not covered by this repository's license.

This is a fan-made theme. It is not affiliated with or endorsed by Omarchy or Microsoft.

## License

[MIT](LICENSE) for the theme files.
