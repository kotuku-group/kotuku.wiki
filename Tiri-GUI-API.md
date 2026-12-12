The GUI API provides the colour types, theme state, fonts, fill effects and vector helpers that sit underneath the widget packages.  The widgets themselves are documented in [Widgets](Tiri-Widgets).

Load it with:

```lua
import 'gui'
```

This page documents the public surface of the `gui` package as of 2026-11-06.

## Table of Contents

<!-- toc -->

[Overview](#overview)

&nbsp;&nbsp;&nbsp;&nbsp;[Public fields](#public-fields) | [Style configuration](#style-configuration) | [gui.styleDefaults()](#guistyledefaults)

[Colour Management](#colour-management)

&nbsp;&nbsp;&nbsp;&nbsp;[Constructors](#constructors) | [Properties and methods](#properties-and-methods) | [Extraction methods](#extraction-methods)

[Themes](#themes)

&nbsp;&nbsp;&nbsp;&nbsp;[Palettes](#palettes) | [Theme tables](#theme-tables) | [Custom themes](#custom-themes) | [gui.buildTheme()](#guibuildtheme) | [gui.getTheme()](#guigettheme) | [gui.getThemeName()](#guigetthemename) | [gui.setTheme()](#guisettheme) | [gui.configureScene()](#guiconfigurescene) | [gui.zoomKey()](#guizoomkey) | [gui.zoomReserved()](#guizoomreserved) | [gui.reserveZoomKeys()](#guireservezoomkeys) | [gui.applyStyle()](#guiapplystyle) | [gui.registerWidget()](#guiregisterwidget) | [gui.broadcastTheme()](#guibroadcasttheme)

[Fonts, Sizing And Units](#fonts-sizing-and-units)

&nbsp;&nbsp;&nbsp;&nbsp;[Interface](#interface) | [Fonts](#fonts) | [gui.getFontHeight()](#guigetfontheight) | [gui.fontStyle()](#guifontstyle) | [gui.fontList](#guifontlist) | [Sizing](#sizing) | [gui.layout](#guilayout) | [gui.pixel()](#guipixel) | [gui.cornerRadius()](#guicornerradius)

[Fill Effects](#fill-effects)

&nbsp;&nbsp;&nbsp;&nbsp;[Grammar](#grammar) | [fill()](#fill) | [Effects](#effects) | [Canonical form and sharing](#canonical-form-and-sharing) | [Adding effects](#adding-effects) | [gui.parseFill()](#guiparsefill) | [gui.applyFillEffect()](#guiapplyfilleffect) | [gui.registerFill()](#guiregisterfill) | [gui.createIcon()](#guicreateicon) | [gui.rgbToIconTheme()](#guirgbtoicontheme)

[Vector Helpers](#vector-helpers)

&nbsp;&nbsp;&nbsp;&nbsp;[gui.forVector()](#guiforvector) | [gui.applyFill()](#guiapplyfill) | [gui.simpleGradient()](#guisimplegradient) | [gui.separator()](#guiseparator)

<!-- /toc -->

## Overview

### Public fields

When imported, `gui` initialises these publicly accessible fields:

|Field|Description|
|-|-|
|`theme`|The name of the global default theme, read from the style configuration.  Defaults to `light`.|
|`themes`|All loaded theme tables, keyed by name.  `light` and `dark` are always present.  See [Theme tables](#theme-tables).|
|`palettes`|All available palette families, keyed by name.  See [Palettes](#palettes).|
|`palette`|The selected palette family, e.g. `gui.palettes.ocean`.  Use `gui.palette.light` or `gui.palette.dark` to read a variant.  If the style configuration overrides any of the palette's colours, this is a copy of the family with the overrides applied, and `gui.palettes` is unchanged.|
|`paletteTheme`|Either `light` or `dark`, as read from the style configuration.|
|`defaultFill`|An optional fill that replaces the fill of every icon effect in the built-in themes, e.g. `fill(orange)`.  Read from the style configuration; `nil` by default.|
|`defaultFX`|Optional effects appended to every icon effect in the built-in themes, e.g. `emboss()`.  Read from the style configuration; `nil` by default.|
|`interface`|Base interface settings: display density, base font size and icon folder.  See [Interface](#interface).|
|`fonts`|Shared font presets used by the widgets.  See [Fonts](#fonts).|
|`fontList`|A lazily evaluated table of installed fonts.  See [gui.fontList](#guifontlist).|
|`sizing`|Recommended widget dimensions.  See [Sizing](#sizing).|
|`fills`|Fill presets for fill effects.  See [fill()](#fill).|
|`effects`|The effects available to fill effects, such as `emboss()`.  See [Effects](#effects).|
|`configureScene`|A hook called by each new window.  See [gui.configureScene()](#guiconfigurescene).|
|`mtColour`|The metatable used by colour objects.|

`gui.interface.dpi`, `gui.fonts`, `gui.sizing` and `gui.themes` are evaluated on first access rather than at import time, because they depend on the display density.

### Style configuration

The user's style preferences are read from `user:config/style.json` when `gui` is imported.  The file is read before any of `gui.interface`, `gui.fonts`, `gui.sizing` or `gui.themes` can resolve, because widget packages capture some of those values when they are imported.  Changing the file therefore affects applications that are started afterwards, not those that are already running.

Every section and key is optional:

```json
{
  "style": {
    "theme":        "light",
    "palette":      "ocean",
    "paletteTheme": "light",
    "fill":         "fill(cmap:flare)",
    "effects":      "emboss()",
    "paletteColours": {
      "ocean": { "light": { "prime": "oklch(0.6 0.15 250)" }, "dark": { "bkgd": "#1d2430" } }
    }
  },
  "interface": {
    "fontSize": 12, "dpi": 120, "flashTime": 1.5, "tabPing": 0.3, "pingSize": 30, "tabPingDistance": 40
  },
  "sizing": {
    "window": { "gap": 12 },
    "widget": { "width": 160, "gap": 4, "margin": 6, "labelGap": 12, "edgeWidth": 2, "cornerSize": 0.07, "height": 1.2 }
  },
  "fonts": {
    "default": { "face": "Noto Sans", "size": "100%", "style": "medium" },
    "widget":  { "size": 11, "glow": "0.1em #ff0000" }
  }
}
```

|Section|Key|Description|
|-|-|-|
|`style`|`theme`|The global default theme, copied to `gui.theme`.  Defaults to `light`.|
||`palette`|The palette family, copied to `gui.palette`.  An unrecognised name is ignored and `ocean` is retained.|
||`paletteTheme`|`light` or `dark`, copied to `gui.paletteTheme`.  If the palette does not define the variant, `light` is used.|
||`fill`|An icon fill spec, copied to `gui.defaultFill`.|
||`effects`|An effects spec, copied to `gui.defaultFX`.|
||`paletteColours`|The user's colours for the palettes, keyed by palette name, then `light` or `dark`, then palette key such as `prime` or `bkgd`.  The colours of the selected palette replace its own in `gui.palette`.  A colour is any colour string that the vector painter accepts, or `none`.  Entries for keys or variants that the palette lacks are ignored.  The Theme tool (`apps/theme.tiri`) edits this section.|
|`interface`|`fontSize`, `flashTime`, `tabPing`, `pingSize`, `tabPingDistance`, `iconTheme`|Replace the defaults in `gui.interface`.  See [Interface](#interface).|
||`dpi`|Replaces the detected display density, which makes it a scale factor for the whole interface.  Omit it to use the display density.|
|`sizing`|`window`, `widget`|Replace the defaults in `gui.sizing.window` and `gui.sizing.widget`.  Values are pixels at 96 DPI and are scaled to `dpi` like the defaults, except `widget.height`, which is a multiplier.  See [Sizing](#sizing).|
|`fonts`|One table per role|Partial overrides of the [font presets](#fonts).  A role takes `face`, `size` (points, or a percentage of `interface.fontSize` such as `"120%"`) and `style`.  Any other key is a [font definition](Font-Definitions) key that is added to the theme text sets of the role, e.g. `"shadow": "0.15em 0.2em 0em rgba(0,0,0,0.66)"` or `"glow": "0.1em #ff0000"`.  A `fill` key replaces the palette's text colour.  Each definition key is validated with the Vector module's `NormaliseTextStyle()`, and a value that holds a `;` is rejected.  Keys that are not given keep their defaults.|

The values are validated individually.  An invalid value, such as a string where a number is expected, a negative duration, an unknown palette or font role, or a fill spec that `gui.parseFill()` rejects, is reported on the console and ignored, so that the default applies.  Unknown keys are ignored silently, so that other tools can store data in the file.

If the file does not exist, it is created with `theme = light`, `palette = ocean` and `paletteTheme = light`.  If it cannot be parsed, an error is printed and the defaults are used; delete the file to reset it.

`fill` and `effects` change the icon effects of the built-in themes.  For example, `"fill": "fill(orange)"` and `"effects": "emboss()"` turn every `fill(pearl)` and `fill(carbon)` icon into `fill(orange) emboss()`.

#### Alternative configuration files

A script can name another style file with the `guiStyle` key, e.g. `origo app.tiri guiStyle=temp:style.json`, or `Script.setKey('guiStyle', Path)` for a child `Tiri` object.  The file is only read; it is never created or written, and a missing file gives the defaults.  This lets tests and style previews run with a known configuration instead of the user's.

### gui.styleDefaults()

`defaults = gui.styleDefaults()`

Returns a new copy of the library's defaults for the `interface`, `sizing` and `fonts` sections of the style configuration, in the form that the file uses: sizing values are pixels at 96 DPI and font sizes are points or percentages.  `interface.dpi` is absent, because the display density is used by default.  Changing the copy has no effect on the library.

Use the result to reset settings, or to write only the values that differ from the defaults.

## Colour Management

Colours are represented by a single metatable, `gui.mtColour`, storing unclamped normalised sRGB channel values (`r`, `g`, `b`, `a`) in a private backing store.  Channel values are read-only; attempting to write `r`, `g`, `b`, `a` or any arbitrary field raises an exception.

Each colour carries a writable `colourspace` field (defaulting to `'srgb'`) that controls how `interpolate()` blends colours and how `tostring()` formats the colour.  Supported colourspaces are `'srgb'`, `'srgb-linear'` (alias `'linear'`), `'oklch'`, `'oklab'`, `'hsv'`, `'hsl'`, and `'display-p3'` (alias `'p3'`).  Colourspace conversions are computed lazily and cached privately on the colour instance.

Two colours compare equal with `is` when their underlying `r`, `g`, `b` and `a` values are equal, regardless of their `colourspace`.

### Constructors

```lua
c = gui.colour('#336699')
c = gui.colour('oklch(0.653 0.135 242.687)')
c = gui.colour('oklch(0.653 0.135 242.687)', 'srgb')
c = gui.srgb(255, 128, 64, 255)
c = gui.nrgb(1.0, 0.5, 0.25, 1.0)
c = gui.hsv(210, 0.5, 0.75, 1.0)
c = gui.oklch(0.65, 0.2, 240, 1.0)
```

- `gui.colour(Value, ColourSpace, KV)` parses a CSS/SVG colour string via `mVec.ReadPainter()` (supporting hex, named colours, `rgb()`, `rgba()`, `hsl()`, `hsla()`, `hsv()`, `oklab()`, `oklch()`, `lab()`, `lch()`, and `color(...)`), clones an existing `gui.mtColour`, or wraps a `{ r, g, b [, a] }` table.  When parsing a string without an explicit `ColourSpace`, the colourspace is auto-detected from the CSS syntax and otherwise defaults to `'srgb'`.  Invalid strings or non-colour painter references such as `url(#...)` raise an exception.  Channels are stored unclamped so wide-gamut colours are preserved without clipping.
- `gui.srgb(R, G, B, A, KV)` accepts 8-bit channel values (`0..255`).  Missing channels default to `0`, except `A` which defaults to `255`.
- `gui.nrgb(R, G, B, A, KV)` accepts unclamped normalised sRGB channel values.  `R`, `G` and `B` are required and `A` defaults to `1`.
- `gui.hsv(H, S, V, A)` creates a colour from HSV values (`H` in degrees, `S`/`V`/`A` normalised) with `colourspace` set to `'hsv'`.
- `gui.oklch(L, C, H, A)` creates a colour from OKLCH values with `colourspace` set to `'oklch'`.
- `KV` is an optional table of extra read-only key-values to associate with the colour, such as a gradient stop `offset`.

### Properties and methods

- `col.r`, `col.g`, `col.b`, `col.a`: Read-only unclamped normalised sRGB channels.
- `col.colourspace`: Read/write colourspace name used by `interpolate()` and `tostring()`.
- `tostring(col)`: Formats the colour as a CSS string in its active `colourspace` (e.g. `rgb(255 128 64)`, `color(srgb ...)` for out-of-gamut sRGB, `oklch(...)`, `oklab(...)`, `hsv(...)`, `hsl(...)`, `color(srgb-linear ...)`, or `color(display-p3 ...)`).

|Method|Description|
|-|-|
|`col.interpolate(Other, Ratio, ColourSpace)`|Returns a new `gui.mtColour` blended between `col` and `Other` (a `gui.mtColour` or CSS colour string) in `col.colourspace` or the optional `ColourSpace` override.  `Ratio` defaults to `0.5` and is not clamped.|
|`col.withAlpha(Alpha)`|Returns a new `gui.mtColour` with alpha multiplied by `Alpha`, preserving `colourspace`.|
|`col.brightness()`|Returns the largest sRGB channel, equivalent to the `V` component of HSV.|
|`col.luminance()`|Returns the WCAG 2.x relative luminance (BT.709 coefficients).|

### Extraction methods

All `to*()` methods return a fresh plain table (or string for `toHex()`), so mutating the result does not affect the colour's private cache.

|Method|Result|
|-|-|
|`col.toRGB()`|`{ r, g, b, a }` — unclamped normalised sRGB.|
|`col.toSRGB()`|`{ r, g, b, a }` — 8-bit sRGB clamped to `0..255` and rounded to integers.|
|`col.toHex()`|`'#RRGGBB'` (or `'#RRGGBBAA'` when translucent), clamped to sRGB.|
|`col.toLinearRGB()`|`{ r, g, b, a }` — linearised sRGB.|
|`col.toHSV()`|`{ h, s, v, a }` — `h` in `[0, 360)`, `s`, `v`, `a` normalised.|
|`col.toHSL()`|`{ h, s, l, a }` — `h` in `[0, 360)`, `s`, `l`, `a` normalised.|
|`col.toDisplayP3()`|`{ r, g, b, a }` — Display P3 channels.|
|`col.toOKLab()`|`{ okl, oka, okb, a }` — OKLab channels.|
|`col.toOKLCH()`|`{ okl, okc, okh, a }` — OKLCH channels (`okc` and `okh` are `0` for neutral colours).|

## Themes

A theme is a table of property sets that the widgets apply to their vectors.  Themes are tracked per `VectorScene`, so each window can have its own theme.  The built-in `light` and `dark` themes take their colours from a palette.

### Palettes

`gui.palettes` contains the palette families `ocean`, `orangeApples`, `greenland`, `sunrise` and `candyfloss`.  Each family defines `light` and `dark` variants.  Each variant contains a `type` field set to `light` or `dark`, and these CSS colour fields:

|Field|Description|
|-|-|
|`bkgd`|The standard background for large amounts of text, such as documents and code.  Near-white in a light palette.|
|`inverse`|Contrasts strongly with `bkgd`.  Used for heavy contrast, e.g. menu backgrounds in the light theme.|
|`prime`|A colour with strong chroma for drawing attention, e.g. selections.|
|`contrast`|Complements `prime` with a strongly contrasting hue.  Used for highlights and focus.|
|`neutral`|The default background for undefined areas, e.g. window backgrounds.|
|`mid`|Separates an area from `bkgd` without drawing attention, e.g. scrollbar and slider tracks.  May be `none`.|
|`edge`|The stroke colour for widget borders.|
|`text`|The default colour for text drawn over `bkgd`.|
|`altText`|The colour for text drawn over `prime` when highlighted or selected.  Can be the same as `text`.|

The `light` theme always uses `gui.palette.light` and the `dark` theme always uses `gui.palette.dark`.  The themes are built from the palette on first access to `gui.themes`, so replacing `gui.palette` afterwards does not change them.  Use [gui.buildTheme()](#guibuildtheme) to build a theme from another palette.

### Theme tables

`gui.themes.light` and `gui.themes.dark` contain these top-level fields:

|Field|Description|
|-|-|
|`scheme`|`light` or `dark`, for code that adapts to the brightness of the theme.|
|`palette`|The palette variant that the theme was built from.|
|`init`|Optional `function(Scene)` that adds scene definitions required by the theme.  It is called when the theme is assigned to a scene.  The dark theme uses it to register the `dark_vslider` and `dark_hslider` patterns.|

The remaining fields are sections, one per widget family.  Most entries are property sets: tables of vector field values that are merged into the vectors that a widget creates, e.g. `{ fill = ..., stroke = ..., strokeWidth = 2, cornerX = 4, cornerY = 4 }`.

Text sets, such as `window.text` and `panel.title`, are different: they hold [font definition](Font-Definitions) keys, not VectorText fields.  A standard text set holds `fill`, `face`, `size` (pixels), `style` and any further definition keys of its font role, e.g. `{ fill = '#202020', face = 'Noto Sans UI', size = 15, style = 'Regular' }`.  A `style` can be a style name such as `Medium`; a variable font can be given `weight`, `width`, `italic` and axis tag keys as well.  Widgets apply a text set by converting it with [gui.fontStyle()](#guifontstyle) and assigning the result to the VectorText `fontStyle` field, so a text set must not be merged into a VectorText's fields directly; VectorText has no `size` or `style` field, and creating the text raises an error.  Keys such as `fontSize`, `fontStyle`, `x` and `y` are not definition keys, so they are ignored with a warning.

|Section|Entries|Used by|
|-|-|-|
|`page`|`bkgd`, `border`, `borderFocus`, `text` (sets); `textHighlight`, `textHighlightBkgd`, `textSelect`, `textSelectBkgd` (colours); `icon`, `iconHighlight` (fill effects)|Views and other paper-like areas.|
|`list`|`text` (set); `textHighlight`, `textHighlightBkgd`, `textSelect`, `textSelectBkgd` (colours)|Item text in list and column views, and the file view's filter list.  Highlight and selection colours apply to items in those lists.|
|`widget`|`text`, `bkgd`, `stroke`, `strokeFocus`, `disabled`|Non-input widgets.|
|`icon`|`text` (set); `effect` (fill effect)|`gui.icon`|
|`input`|`bkgd`, `focus`, `text`, `disabled`|Input, combobox and toggle.|
|`window`|`bkgd`, `text`, `stroke` (sets); `icon` (fill effect)|Windows, labels, separators and column banners.|
|`button`|`bkgd`, `highlight`, `focus`, `text`, `disabled`, `primary`|`gui.button`, and the toolbar hover fill.  `primary` holds overrides of the other sets for buttons created with the `primary` option.|
|`menubar`|`bkgd`, `text`, `highlight`, `menu`|`gui.menubar`.  `menu` refers to the theme's `menu` section.|
|`menu`|`bkgd`, `border`, `highlight`, `text` (sets); `icon` (fill effect)|`gui.menu`|
|`dropdown`|`bkgd`, `border`, `highlight`, `text`, `textHighlight` (sets); `icon`, `iconHighlight` (fill effects)|Combobox drop-down lists.|
|`panel`|`bkgd`, `title`, `meta`, `metaHighlight`, `divider`, optional `header` (sets); `headerPad`, `metaGap`, optional `headerHeight` (pixels)|`gui.panel`.  `metaHighlight` is applied over `meta` while the pointer is over a clickable meta.  `header` is optional; when defined, e.g. `{ fill = 'black' }`, it is drawn over the background of the header, inside the border and above the divider, with its top corners following a rounded `bkgd`.  `headerPad` is the inset of the header content from the panel edges, and `metaGap` the minimum space between the title and the meta.  `headerHeight` is absent by default, which sizes the header from its fonts.  The default duration of `flash()` messages is `gui.interface.flashTime`.|
|`slider`|`bkgd`, `fore`, `foreHighlight`, `foreFocus`, `tick`, `disabled`|`gui.slider`|
|`scrollbar`, `scrollbar_v`, `scrollbar_h`|`bkgd`, `fore`, `foreHighlight` (sets); `thickness` (pixels)|`gui.scrollbar`.  The light theme defines `scrollbar`; the dark theme defines separate vertical and horizontal sections.  A widget reads `scrollbar_v` or `scrollbar_h` first and falls back to `scrollbar`.|
|`toolbar`|`bkgd`, `groupBorder`, `highlight` (sets); `iconSize` (pixels); `icon`, `iconHighlight` (fill effects)|`gui.toolbar`|
|`tooltip`|`bkgd`, `text`|`gui.tooltip`|
|`desktop`|`bkgd` (colour)|Desktop backgrounds.|

Fills in property sets are fill strings, so plain colours, layered fills, gradients and pattern references such as `url(#dark_vslider)` are permitted.  Fill effect entries are specs such as `fill(pearl)`; see [Fill Effects](#fill-effects).

Widgets that accept a `theme` option deep-merge it with the scene theme, so an override only needs to give the properties that change.  Check each widget for whether its `theme` option overrides one section or the whole theme.

### Custom themes

`gui.setTheme()` loads an unknown theme name from `config:themes/<Name>.tiri`.  The script must register a theme table in `gui.themes[Name]`, normally by copying `light` or `dark` and overriding values:

```lua
import 'gui'

gui.themes.slate = table.merge(gui.themes.dark, {
   button = { bkgd = { fill = 'rgb(70 80 100)' } },
   toolbar = { icon = 'fill(ocean) emboss()' }
}, true, true)
```

A theme can define `init(Scene)` to add scene definitions, and can replace `gui.configureScene()` to add definitions to every window scene.

### gui.buildTheme()

`theme = gui.buildTheme(Scheme, Options)`

Builds a new `light` or `dark` theme table from a palette, icon style and edge sizing.  The result has the same structure as `gui.themes.light` and `gui.themes.dark`, including `scheme`, `palette`, `init` and the `menubar.menu` link, and is ready for [window.setTheme()](Tiri-Widgets#window-themes).  Each call creates new tables, so the result can be changed without affecting other themes.  An unknown `Scheme`, or a palette without a variant for it, raises `ERR_Args`.

`Options` is optional.  Options that are not given take the values that were loaded from the [style configuration](#style-configuration):

|Option|Description|
|-|-|
|`palette`|A palette family from `gui.palettes`.  The variant that matches `Scheme` is used.  Defaults to `gui.palette`.|
|`fill`|An icon fill spec, such as `fill(cmap:flare)`, that replaces the fills of the theme's icon effects.  Defaults to `gui.defaultFill`.  `false` uses the theme's own fills.|
|`effects`|An effects spec, such as `emboss()`, appended to every icon effect.  Defaults to `gui.defaultFX`.  `false` adds no effects.|
|`edgeWidth`|The stroke width of widget edges, in pixels at 96 DPI.  It is scaled to `gui.interface.dpi`.  Defaults to `gui.sizing.widget.edgeWidth`.|
|`cornerSize`|The corner radius of widget edges, as a fraction of the normalised diagonal of each edge's area.  See [Sizing](#sizing).  Defaults to `gui.sizing.widget.cornerSize`.|

Fonts and other sizing values come from the resolved `gui.fonts` and `gui.sizing`, because widget layouts are built from them.

```lua
win.setTheme(gui.buildTheme('dark', { palette = gui.palettes.sunrise, effects = 'emboss()', cornerSize = 0 }))
```

`gui.themes.light` and `gui.themes.dark` are the results of `gui.buildTheme('light')` and `gui.buildTheme('dark')`.

### gui.getTheme()

`theme = gui.getTheme(Object)`

Returns the active theme table for `Object`:

- If `Object` is a `VectorViewport`, the theme of its scene is returned.
- If `Object` is a `VectorScene`, the theme of that scene is returned.
- If `Object` is `nil`, the global default theme (`gui.themes[gui.theme]`) is returned.
- Any other class raises an exception.

A scene without a theme is assigned the global default theme on first access, and the theme's `init()` function is called for it.

Note: A window's theme is also available in its `theme` field.  Each window registers its theme under a name of its own, `window-<SceneID>`, so the table returned for a window's scene may be a merged copy of the base theme.  See [Window themes](Tiri-Widgets#window-themes).

### gui.getThemeName()

`name = gui.getThemeName(Object)`

Returns the name of the active theme, which is its key in `gui.themes`.  `Object` is resolved in the same way as for `gui.getTheme()`.

The name is needed when a theme is carried over to another scene, because `gui.setTheme()` takes a name rather than a table.  Pop-up widgets such as `gui.menu` use this to adopt the theme of the window that opens them:

```lua
gui.setTheme(popupScene, gui.getThemeName(Window.scene))
```

### gui.setTheme()

`theme = gui.setTheme(Object, Theme)`

Sets the active theme and returns the theme table.  `Theme` is a theme name and is required.

- Passing `nil` for `Object` changes the global default theme, `gui.theme`.  This does not affect scenes that already have a theme.
- Passing a viewport or scene sets the theme of that scene only, and calls the theme's `init()` function for it.
- If `Theme` is not loaded, `config:themes/<Theme>.tiri` is executed to load it.  See [Custom themes](#custom-themes).  If that file does not exist, a message is printed and `light` is used.

### gui.configureScene()

`gui.configureScene(Window, Scene)`

Called by each new `gui.window` after its scene has been created and its theme applied.  The default implementation does nothing.  A custom theme can replace this function to add definitions, such as images and patterns used by fills, to every window scene.

### gui.zoomKey()

`gui.zoomKey(Qualifiers, Code, Unicode)`

Identifies a window zoom key.  Ctrl must be held, with neither Alt nor Command held; Shift and key repeat are allowed.  Returns `'in'` for Equals (with or without Shift), Plus, keypad Plus or Unicode 43; `'out'` for Minus, keypad Minus or Unicode 45; and `'reset'` for Zero or keypad Zero.  Other combinations return `nil`.  The caller checks `KQ_PRESSED` or `KQ_RELEASED` separately.

### gui.zoomReserved()

`gui.zoomReserved(Scene, Qualifiers, Code, Unicode)`

Returns `true` when `Scene.state().zoomKeys` is `true` and `gui.zoomKey()` recognises the combination.  Windows set this flag unless constructed with `zoom=false`.  A `nil` scene returns `false`.  This compatibility/query helper does not enforce ownership; native keyboard reservations now prevent other routed handlers from acting on the combinations.

### gui.reserveZoomKeys()

`gui.reserveZoomKeys(Target, Callback)`

Registers the zoom combinations with the native keyboard router against a surface or focused vector scope.  Returns an input registration with `unsubscribe()`.  The callback receives the same five arguments as `input.keyboard()` and should check `KQ_PRESSED` before invoking an action.  The reservation also owns repeats and release, including when Ctrl is released first.  Window constructors manage this registration automatically.  Popups from a zoom-enabled window install a blocking reservation on their own surface without forwarding the action to the parent.

### gui.applyStyle()

`gui.applyStyle(Vector, Set)`

Assigns every key-value of the property set `Set` to `Vector`.  `nil` is ignored.  Widgets use this to switch between theme states, for example:

```lua
gui.applyStyle(bkgd, theme.input.focus)
```

Text sets hold font definition keys rather than VectorText fields, so they are not applied with `gui.applyStyle()`.  Assign `gui.fontStyle(Set)` to the text's `fontStyle` field instead, which can be done after the text is created.

### gui.registerWidget()

`gui.registerWidget(Viewport, Widget)`

Registers a widget to receive theme updates from `gui.broadcastTheme()`, which `window.setTheme()` uses.  This is an internal function for widget libraries.

`Widget` is the widget's interface table.  It must have a `viewport` field and an `applyTheme(Theme)` function.  `applyTheme()` receives the complete theme table.  It rebuilds the widget's own section of the theme from it, then updates the values that can change in place: fills, strokes, stroke widths, opacity and text colour.

The registry belongs to the outermost scene that contains `Viewport`.  It holds widgets weakly, so an entry lasts until the first garbage collection after the widget is no longer referenced.  Widgets are updated in no particular order.

### gui.broadcastTheme()

`gui.broadcastTheme(Scene, Theme)`

Calls `applyTheme(Theme)` on every widget registered with the outermost scene of `Scene`.  Widgets whose viewport no longer exists are skipped.  An error raised by a widget is logged and does not stop the broadcast.

## Fonts, Sizing And Units

### Interface

```lua
gui.interface = {
   dpi       = 96,        -- Display density, resolved on first read
   fontSize  = 11,        -- Base size in points for percentage sizes in gui.fonts
   iconTheme = 'Default', -- Named folder to load the icons from
   flashTime = 1.5,       -- Default duration of flashed messages, such as panel flash(), in seconds
   tabPing   = 0.3,       -- Seconds that the tab ping stays visible in a window; 0 disables it
   pingSize  = 30,        -- Size of the tab ping ring
   tabPingDistance = 40   -- Tabs within this distance of the last ping don't ping (px at 96 DPI); 0 always pings
}
```

The defaults can be changed in the [style configuration](#style-configuration).  Unless the configuration sets `dpi`, it is read from the main display, as the average of its horizontal and vertical density, the first time it is accessed.  It falls back to `96` if the display cannot be queried.  `gui.fonts` is converted to pixels at `dpi` and `gui.sizing` is scaled by `dpi / 96` when they are first accessed, so set `dpi` before reading either table if you need to override it.

### Fonts

`gui.fonts` provides font presets for common roles:

|Preset|Face|Size|Style|Purpose|
|-|-|-|-|-|
|`default`|Noto Sans UI|`100%`|Regular|General text.|
|`window`|Noto Sans UI|`100%`|Regular|Text placed against the window background.|
|`filesys`|Noto Sans UI|`100%`|Regular|File and folder names.|
|`icon`|Noto Sans, Noto Sans UI|`100%`|Bold|Icon labels.|
|`menu`|Noto Sans, Noto Sans UI|`100%`|Medium|Menu and drop-down items.|
|`page`|Noto Sans, Noto Sans UI|`100%`|Medium|Text bodies.|
|`list`|Noto Sans UI|`100%`|Regular|List item text.|
|`small`|Noto Sans UI|9|Regular|Text at small sizes.|
|`xsmall`|Micro|6|Medium|The smallest legible size.|
|`large`|Noto Sans, Noto Sans UI|`130%`|Medium|Headers.|
|`input`|Noto Sans UI|`100%`|Regular|Text inside input widgets.|
|`widget`|Noto Sans UI|`100%`|Regular|Text inside non-input widgets, including widget labels.|

Sizes are points, or a percentage of `gui.interface.fontSize`.

Each preset has these fields:

|Field|Description|
|-|-|
|`face`|The font family name.  A comma-separated list of families is permitted.|
|`style`|The font style.  Defaults to `medium`.|
|`size`|The font size in pixels at the display density, as a whole number.  It can be given to `VectorText.fontSize` without a unit.|
|Other keys|Optional [font definition](Font-Definitions) keys from the [style configuration](#style-configuration), such as `fill`, `shadow` or `glow`.  They are carried into the role's theme text sets.|

The presets can be changed per role in the [style configuration](#style-configuration).  Sizes are configured in points, or as a percentage of `gui.interface.fontSize`, and are resolved on first access: a percentage is converted to `gui.interface.fontSize * percentage` points, and every point size is then converted to pixels as `points * dpi / 72` and rounded.  At 96 DPI, an 11pt size resolves to 15.

Theme text sets are built from these presets: each set is a copy of its role's preset with the palette's text colour as `fill`, unless the preset gives a `fill` of its own.  A preset is itself a valid font definition table, so `gui.fontStyle(gui.fonts.window)` gives a definition for VectorText.

### gui.getFontHeight()

`spacing, height, ascent = gui.getFontHeight(Font)`

Returns the recommended line spacing, height and ascent (cap height) of a font in pixels.

`Font` is a font preset from `gui.fonts`, or a theme text set.  The face is read from `face`, the size from `size`, and the style from `style`, defaulting to `Medium`.  A numeric size is in pixels.  A size with a unit, such as `'12pt'`, is converted at 96 DPI, as VectorText converts it.  Other keys are ignored.  The metrics are cached by face, style and size, so repeated calls for the same font are cheap.

```lua
line_spacing, height, ascent = gui.getFontHeight(gui.fonts.window)
_, _, ascent = gui.getFontHeight(gui.getTheme(viewport).page.text)
```

To centre a line of text vertically in a box, place its baseline at `(BoxHeight + ascent) / 2`.  This centres the capitals, which reads as centred for mixed-case text and digits.

### gui.fontStyle()

`definition = gui.fontStyle(Config)`

Converts a table of [font definition](Font-Definitions) keys, such as a theme text set or a font preset, to a font definition string for the VectorText `fontStyle` or `mergeStyle` field.  Each key and value is written as `key=value`, separated by `; `.

- The order of the keys follows table iteration and is unspecified.  Use the Vector module's `NormaliseTextStyle()` if a canonical string is needed, e.g. for comparisons.
- Values are not escaped, so a value must not contain `;`.
- Keys are not validated.  VectorText logs and ignores keys that it doesn't recognise, such as `fontSize`.
- An empty table gives an empty string.

To modify a text set, merge the changes into a copy first, so that the shared theme is not changed:

```lua
theme = gui.getTheme(viewport)
title = viewport.new('VectorText', {
   x = 10, y = 30, string = 'Settings',
   fontStyle = gui.fontStyle(table.merge(theme.window.text, { style = 'Bold', size = '14pt' }))
})
```

The `properties` of a [font dialog](Tiri-Widgets#font-dialog) result can be passed to `gui.fontStyle()` in the same way.

### gui.fontList

`gui.fontList` is a thunk that resolves to a table of installed fonts, built from `fonts:fonts.cfg` and `fonts:options.cfg`.  It is evaluated on first use and the result is cached.  The table is keyed by font name, and each entry contains:

|Field|Description|
|-|-|
|`name`|The font name.|
|`alias`|The name of the font that this font is an alias for, if any.|
|`aliasStyle`|The style that an alias declares in `fonts:options.cfg`, e.g. `width=90`, if any.  It applies to the font that the alias refers to.|
|`styles`|An array of style names.  Defaults to `Regular` only.|
|`sizes`|An array of fixed point sizes, present only for fonts that declare them.|
|`axes`|An array of variable font axis tags, e.g. `wght` and `wdth`, present only for variable fonts.|
|`hidden`|`true` if the font should be hidden from font selection lists.|
|`scalable`|`true` if the font is scalable.|
|`host`|`true` if the font is provided by the host (`user:config/host_fonts.cfg`) rather than the `fonts:` volume.|

### Sizing

`gui.sizing.widget` holds recommended layout dimensions, in pixels, scaled from a 96 DPI baseline to `gui.interface.dpi`.  The exceptions are `height` and `cornerSize`, which are multipliers and are not scaled.  The font sizes that `height` multiplies and the areas that `cornerSize` applies to already follow the density.  `gui.sizing.window.gap` (12 at 96 DPI) is the recommended gap between window content and its edges.  Both can be changed in the [style configuration](#style-configuration).

|Field|Default at 96 DPI|Description|
|-|-|-|
|`width`|160|The default width of buttons, and of the box of inputs and comboboxes, excluding any label.|
|`gap`|4|The gap between widgets, and the thickness of `gui.divider`.|
|`margin`|6|The margin for text and icons within widgets, such as labels and menu items.|
|`labelGap`|12|The gap between a widget's label and its body.  See [Labels](Tiri-Widgets#labels).|
|`edgeWidth`|2|The border width that the standard themes give to buttons, inputs, comboboxes, checkboxes and sliders.|
|`cornerSize`|0.07|The corner radius that the standard themes give to the same widgets and to panels, as a fraction of a reference height `h`, applied to `sqrt(h * h)`.  For buttons, inputs, comboboxes and sliders, `h` is the height of the box or the thickness of the track, so the radius is the same at any width.  Multi-line inputs use the height of a single-line box, combobox drop-down lists use the height of a menu item, and panels use their header height; see [Panel](Tiri-Widgets#panel).  Not scaled.|
|`height`|1.2|The height of a single-line input or combobox box, as a multiple of the line spacing of its font.  Not scaled.|

`edgeWidth` and `cornerSize` are theme defaults only.  Each widget takes its border width from the `strokeWidth` of its theme set, such as `theme.button.bkgd.strokeWidth`, so that its content is inset by the border actually drawn.  A custom theme can therefore use other values without changing `gui.sizing`.

The standard themes express `cornerSize` as a percentage string in `cornerX` and `cornerY`, e.g. `'7%'`.  The widgets resolve it to pixels against their reference height, with `gui.cornerRadius(Value, h, h)`, so that long widgets do not get larger corners than short ones.  A plain number in a custom theme is a fixed radius in pixels.  A percentage given directly to a `VectorRectangle` is instead relative to the rectangle's diagonal.  Use [gui.cornerRadius()](#guicornerradius) to resolve either form for an area of known size.

### gui.layout

`import 'gui/layout'`

The `gui/layout` module is part of the `gui` package.  It implements the [label rules](Tiri-Widgets#labels) shared by the slider, combobox, input and toggle, and can be used by custom widgets that want labels that line up with them.  A widget's existing `gui` dependency covers the import.

|Function|Description|
|:-|:-|
|`gui.layout.checkLabel(Pos, Width, Align)`|Validates `labelPos`, `labelWidth` and `labelAlign` values, and raises an error for an invalid one.  `Width` may be `nil`.|
|`gui.layout.fitText(Text, String, MaxWidth, Prefix, Suffix)`|Sets the `string` of the `VectorText` `Text` to `Prefix .. String .. Suffix`, shortening `String` with an ellipsis until the text is no wider than `MaxWidth` pixels.  `String` is cut at UTF-8 character boundaries, and whitespace before the ellipsis is removed.  `Prefix` and `Suffix` are optional and never shortened.  Returns `true` if the text fits, or `false` if it does not fit even when `String` is reduced to the ellipsis, in which case the text is left as `Prefix…Suffix`.|
|`gui.layout.label(Target, Options)`|Creates a label in the `Target` viewport and returns a label table (see below).|
|`gui.layout.textMetrics(Text)`|Returns the line spacing and ascent, in pixels, of the font that a `VectorText` renders with.  Results are cached by face, style and size.|

The options of `gui.layout.label()` are:

|Option|Description|
|:-|:-|
|string|The label text.|
|pos|`left`, `right`, `top` or `bottom`.|
|align|`left`, `centre` or `right`.|
|width|An optional slot width for `left` and `right` labels, as for `labelWidth`.|
|style|A [text set](#theme-tables) merged over the `gui.fonts.widget` preset, normally the widget's `widget.text`.  The result is applied with `gui.fontStyle()`, so it may hold font definition keys only.|
|rotated|If `true`, the label runs down the widget.  The caller positions a rotated label itself, using the slot and metrics below.|

The returned table has these fields and functions:

|Member|Description|
|:-|:-|
|text|The label's `VectorText`.  Widgets expose it as `labelText`.|
|slot|The `VectorViewport` that holds the text.  A slot with an explicit side `width` clips its text horizontally.|
|stacked|`true` for `top` and `bottom` labels.|
|lineHeight, baseline|The line height of the label font, and the offset from the top of a line that centres the capitals in it.|
|breadth, length|The slot width of a side label, and the slot height of a stacked label.|
|size|The space that the label reserves, including `gui.sizing.widget.labelGap`: across the width for a side label, or down the height for a stacked label.|
|boxWidth, boxHeight|The label's own extent, excluding the gap and any explicit width.|
|reserve(Host)|Adds `size` to the `x`, `xOffset`, `y` or `yOffset` field of `Host`, according to the position.  Pass the result as the placement of the widget body.|
|expand(Width, Height)|Returns the default widget dimensions for a body of the given default size.  The label never shrinks the body.|
|place(Width, Height, BodyY, BodyHeight)|Positions the slot for a widget of the given size, aligns the text in it, and centres a side label's capitals on the body's vertical extent.  Call it after creating the body, and again from a `resizeEvent` on `slot` if the widget can be resized.|
|measure()|Recomputes the extents after the label text changes.|

```lua
import 'gui', 'gui/layout'

body = { x = 0, y = 0, xOffset = 0, yOffset = 0 }
label = gui.layout.label(viewport, { string = 'Volume:', pos = 'left', align = 'left', style = theme.window.text })
label.reserve(body)
bodyVP = viewport.new('VectorViewport', body)
label.place(viewport.width, viewport.height)
label.slot.resizeEvent = function(Viewport, Vector, X, Y, Width, Height)
   label.place(Width, Height)
end
```

### gui.pixel()

`pixels = gui.pixel(Value, Density)`

Converts a size string into a whole number of pixels.  Supported units are `px`, `in`, `mm`, `pt` and `dp`.

- `Value` is a non-negative number followed by an optional unit, e.g. `'16px'` or `'1.5pt'`.  Negative values and other malformed strings raise an exception.
- `Density` is the DPI used for the conversion and defaults to `gui.interface.dpi`.  Pass `96` to match the fixed 96 DPI that `VectorText` uses for font sizes.
- `px` values are device pixels and are not scaled.
- `in`, `mm` and `pt` are physical units, converted at `Density` pixels per inch (1in = 25.4mm = 72pt).
- `dp` values are density-independent pixels on a 160 DPI baseline, i.e. scaled by `Density / 160`.
- A value with no unit or an unrecognised unit is returned as a plain number.  Units are case-sensitive, so `'12PT'` returns `12`.
- The result is rounded to the nearest whole pixel.  `nil` or an empty string returns `0`.

```lua
gui.pixel('16px')       -- 16 at any density
gui.pixel('12pt')       -- 12 * dpi / 72, i.e. 16 at 96 DPI or 32 at 192 DPI
gui.pixel('1.5pt', 96)  -- 2
gui.pixel('24dp')       -- 24 * dpi / 160, i.e. 14 at 96 DPI or 24 at 160 DPI
```

### gui.cornerRadius()

`pixels = gui.cornerRadius(Value, Width, Height)`

Resolves a corner radius, as used by the `cornerX` and `cornerY` fields of themes and `VectorRectangle`, to pixels for an area of the given size.

- A number is a fixed radius in pixels and is returned unchanged.
- A percentage string such as `'7%'` is relative to the normalised diagonal of the area, `sqrt(Width² + Height²) / √2`.
- `nil` and other values return `0`.
- The result is not clamped.  `VectorRectangle` limits each radius to half of the width or height.

```lua
gui.cornerRadius('7%', 100, 26)  -- 5.1
gui.cornerRadius(4, 100, 26)     -- 4
```

## Fill Effects

A fill effect describes how a set of vectors is painted, and is written as a sequence of function calls, such as `fill(orange) emboss(87, 65) glow(yellow)`.  `fill()` chooses the paint, and each later call adds an effect.  Fill effects style icons and other SVG artwork.  They are accepted by `gui.applyFillEffect()`, `gui.registerFill()`, `gui.createIcon()`, and the `icon`, `iconHighlight` and `effect` entries of themes.

```lua
gui.createIcon(scene, 'items/help', 20, 'fill(pearl)')
gui.icon({ target=viewport, image='time/alarm', theme={ effect='fill(orange) sheen() emboss(elevation=40)' } })
```

### Grammar

- Parentheses are always required, including for calls without arguments, e.g. `emboss()`.  A bare name such as `pearl` raises an error that suggests `fill(pearl)`.
- `fill()` must be the first call and can appear only once.  If it is left out, `fill(default)` is used, so `emboss()` is a complete fill effect.
- Paint effects must come before filter effects (see [Effects](#effects)).  `fill(orange) sheen() emboss()` is valid, but `fill(orange) emboss() sheen()` raises an error.  Vector effects can appear anywhere after `fill()`, and each can appear only once.
- Arguments are separated by commas.  Positional arguments come before named arguments, which are written as `name=value`, e.g. `emboss(87, elevation=20)`.  A parameter cannot be set twice.
- An argument is a number (`12`, `-0.5`, `6.5e1`), a name, a hex colour (`#f80`, `#ff8800ff`) or a colour call such as `rgb(255 128 0)` or `oklch(0.8 0.1 90)`.
- Calls can be separated by whitespace or nothing at all: `fill(pearl)emboss()` is valid.
- Function and parameter names are case-sensitive.

A table passed in place of a spec is a custom fill with `first` and `last` RGB colours, and is equivalent to `fill(<table>)` without effects.

Errors name the spec and the zero-based character position at which it is invalid, e.g. `Effect "fill(orange) emboss(1,,2)": expected an argument at position 22.`

### fill()

|Form|Result|
|-|-|
|`fill(preset)`|The vertical gradient of a preset in `gui.fills`.|
|`fill(colour)`|A solid fill, where `colour` is a CSS colour name, a hex colour or a colour call.|
|`fill(colour, colour)`|A vertical gradient from the first colour to the second.|
|`fill(cmap:name)`|A vertical gradient of a predefined colour map, running from the start of the map at the top to its end at the bottom.  Valid names are `cmap:crest`, `cmap:flare`, `cmap:icefire`, `cmap:inferno`, `cmap:magma`, `cmap:mako`, `cmap:plasma`, `cmap:rocket` and `cmap:viridis`.  A colour map cannot be combined with a second colour, and cannot be used where an effect expects a colour, e.g. in `glow()`.  An unknown name raises an error.|

`gui.fills` contains the presets `carbon`, `yellow`, `orange`, `blue`, `ocean`, `green`, `red`, `indigo`, `rose`, `pink`, `grey` and `pearl`.  `default` is an alias for `carbon`.  Each preset is a table with `first` and `last` RGB colours.

Preset names take precedence over CSS colour names, so `fill(red)` is the `red` preset (an orange-red gradient).  Use `fill(#f00)` for solid red.  In the two-colour form, names are always colours.

### Effects

`gui.effects` holds the available effects.  There are three kinds:

- A **paint** effect draws an overlay over the fill, inside the shape.  The base fill and overlays are written as one layered fill, e.g. `url(#effect_orange);url(#effect_paint_h5f10af9f)`, so no filter is needed.  Strokes take one painter, so they receive only the base fill.
- A **vector** effect changes each vector after its fill has been assigned, e.g. by adding a stroke.  Vector changes are drawn before any filter, wherever the call is written.
- A **filter** effect is a stage in a `VectorFilter` that is set on the target viewport.  Each stage reads the output of the stage before it, so `emboss() glow(yellow)` glows the embossed result and `glow(yellow) emboss()` embosses the glow.

|Effect|Kind|Parameters|Description|
|-|-|-|-|
|`sheen()`|paint|`opacity`=0.4|A white gloss highlight over the upper half of the fill.|
|`wood()`|paint|`colour`=`#c39b6a`, `grain`=1, `contrast`=1, `knots`=0, `angle`=0, `seed`=1, `size`=0|Wood grain derived from `colour`, which defaults to oak.  The grain is drawn as tapering fibres that bend together, mostly darker than `colour` with a few highlights.  `grain` multiplies the density of the fibres (0.25 to 4), and `contrast` scales their shading (0 leaves the plain colour).  `knots` is the number of knots (0 to 6), which the fibres part around.  `angle` rotates the grain clockwise in degrees: 0 is vertical and 90 is horizontal.  `seed` selects a different plank; knots are placed from their own sequence, so adding them does not reshuffle the fibres.  The texture is scaled uniformly to cover the bounding box, so it keeps its shape on wide targets.  A `size` greater than 0 fixes the scale instead: the plank is drawn as a square of `size` units in the user space of the target, starting at its origin, and is reflected beyond its edges.  Targets of different sizes then share the same grain, e.g. `wood(#8a5630, angle=90, size=120)` for a row of buttons.  An opaque `colour` hides the base fill.|
|`metal()`|paint|`colour`=`#b8bcc2`, `brush`=1, `specks`=1, `sheen`=1, `seed`=1|Horizontally brushed metal tinted by `colour`, which defaults to steel; e.g. `metal(#d4af37)` for gold or `metal(#b87333)` for copper.  Each feature has a strength, where 0 removes it and 1 is the default: `sheen` is the bands of reflected light, `brush` the streaks left by brushing, and `specks` the pits and flecks.  Strengths change opacity only, so the streaks and specks keep their positions.  `seed` selects a different arrangement.  The texture is stretched to the bounding box.  An opaque `colour` hides the base fill.|
|`contour()`|paint|`gradient`=`default`, `multiplier`=1, `floor`=0, `spread`=`pad`|A `GradientContour` that follows the contours of each path, running from the first colour at the edge to the last colour at the deepest point.  `gradient` is a preset in `gui.fills` or a colour map such as `cmap:magma`; `default` is written as the preset that it aliases.  The ramp is normalised to the deepest point of the path, and `multiplier` (0.01 to 10) compresses it, so `contour(cmap:magma, 2)` reaches the end of the map halfway to the centre.  `floor` starts the edge part-way along the ramp and must be less than `multiplier`; out of range values are clamped.  `spread` is `pad` (hold the last colour), `repeat` or `reflect`, which cycle the ramp into bands when `multiplier` is greater than 1.  An opaque gradient hides the base fill.|
|`outline()`|vector|`colour`=`#000000`, `width`=0.015|Strokes each filled path in `colour`.  `width` is a fraction of the view box diagonal, so the stroke scales with the target.  A path that has its own stroke takes the colour and keeps its width.  The stroke is centred on the path, so half of its width covers the fill.|
|`emboss()`|filter|`azimuth`=218, `elevation`=23, `blur`=0.0292, `light`=`specular`, `constant`=0.87, `scale`=1.131, `exponent`=4, `k1`=1.81, `k2`=0.412, `k3`=0.552|Treats the alpha channel as a bump map.  The alpha is blurred, lit by a distant light at `azimuth` and `elevation` (in degrees), clipped to the artwork and mixed with the fill as `k1*light*fill + k2*light + k3*fill`.  `light` is `specular` or `diffuse`; `exponent` applies to specular light only.  `scale` is the bump height of a 24 pixel icon; the relief does not change with the size or display scale of the icon.|
|`glow()`|filter|`colour`=`#ffffff`, `radius`=0.04, `strength`=2|A soft glow in `colour`, drawn under the artwork.  `strength` multiplies the blurred alpha.|
|`shadow()`|filter|`colour`=`#000000`, `x`=0.03, `y`=0.04, `radius`=0.03, `opacity`=0.85|A drop shadow in `colour`, drawn under the artwork.  The alpha is blurred by `radius` and offset by `(x, y)`; negative offsets cast the shadow up or to the left.  The alpha of `colour` is multiplied by `opacity`.  The default `opacity` is tuned for the gamma-correct blending of native scenes, which lightens dark translucent pixels; under sRGB blending, such as in an SVG document, use about 0.5 for the same strength.  The shadow is cast by the output of the stages before it, so it normally comes last, e.g. `fill(pearl) emboss() shadow()`.|
|`halo()`|filter|`colour`=`#ffffff`, `radius`=0.06, `opacity`=0.9|A halo in `colour`, drawn under the artwork, that fades out over `radius` from its edge.  It is measured by a `ContourFX` distance field rather than a blur, so it keeps sharp corners and thin strokes and has full strength at the edge.  `opacity` sets the alpha at the edge.  `halo()`, `inset()` and `border()` measure the silhouette of the target, so effects before them, such as `emboss()`, cannot change their shape.|
|`inset()`|filter|`colour`=`#000000`, `depth`=0.05, `x`=0, `y`=0, `opacity`=0.6|An inset shadow in `colour` inside the edge of the artwork, fading out over `depth`.  The shadow is cast by the artwork offset by `(x, y)`, so an offset darkens the edges that face away from it, as with an inset `box-shadow` in CSS.  `opacity` sets the alpha at the edge.|
|`border()`|filter|`colour`=`#000000`, `width`=0.02|An outline in `colour` around the outside of the artwork, drawn under it, with a one-pixel anti-aliased outer edge.  Unlike `outline()`, it follows the silhouette of the target, so overlapping shapes share one outline.|

Parameters are listed in positional order.  Filter distances such as `blur`, `radius` and the `shadow()` offsets are fractions of the normalised diagonal of the bounding box, i.e. `sqrt(w² + h²) / sqrt(2)`, so a filter covers the same distance on both axes whatever the shape of the target.  Paint effect textures are drawn from `seed`, so a spec always draws the same texture.  Colour arguments are always colours: in `glow(yellow)`, `yellow` is CSS yellow, not the `yellow` fill preset.  Gradient arguments are always presets or colour maps: in `contour(yellow)`, `yellow` is the fill preset, and a plain colour such as `#ff0` raises an error.

Limitations:

- The filter region extends beyond the bounding box by the furthest reach of any filter effect, and by at least 10% of the normalised diagonal.  The reach of each effect is measured from the artwork, so an effect that spreads the output of an earlier one, such as `shadow(x=0.2) glow(radius=0.1)`, can be clipped.
- Filter effects do not change with toolbar or list highlighting.
- Vector effects are applied once to freshly loaded vectors.  To change the style, load new vectors and apply the new fill effect.

### Canonical form and sharing

Each spec is reduced to a canonical form in which every call has its full argument list in positional order, numbers are written with six significant digits, colours are written as `#rrggbbaa`, and the implicit `fill(default)` is written out.  Calls are written in the order fill, paint, vector, filter.  `emboss()`, `fill(default) emboss()` and `emboss( elevation = 23 )` therefore have the same canonical form, as do `glow(yellow)` and `glow(#ff0)`.

Definitions are registered once in the hosting scene and shared under names derived from the canonical form:

|Definition|Name|Shared by|
|-|-|-|
|Fill gradient|`effect_<fill key>`, e.g. `effect_pearl`|Every fill effect with the same fill, whatever its effects.|
|Overlay|`effect_paint_<hash>`|Every fill effect using the same paint call, whatever its fill or position.|
|Filter|`effect_filter_<hash>`|Every fill effect with the same filter calls in the same order, whatever its fill.|
|Icon pattern|`<key>/<path>`, e.g. `pearl/items/help`|Every `gui.createIcon()` icon with the same fill effect and path.|

A preset fill uses the preset name as its fill key.  Other fill keys, and the hashes, are `h` followed by eight hex digits computed from the canonical form.  A custom table fill uses `theme_<hash>` of its colours.  The full key is the fill key, followed by `_<paint hash>`, `_<vector hash>` and `_<filter hash>` for each kind of effect present, e.g. `carbon_h606802c1` for `emboss()`.

### Adding effects

An effect is a table in `gui.effects` with a `kind`, a `params` array, and a `build` or `apply` function:

```lua
gui.effects.tint = {
   kind   = 'paint',
   params = array<table> {
      { name='colour', type='colour', default='#ff000080' }
   },
   build = function(Ctx:table!, Args:table!):str
      gui.simpleGradient(Ctx.scene, Ctx.id, { first=Args.colour, last=Args.colour }, 0, 0, 0, 1, 'boundingbox')
      return f'url(#{Ctx.id})'
   end
}
```

- `kind` is `paint`, `vector` or `filter`.
- Each parameter has a `name`, a `type` of `num`, `colour`, `enum` or `gradient`, and an optional `default`.  An `enum` parameter lists its accepted names in a `values` string array.  A `gradient` parameter accepts a preset in `gui.fills` or a `cmap:` colour map.  A parameter without a default must be given in every call.
- The builder receives the arguments keyed by parameter name, with defaults filled in.  Numbers are rounded to their canonical value, and colours are RGB tables.  A gradient is the preset's `{ first, last }` table or `{ colourMap = 'cmap:name' }`, either of which can be passed to `gui.simpleGradient()`.
- `Ctx` holds `scene` (where definitions are registered), `viewport` (the target), `fill` (the resolved fill, `{ key, config }`) and `base` (the painter of the base fill, without overlays).
- A `paint` effect has `build(Ctx, Args)`.  It receives `Ctx.id`, must register a paint server under that name in `Ctx.scene`, and returns its painter, e.g. `url(#<id>)`.  If no definition named `Ctx.id` exists afterwards, an error is raised, because the vector parser would otherwise drop the layer silently.
- A `filter` effect has `build(Ctx, Args)`.  It receives `Ctx.filter`, the `VectorFilter` shared by the whole chain, and `Ctx.input`, the effect that its stage reads (`nil` for the source graphic).  It adds its effects to `Ctx.filter` and returns the effect that the next stage reads.  The filter uses bounding box primitive units scaled by the normalised diagonal (`VFA_NONE`).
- A `filter` effect that draws beyond the bounding box must also have `extent(Args)`, returning its furthest reach as a fraction of the normalised diagonal, so that the filter region and the padding of `gui.createIcon()` can contain it.  A blur of radius `r` reaches `2r`.
- A `vector` effect has `apply(Ctx, Args, Vector)` in place of `build()`.  It is called for every vector under the target after its fill is assigned.

Paint and filter builders run only when their definition is not yet registered in the scene, so they must not change the target's vectors.

### gui.parseFill()

`spec = gui.parseFill(FillEffect)`

Parses a fill effect and returns its canonical form and keys.  An invalid spec raises an exception.  This is useful for validating a spec before use, and for building definition names.

|Field|Description|
|-|-|
|`canonical`|The canonical form of the spec, e.g. `fill(carbon) emboss(218,23,0.0292,specular,0.87,1.131,4,1.81,0.412,0.552)`.|
|`key`|The full key, used in pattern names.|
|`fill`|`{ key, config }`.  `config` is the preset or custom table, `{ first, last }` for two colours, `{ colour }` holding the `#rrggbbaa` colour of a solid fill, or `{ colourMap }` for a colour map.|
|`paints`|An array of `{ name, def, args, key }` for each paint effect, in order.|
|`vectors`|An array of `{ name, def, args }` for each vector effect, in order.|
|`effects`|An array of `{ name, def, args }` for each filter effect, in order.|
|`extent`|The margin of the filter region on each side, as a fraction of the normalised diagonal: the furthest `extent()` of the filter effects, and at least 0.1.|
|`paintKey`, `vectorKey`, `effectKey`|The hash of each kind of call, or `nil` if there are none.|

Results for string specs are memoised by the string, so the same table is returned for each call.  Do not modify it.  Tables are not memoised.

### gui.applyFillEffect()

`handle = gui.applyFillEffect(FillEffect, Viewport, ID)`

Applies a fill effect to the vectors that are already loaded into `Viewport`, such as the content of an SVG file.  Siblings of `Viewport` are not affected.

- `FillEffect` is a spec, such as `fill(pearl) emboss()`, or a custom fill table.  An invalid spec raises an exception.
- Every vector under `Viewport` whose fill is not `none` receives the fill and paint effects.  Vectors that have a stroke receive the base fill as their stroke.  Vector effects are then applied to each vector.
- If the fill effect has filter effects, `Viewport.filter` is set to its filter.  Otherwise any filter on `Viewport` is cleared, so that reapplying a fill effect without filters removes the filters of the previous one.
- `ID` names the fill gradient and defaults to `effect_<fill key>`.  A solid `fill(colour)` registers no gradient, and `ID` is not used.

Definitions are registered in the hosting scene, which is the `hostScene` of the scene that contains `Viewport` if one is set, and otherwise that scene itself.  They are shared by every caller that uses them and are never removed automatically.

The returned handle lists, in `handle.defs`, the definitions that this call registered.  `handle.free()` removes them, which is useful for privately controlled effects that change often.  A definition that already existed is reused and not listed, because it belongs to the call that registered it.  Vectors that use a freed definition must be given a new fill effect, or be freed, before the next draw.

```lua
svg = obj.new('svg', { target=viewport, path='icons:items/help.svg' })
gui.applyFillEffect('fill(pearl) emboss()', viewport)
```

Use `gui.createIcon()` instead when the same icon is drawn repeatedly, as it caches the styled icon as a pattern.  A filter on a live viewport runs on every redraw, whereas a pattern renders it once.

### gui.registerFill()

`handle = gui.registerFill(Scene, FillEffect, ID)`

Registers a fill effect in a scene without applying it to any vectors, so that it can be used as the fill of vectors created later, or in a widget theme.

- `FillEffect` is a spec, such as `fill(pearl) wood()`, or a custom fill table.  An invalid spec raises an exception.  Vector effects such as `outline()` modify existing vectors, so they raise an exception here.
- `ID` names the fill gradient, as for `gui.applyFillEffect()`.

The handle has the same `defs` list and `free()` method as the handle of `gui.applyFillEffect()`, and these painters:

|Field|Description|
|:-|:-|
|`fill`|The base fill with the paint effects layered over it, e.g. `url(#effect_pearl);url(#effect_paint_h5f10af9f)`.  Use it as a vector's `fill`.|
|`base`|The base fill alone.  Strokes take one painter, so use it for a matching `stroke`.|
|`filter`|The filter of the filter effects, e.g. `url(#effect_filter_h3a1c2e07)`, for a vector's `filter` field.  `nil` if there are no filter effects.|

Definitions are registered in the `hostScene` of `Scene` if one is set, and otherwise in `Scene` itself.  They are shared with `gui.applyFillEffect()`, so equal specs reuse the same definitions.

```lua
wood = gui.registerFill(window.scene, 'wood(#8a5630, angle=90, size=120)')
gui.button({
   target = viewport, label = 'Roll',
   theme  = { bkgd = { fill = wood.fill }, highlight = { fill = wood.fill } }
})
```

### gui.createIcon()

`info = gui.createIcon(Scene, Path, Size, FillEffect, Name)`

Builds an icon pattern from an SVG resource, styled with `FillEffect`, and registers it in `Scene`.

- `Path` is an icon path relative to the `icons:` volume, without the `.svg` extension, e.g. `items/help`.  A path that starts with `icons:` is used as-is.
- `Size` is the icon size in pixels and defaults to `16`.
- `FillEffect` is required, and is a spec or a custom fill table.  An invalid spec raises an exception.
- `Name` defaults to `<key>/<path>` in lower case, where `key` is the full key from `gui.parseFill()`, e.g. `pearl/items/help` for `fill(pearl)`.  Equal specs therefore share a pattern.
- The pattern is registered in the outermost host of `Scene`, following `hostScene` links, so that patterns made for pop-up scenes are shared with their host.
- If a definition named `Name` already exists, it is reused.
- If the SVG cannot be loaded, an exception is raised and no pattern is registered.

The result is a table of `name`, `theme` (the fill effect), `size`, `path` (the resolved resource path, e.g. `icons:items/help.svg`), `fill` and `margin`.

A pattern cannot paint outside of the vector that uses it, so the icon is drawn inside a padded tile that leaves room for effects such as `emboss()` and `glow()` to extend beyond the artwork.  `margin` is the padding on each side, in pixels: `Size` multiplied by the `extent` of the fill effect (at least 10%), rounded up.  If an existing pattern is reused at a different size, the margin is scaled to that size.  A pattern that was not built by `gui.createIcon()` has a margin of `0`.

Use `fill` as the fill of a vector, and enlarge the painted area by `margin` on each side.  The artwork then occupies the box at `(x, y)` with a size of `Size`, which remains the box to use for layout and hit testing:

```lua
icon = gui.createIcon(scene, 'items/help', 20, 'fill(pearl)')
viewport.new('VectorRectangle', {
   x = x - icon.margin, y = y - icon.margin,
   width = 20 + (icon.margin * 2), height = 20 + (icon.margin * 2), fill = icon.fill
})
```

Using the fill in a `VectorRectangle` is akin to a cached bitmap and is fast to draw.  Using it in a `VectorViewport` renders the icon live, which gives higher quality under transforms.

### gui.rgbToIconTheme()

`spec = gui.rgbToIconTheme(Value)`

Returns `fill(pearl)` if the brightness of the colour is greater than `0.5`, otherwise `fill(carbon)`.  `Value` is an RGB table or a colour string.  Widgets use this to choose icons that match the colour of their text, e.g. `gui.rgbToIconTheme(theme.button.text.fill)`.

## Vector Helpers

### gui.forVector()

`gui.forVector(Vector, Function)`

Walks a vector tree depth-first, visiting `Vector`, its children, then its siblings and their children.  `Function` is called with each vector as its only argument:

```lua
gui.forVector(viewport.child, function(Vector)
   print(Vector.class.className)
end)
```

### gui.applyFill()

`gui.applyFill(Vector, Fill)`

Applies `Fill` to `Vector`, its siblings and all of their descendants.  The fill of each vector is replaced unless it is `none`, and any existing stroke is also set to `Fill`.

### gui.simpleGradient()

`gradient = gui.simpleGradient(Scene, Name, Colours, X1, Y1, X2, Y2, Units, IgnoreClashes)`

Creates a `GradientLinear` object, registers it in `Scene` under `Name` and returns it.  The gradient can then be referenced as `url(#Name)`.

- `Colours` is an array of at least two RGB tables, a table with `first` and `last` RGB fields such as an entry of `gui.fills`, or `{ colourMap = 'cmap:magma' }` for a colour map.
- Stops are spaced evenly unless a colour includes an `offset`.  Because RGB tables are immutable, set `offset` through the `KV` argument of `gui.srgb()` or `gui.nrgb()`.  Plain `{ r, g, b, a, offset }` tables are also accepted.
- `X1`, `Y1`, `X2` and `Y2` are required and define the gradient vector.
- `Units` defaults to `boundingbox`.
- If `Name` is already registered, an `ERR_ResourceExists` exception is raised.  If `IgnoreClashes` is `true`, `nil` is returned instead.

```lua
gui.simpleGradient(scene, 'accent_fill', {
   gui.colour('oklch(0.653 0.135 242.687)'),
   gui.colour('oklch(0.631 0.194 29.442)')
}, 0, 0, 1, 0)
```

### gui.separator()

`thickness, line = gui.separator(Viewport, Orientation, Pos, MarginA, MarginB)`

Draws a horizontal or vertical separator line in `Viewport`, styled by `window.stroke` of the viewport's theme.

- `Orientation` is `H` for horizontal or `V` for vertical.  Only the first character is checked, case-insensitively, and any value other than `H` is treated as vertical.
- `Pos` is the vertical coordinate of a horizontal line, or the horizontal coordinate of a vertical line.  A negative number, including negative zero, is an offset from the far edge.
- `MarginA` and `MarginB` are optional insets from either end of the line.
- `Pos`, `MarginA` and `MarginB` may be numbers or proportional values such as `'100%'`.
- The first result is the thickness of the line, which is the `strokeWidth` of `window.stroke`.  The second is the `VectorRectangle` that draws the line.  The line does not follow theme changes by itself; keep this reference to recolour it, e.g. from a widget's `applyTheme()`.

```lua
y += gui.separator(window.viewport, 'H', y)
```
