# rime pixel skins

Pixel look for Rime on Windows, macOS and Linux — and a port for **Metasequoia IME (水杉输入法)**. Three colour schemes; each platform keeps the same palettes, but geometry differs between renderers (see Notes).

- **Tokyo Night Pixel** — the dark one (neon blue frame + block)
- **Tokyo Night Pixel Day** — light palette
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
| `msime/pixel-tokyo-night-day/` | same |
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
one `skin.toml` per skin with flat colours, a 2 DIP frame, a solid block
highlight, the pixel font and a **pixel-art floating toolbar** (image mode:
every button icon is drawn on a 14 x 14 logical grid, 4 px per cell in a
56 x 56 px image, so strokes land on whole physical pixels at 100%, 150%
and 200% display scaling; 125% can still soften edges depending on how
水杉 resamples the image). Three skins, each keeping the same
palette in dark and light mode:

| skin | palette |
| --- | --- |
| `pixel-tokyo-night` | Tokyo Night — dark surface, neon blue frame, muted slate numbers |
| `pixel-tokyo-night-day` | Tokyo Night Day — clean paper surface, indigo block, muted slate numbers |
| `pixel-gameboy` | Game Boy DMG — the four LCD greens |

![水杉 candidate windows](screenshots/msime-showcase.png)

![水杉 floating toolbar](screenshots/msime-toolbar.png)

1. Install Fusion Pixel first (see above).
2. Copy the folders in `msime/` into `%LOCALAPPDATA%\metasequoiaime\skins\`
   (each folder name is the skin id).
3. 设置 → 皮肤 → 刷新皮肤, then pick **Tokyo Night Pixel**,
   **Tokyo Night Pixel Day** or **Game Boy DMG**.

Each skin sets `font_family = "Fusion Pixel"` (the family name the
font registers), `page_arrows = false` and `corner_radius_dip = 0`.
Note that current 水杉 builds take the candidate font and size from
`config.toml` `[appearance]` (`font` / `english_font` / `font_size`),
not from the skin: to get pixel candidate text, install Fusion Pixel
and select it there (设置 → 外观). The 12 px design size is sharpest
at multiples of 12; at other sizes it softens like any pixel font. The built-in page arrows
are vector glyphs whose colour the skin cannot control (they rendered
orange in one skin and near-invisible in another), so they are off and
paging is by keyboard. The toolbar uses `[toolbar] mode = "image"`: a
square-cornered 2 DIP frame matching the candidate window, a drag grip on
the left, and pixel icons for status, full/half width, punctuation,
simplified/traditional, emoji, keyboard, handwriting and settings. There
is no baked-in group divider, so hiding a button does not leave a stray
line. The background image is 260 DIP wide, sized for **all eight
buttons** (14 + 8 x 28 + 7 x 2 = 252 DIP); with the default six buttons
the right tail shows a faint halftone dot grid that buttons 7-8 mostly
cover when enabled. (1.3.0 sized the image for six buttons and buttons
7-8 rendered outside the frame; fixed in 1.4.0 after a real-hardware
check. 1.5.0 redrew every icon with 2-cell strokes — 。， punctuation,
pixel gear, pen over a writing line — muted the candidate numbers and
auxiliary codes so the candidate text carries the hierarchy, and
roomier geometry via the fluent base keys `padding`, `item_gap`,
`number_scale` and friends.) The other platforms use the same
palettes, not identical geometry; geometry keys such as `font_family`,
`border_width_dip` and `shadow` are read and validated but only drawn on
Windows. Toolbar assets are generated by `tools/generate_msime_assets.py`
(`--check` verifies the committed PNGs match regeneration).

## Notes

- Weasel/Squirrel colour values are `0xAARRGGBB` (Weasel, `color_format: argb`)
  and `0xAABBGG RR` (Squirrel, abgr). The same colours in the same order.
- On Rime everything is a flat fill: no images, no gradients (the 水杉
  toolbar is image-based, see above). The pixel feel comes from
  0 corner radius, a 2 px border, a solid highlight block, zero padded labels
  (`01`–`05`) and aliased rendering.
- Screenshots are real Weasel 0.18.0 captures at 125% scaling, typed `xiangsu`.
- fcitx5 has no text smoothing switch, so the pixel font there is a bit softer
  than on the other two.
- The 水杉 ports keep the same palette values as the Rime schemes. 水杉 numbers
  candidates itself, so the `01`–`05` style from Weasel does not carry over.
- 水杉 skins were verified on real hardware (Windows, 125% scaling)
  on 2026-12-25 at v1.5.0: all three skins switch and render in the
  settings preview (same renderer as the candidate window/toolbar),
  typing `shuishan` / `xiangsu` commits correctly, and the
  eight-button toolbar stays inside its frame. At 125% the
  2.5 px-per-cell grid softens edges slightly, as noted above.
  `screenshots/msime-*.png` are composites built from those real
  captures; the floating candidate window itself could not be
  screen-captured with the available tooling, so previews stand in
  for it.
- Game Boy keeps to the four DMG greens, so its number/translation
  colour (#306230 on #9bbc0f, about 3.3:1) is lower-contrast than the
  other skins by design; the selected block uses the brightest green
  for text, numbers and auxiliary codes alike (about 6.0:1).

## Credits

- Tokyo Night palette — enkia, https://github.com/enkia/tokyo-night-vscode-theme
- Fusion Pixel font — TakWolf, SIL OFL 1.1 (license text in `fonts/LICENSE-OFL.txt`)
- Game Boy DMG palette — the four classic LCD greens

MIT, see LICENSE.