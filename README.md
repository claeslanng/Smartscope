<h1 align="center">Smartscope</h1>

<p align="center">
  <b>A tempo-synced oscilloscope for checking that your kick and bass are in phase.</b><br>
  VST3 · Windows · by Claes Lanng Plugins
</p>

<p align="center">
  <a href="https://github.com/claeslanng/Smartscope/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/claeslanng/Smartscope?label=download&color=f08a24"></a>
  <a href="https://github.com/claeslanng/Smartscope/actions/workflows/build-windows.yml"><img alt="Build" src="https://github.com/claeslanng/Smartscope/actions/workflows/build-windows.yml/badge.svg"></a>
  <img alt="Format" src="https://img.shields.io/badge/format-VST3-3fb6ff">
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows-555">
  <img alt="License" src="https://img.shields.io/badge/license-AGPLv3-555">
</p>

<p align="center">
  <img src="docs/images/main.png" width="900" alt="Smartscope showing half a bar: a kick on sidechain 1 in orange, and the bass on the same track in light gray coming in as the kick dies away">
  <br><sub>A kick on sidechain 1 (orange) over the bass on the same track (gray), half a bar long.</sub>
</p>

---

## Download

Get the latest **`Smartscope-vX.Y.Z-Windows-VST3.zip`** from the [Releases page](https://github.com/claeslanng/Smartscope/releases/latest).

1. Unzip it.
2. Copy the `Smartscope.vst3` folder to `C:\Program Files\Common Files\VST3\`.
3. Rescan plugins in your DAW. In FL Studio: *Options → Manage plugins → Find more plugins*.

The plugin passes audio through unchanged, so it's safe on any track or on the master.

## Features

| | |
| --- | --- |
| **Tempo sync** | Locks to your DAW's tempo and song position. The window always starts on the beat and stays still while you loop. |
| **Window length** | 1/16, 1/8, 1/4, 1/2, 1 bar, 2 bars, 4 bars. |
| **Phase-friendly scale** | One combined trace (L+R) on a linear scale with dB labels. You can see polarity, so it's obvious when kick and bass push against each other. |
| **Sample-level zoom** | Zoom right in to individual samples. The grid switches from note values to milliseconds. |
| **Sidechain layers** | Route up to three other tracks into Smartscope and see each as its own colored layer. Typical use: kick over bass. |
| **Display low-pass** | Shows only the low end. It doesn't touch the audio, adds no phase shift or delay, and redraws instantly even when playback is stopped. |
| **Hold** | Keeps a snapshot as a reference trace. Nudge the bass, then compare. |
| **0 dB markers** | Red ticks show where the signal goes above 0 dBFS. |
| **Hover readout** | Time from the start of the window in ms, plus the sample's value, sign and level. |
| **Themes and colors** | Four themes, plus your own color (picker or #RRGGBB hex code) and opacity for every layer. A dice button gives the sidechain layers random colors that stay easy to see. Saved with the project. |
| **Any size** | Drag the corner from a 240 × 110 strip up to 7680 × 4320. Detach the window and give it a whole second monitor, a TV or a tablet, or tuck it into a corner. The controls make room as it shrinks, and the size is saved with the project. |
| **Scope only** | One click hides the header and controls so only the display is left. |

<p align="center">
  <img src="docs/images/zoom.png" width="900" alt="Smartscope zoomed in 68 times on the first 14 milliseconds of a kick">
  <br><sub>The first 14 ms of the kick (orange), zoomed in 68 times. The bass (gray) hasn't started yet.</sub>
</p>

## Make it big

Smartscope resizes freely, up to 7680 × 4320. In FL Studio, choose **Detached** in the plugin window's menu (the small arrow at the top left), drag the window to another screen, and pull the corner until it fills it. A second monitor, a TV or a tablet set up as an extra display all work. The grid adds 1/32 lines and finer dB labels as there's room, and the size is saved with the project.

For the cleanest picture, click the **corners button** in the header (next to **?**). The header and controls disappear and only the display is left. Move the mouse over it and a small button appears in the top-left corner to bring them back. This is saved with the project too.

It also goes small, down to 240 × 110. As the window shrinks, the status text, the logo and the less-used controls step aside, the layer chips become colored dots, and below about 760 × 350 Settings closes (the gear is grayed out until there's room again).

<p align="center">
  <img src="docs/images/fullscreen.png" width="900" alt="Smartscope filling a second monitor in FL Studio, showing the kick (blue) over the bass (gray)">
  <br><sub>Smartscope filling a second monitor: the kick on sidechain 2 (blue) over the bass (gray).</sub>
</p>

## Sidechain layers in FL Studio

1. Put Smartscope on the mixer track you want to look at, for example the bass.
2. Select the source track, for example the kick. Then right-click the small arrow under Smartscope's track and choose **Sidechain to this track**.
3. In Smartscope's plugin window, click FL's gear (*Detailed settings*), open **Processing**, and under *Connections* set **Sidechain 1** to the source track's number.
4. The **SC 1** chip in Smartscope's header lights up and the kick appears as a colored layer. Repeat for Sidechain 2 and 3.

Click a chip in the header to show or hide that layer. Colors and opacity are in **Settings**.

<p align="center">
  <img src="docs/images/fl-studio.png" width="900" alt="Two Smartscope windows in FL Studio: a drums track with kick, clap and perc on three sidechain layers, and a bass track with the kick on sidechain 2">
  <br><sub>In FL Studio. Top: drums, with the kick (orange), clap (blue) and a perc hit (purple) on sidechains 1 to 3. Bottom: the bass (gray) with the kick on sidechain 2 (blue).</sub>
</p>

## Mouse

| Over the display | Does |
| --- | --- |
| Wheel | Zoom in/out around the mouse |
| Shift + wheel (or horizontal swipe) | Scroll |
| Ctrl + wheel | Display gain |
| Alt + wheel | Window length |
| Drag | Pan |
| Double-click | Reset zoom |

When the transport is stopped, the scope free-runs at the project tempo while there is signal. When the signal goes silent, it keeps the last picture, so you can still zoom and filter it.

## Themes and settings

<p align="center">
  <img src="docs/images/themes.png" width="900" alt="Graphite, Midnight, Phosphor and Daylight themes">
  <br><sub>Graphite (orange kick, light gray bass) · Midnight (cyan, white) · Phosphor (amber, green) · Daylight (deep blue, near-black). Layer colors are chosen separately from the theme.</sub>
</p>

The gear button opens **Settings**:
- Theme.
- Color picker, hex code (#RRGGBB) and opacity for each layer and for the Hold trace. Every layer starts at 100% opacity.
- **Random colors** (the dice): new colors for sidechains 1–3, spread around the color wheel and bright enough to read on the current theme. Click again for another set; **Reset colors** goes back to the defaults.
- Display options: hover readout, play cursor, 0 dB markers, main layer on top.
- **Soft fill** (next to the theme): a see-through waveform with a crisp outline, easier to read on loud, busy mixes.

<p align="center">
  <img src="docs/images/settings.png" width="822" alt="Settings: a color, hex code, opacity and show toggle for each layer, random and reset colors, the theme, display options and About">
</p>

## Building from source

Requires CMake 3.22+ and a C++17 compiler (Visual Studio on Windows). JUCE 8 is downloaded automatically.

```sh
cmake -B build
cmake --build build --config Release --target Smartscope_VST3
```

The plugin ends up in `build/Smartscope_artefacts/Release/VST3/`.

There's also an offline test that feeds synthetic audio through the plugin with a fake host. It checks the tempo sync, the layout and the settings, and renders the UI to PNG files:

```sh
cmake -B build -DSMARTSCOPE_BUILD_TESTS=ON
cmake --build build --config Release --target RenderTest
```

The screenshots in this README and on the [product page](https://claeslanng.shop/smartscope/) come from the same program. It plays a real kick and bass (in `Tests/audio/`) through the plugin and renders at 2x:

```sh
RenderTest --site renders
python3 Tests/make_site_images.py renders --readme docs/images --site path/to/claeslanng.github.io/assets/img/smartscope
```

### Releases

Every push builds the plugin on GitHub Actions. To publish a new version:

1. Bump `VERSION` in `CMakeLists.txt`, for example `project(Smartscope VERSION 1.2.0)`.
2. Add a `## [1.2.0]` section to [CHANGELOG.md](CHANGELOG.md).
3. Push to `main`.

The build creates the `v1.2.0` tag and a Release with the zipped plugin, using that changelog section as the release notes.

### Project layout

```
Source/
  PluginProcessor.*   audio capture: tempo sync, window buffer, sidechain layers
  ScopeView.*         waveform drawing, grid, zoom, display low-pass, hold
  PluginEditor.*      window, header and footer controls, look-and-feel
  SettingsPanel.*     themes, layer colors, display options, about
  Themes.h            color themes
  UISettings.h        saved display preferences
Tests/RenderTest.cpp  offline checks, UI renders, and the screenshot mode (--site)
Tests/make_site_images.py  turns the renders into README and website images
Tests/audio/          the kick and bass the screenshots are rendered with
docs/images/          screenshots used in this README
```

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## License

Smartscope is free software, licensed under the [GNU Affero General Public License v3.0](LICENSE) (AGPLv3).
You may use, study, share and modify it. If you distribute a modified version, you must share its source
under the same licence. Built with [JUCE](https://juce.com), used under its AGPLv3 licence.

---

<p align="center"><sub>Made by <b>Claes Lanng Plugins</b> · <a href="https://claeslanng.shop">claeslanng.shop</a></sub></p>
