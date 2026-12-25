# rime pixel skins

Pixel look for Rime on Windows, macOS and Linux — and a port for **Metasequoia IME (水杉输入法)**. Three colour schemes, one layout.

- **Tokyo Night Pixel** — the dark one (neon blue frame + block)
- **Tokyo Night Pixel Day** — same layout, light palette
- **Game Boy DMG** — 4-shade green LCD

![three skins](screenshots/showcase-all.png)

## Files

| file | copy to |
| --- | --- |
| `weasel/weasel.custom.yaml` | `%APPDATA%\Rime\` |
| `squirrel/squirrel.custom.yaml` | `~/Library/Rime/` |
| `fcitx5/themes/pixel-tokyo-night/` | `~/.local/share/fcitx5/themes/` |
| `fcitx5/themes/pixel-tokyo-night-day/` | same |
| `fcitx5/themes/pixel-gameboy/` | same |
| `msime/pixel-tokyo-night/` | `%LOCALAPPDATA%\metasequoiaime\skins\` |
| `msime/pixel-gameboy/` | same |
| `fonts/FusionPixel-12px-Proportional-zh_hans.ttf` | install as a system font |

## Font first

Install Fusion Pixel (SIL OFL 1.1, by TakWolf, https://github.com/TakWolf/fusion-pixel-font).
The 12px proportional zh_hans build is in `fonts/`; double click it to install, or:

- Windows: right click → 为所有用户安装
- macOS: Font Book → Add Font
- Linux: `cp fonts/*.ttf ~/.local/share/fonts/ && fc-cache -f`

On Weasel the font name has to be the DirectWrite family name,
`Fusion Pixel Proportional Zh-hans`. Plain `Fusion Pixel` doesn't resolve and
Weasel quietly falls back to Microsoft YaHei (the window then looks thin and
boring). Squirrel splits a font name on the last `-`, so its config lists the
full name and the family name as fallbacks.

## Weasel (Windows)

1. Copy `weasel/weasel.custom.yaml` into `%APPDATA%\Rime\`
2. Right click the tray icon → 重新部署
3. 输入法设定 → pick Tokyo Night Pixel, Tokyo Night Pixel Day or Game Boy DMG

It ships with Tokyo Night Pixel active. For automatic light/dark switching set
`color_scheme: tokyo_night_pixel_day` and `color_scheme_dark: tokyo_night_pixel`.

## Squirrel (macOS)

1. Copy `squirrel/squirrel.custom.yaml` into `~/Library/Rime/`
2. Squirrel menu → 重新部署 (deploy)
3. In the same menu → 输入法设定, pick a scheme

Same color_scheme / color_scheme_dark switch works here too.

## fcitx5 (Linux)

1. Copy the three theme folders into `~/.local/share/fcitx5/themes/`
2. Pick one in fcitx5-configtool → 附加组件 → 经典用户界面 → 设置,
   or put this in `~/.config/fcitx5/conf/classicui.conf`:

```ini
Theme=pixel-tokyo-night
DarkTheme=pixel-tokyo-night
UseDarkTheme=False
Font="Fusion Pixel 12"
MenuFont="Fusion Pixel 12"
Vertical Candidate List=False
```

3. `fcitx5 -r` to restart. Works with fcitx5-rime (any fcitx5 input method, really).

fcitx5 takes its font from classicui.conf, not from the theme, hence the `Font=`
line above. Swap the Theme value for `pixel-tokyo-night-day` or `pixel-gameboy`
to change the look.

## Metasequoia IME (水杉输入法)

A port of the same look to the skin format of [水杉输入法](https://msime.app/):
`skin.toml` files with flat colours, a 2 DIP frame, a solid block highlight
and the pixel font. Both skins support horizontal and vertical layouts and
carry a dark and a light theme:

| skin | dark | light |
| --- | --- | --- |
| `pixel-tokyo-night` | Tokyo Night Pixel | Tokyo Night Pixel Day |
| `pixel-gameboy` | the four DMG greens inverted | classic Game Boy DMG |

1. Install Fusion Pixel first (see above).
2. Copy `msime/pixel-tokyo-night/` and/or `msime/pixel-gameboy/` into
   `%LOCALAPPDATA%\metasequoiaime\skins\` (each folder name is the skin id).
3. 设置 → 皮肤 → 刷新皮肤, then pick **Tokyo Night Pixel** or **Game Boy DMG**.

The skin sets `font_family = "Fusion Pixel Proportional Zh-hans"` and
`page_arrows = true` for the Direct2D candidate window on Windows. The other
platforms load the same pack with the same colours; geometry keys such as
`font_family`, `border_width_dip` and `shadow` are read and validated but only
drawn on Windows.

## Notes

- Weasel/Squirrel colour values are `0xAARRGGBB` (Weasel, `color_format: argb`)
  and `0xAABBGG RR` (Squirrel, abgr). The same colours in the same order.
- Everything is a flat fill: no images, no gradients. The pixel feel comes from
  0 corner radius, a 2 px border, a solid highlight block, zero padded labels
  (`01`–`05`) and aliased rendering.
- Screenshots are real Weasel 0.18.0 captures at 125% scaling, typed `xiangsu`.
- fcitx5 has no text smoothing switch, so the pixel font there is a bit softer
  than on the other two.
- The 水杉 port keeps the same palette values as the Rime schemes. 水杉 numbers
  candidates itself, so the `01`–`05` style from Weasel does not carry over.

## Credits

- Tokyo Night palette — enkia, https://github.com/enkia/tokyo-night-vscode-theme
- Fusion Pixel font — TakWolf, SIL OFL 1.1 (license text in `fonts/LICENSE-OFL.txt`)
- Game Boy DMG palette — the four classic LCD greens

MIT, see LICENSE.