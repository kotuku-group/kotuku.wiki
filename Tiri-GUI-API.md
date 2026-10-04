The GUI API provides shared helpers, theme state, sizing defaults and colour utilities that sit underneath the widget modules in the indexed `gui/*` packages.

Load it with:

```lua
import 'gui'
```

This page documents the current public surface of the `gui` package as of 2026-10-02.

## Table of Contents

<!-- toc -->

[Overview](#overview)

&nbsp;&nbsp;&nbsp;&nbsp;[Style configuration](#style-configuration)

[Colour Types](#colour-types)

&nbsp;&nbsp;&nbsp;&nbsp;[RGB colours](#rgb-colours) | [HSV colours](#hsv-colours) | [Parsing colour strings](#parsing-colour-strings)

[Theme And Style State](#theme-and-style-state)

&nbsp;&nbsp;&nbsp;&nbsp;[Palettes](#palettes) | [Themes](#themes) | [Accessors](#accessors) | [gui.getTheme()](#guigettheme) | [gui.setTheme()](#guisettheme) | [gui.configureScene()](#guiconfigurescene)

[Fonts, Icons And Sizing](#fonts-icons-and-sizing)

&nbsp;&nbsp;&nbsp;&nbsp;[Fonts](#fonts) | [gui.getFontHeight()](#guigetfontheight) | [gui.fontList](#guifontlist) | [gui.rgbToIconTheme()](#guirgbtoicontheme) | [Icon themes](#icon-themes) | [Sizing](#sizing) | [Interface](#interface) | [gui.pixel()](#guipixel)

[Scene And Vector Helpers](#scene-and-vector-helpers)

&nbsp;&nbsp;&nbsp;&nbsp;[gui.forVector()](#guiforvector) | [gui.applyFill()](#guiapplyfill) | [gui.simpleGradient()](#guisimplegradient) | [gui.createIcon()](#guicreateicon) | [gui.separator()](#guiseparator)

<!-- /toc -->

## Overview

When imported, `gui` initialises these publicly accessible fields:

|Field|Description|
|-|-|
|`theme`|The name of the global default theme, read from `user:config/style.cfg` when available.  Defaults to `light`.|
|`themes`|All loaded theme tables, keyed by name.  `light` and `dark` are always present.|
|`style`|The default theme table, initialised from `gui.themes[gui.theme]` at import time.  Prefer `gui.getTheme()` for the active theme.|
|`palettes`|All available palette families, keyed by name.|
|`palette`|The selected palette family table, e.g. `gui.palettes.ocean`.  Use `gui.palette.light` or `gui.palette.dark` to read a variant.|
|`paletteTheme`|Either `light` or `dark`, as read from the style configuration.|
|`fonts`|Shared font presets used by the GUI modules.|
|`fontList`|A lazily evaluated table of installed fonts.  See [gui.fontList](#guifontlist).|
|`iconThemes`|Named presets for styling icons.|
|`sizing`|Sizing recommendations for the layout of widgets and pages.|
|`interface`|Base interface settings such as DPI, default font size and icon size.|
|`configureScene`|A hook called by new windows.  See [gui.configureScene()](#guiconfigurescene).|
|`mtRGB`, `mtHSV`|The metatables used by RGB and HSV colour tables.|

### Style configuration

On import, the `[Style]` group of `user:config/style.cfg` is read for the `Theme`, `Palette` and `PaletteTheme` keys.  If the file does not exist, it is created with the defaults `Theme = light`, `Palette = ocean` and `PaletteTheme = light`.  An unrecognised palette name is ignored and `ocean` is retained.

## Colour Types

The API provides immutable colour tables that are backed by metatable functionality.  Assigning a field of an RGB or HSV table raises an exception.  Two colour tables of the same type compare equal with `is` when all of their channels are equal.

### RGB colours

Create RGB values in the sRGB colourspace with either:

```lua
rgb = gui.srgb(255, 128, 64, 255)
rgb = gui.nrgb(1.0, 0.5, 0.25, 1.0)
```

- `gui.srgb(R, G, B, A, KV)` accepts 8-bit channel values and stores them internally as normalised `0..1` values.  Missing channels default to `0`, except `A` which defaults to `255`.
- `gui.nrgb(R, G, B, A, KV)` accepts normalised channel values directly.  `R`, `G` and `B` are required and `A` defaults to `1`.
- `KV` is an optional table that is merged into the returned table before the metatable is applied.  This is the only way to attach extra fields such as a gradient stop `offset`.
- The channel values are readable as `rgb.r`, `rgb.g`, `rgb.b` and `rgb.a`.
- `tostring(rgb)` returns an SVG/CSS-style string such as `rgb(255 128 64)`, or `rgb(255 128 64 / 0.5)` when alpha is less than `1`.

Available methods:

- `rgb.interpolate(New, Ratio)` returns a new RGB colour between `rgb` and `New`.  `Ratio` defaults to `0.5`.
- `rgb.toHSV()` converts to an HSV colour table.
- `rgb.brightness()` returns the maximum RGB channel value, equivalent to the `V` component in HSV.
- `rgb.withAlpha(Alpha)` returns a copy with alpha multiplied by `Alpha`.
- `rgb.linearise()` converts to linear sRGB and returns a plain `{ r, g, b, a }` table.
- `rgb.toHSL()` returns a plain `{ h, s, l }` table.  `h` is in degrees `[0, 360)`; `s` and `l` are in `0..1`.  Alpha is not included.
- `rgb.luminance()` returns WCAG relative luminance in the range `0..1`.
- `rgb.toDisplayP3()` returns a plain Display P3 `{ r, g, b }` table.  Alpha is not included.
- `rgb.toOKLab()` returns a plain `{ okl, oka, okb, a }` table.
- `rgb.toOKLCH()` returns `{ okl, okc, okh, a }` and formats as `oklch(...)` when converted to string.

Only the `interpolate()`, `toHSV()` and `withAlpha()` results are colour tables with methods; the other conversions return plain data tables.

Note: The sRGB colour values are unclamped in order to support extended colourspaces like Display P3.  Clients are expected to clamp values to the 0 - 1.0 range when strict sRGB values are required.  Colours parsed by `gui.strToRGB()` are the exception, as their RGB channels are clamped.

### HSV colours

Create HSV values with:

```lua
hsv = gui.hsv(210, 0.5, 0.75, 1.0)
```

- `gui.hsv(H, S, V, A)` creates an immutable HSV table.  `H` is in degrees; `S`, `V` and `A` are normalised.  Missing values default to `0`, except `A` which defaults to `1`.
- The channel values are readable as `hsv.h`, `hsv.s`, `hsv.v` and `hsv.a`.
- `tostring(hsv)` returns a string such as `hsv(210 0.5 0.75)`, or `hsv(210 0.5 0.75 / 0.5)` when alpha is less than `1`.

Available methods:

- `hsv.interpolate(New, Ratio)` returns a new HSV colour between `hsv` and `New`.  `Ratio` defaults to `0.5`.
- `hsv.toRGB()` converts to an RGB colour table.

### Parsing colour strings

`gui.strToRGB(Value)` parses a CSS colour string using the vector painter parser and returns an `RGB` table.  The `r`, `g` and `b` channels are clamped to `0..1`.  An exception is raised if `Value` cannot be parsed.

```lua
gui.strToRGB('#336699')
gui.strToRGB('rgb(51 102 153 / 0.5)')
gui.strToRGB('oklch(0.653 0.135 242.687)')
```

## Theme And Style State

Themes are layered on top of named palettes.

### Palettes

`gui.palettes` contains named palette families: `ocean`, `orangeApples`, `greenland`, `sunrise` and `candyfloss`.

Each palette family is required to define `light` and `dark` variants of the palette.

Each light or dark palette entry must contain a `type` field set to `light` or `dark`, and these CSS colour fields:

|Field|Description|
|-|-|
|`bkgd`|The standard background colour for large amounts of text (documents & code).  In a light theme it should be near-white.|
|`inverse`|The inverse light value of `bkgd` (or must contrast significantly). Useful for heavy contrast against bkgd, e.g. stroking menu borders.|
|`prime`|Prime (primary) should have a strong chroma and is used for drawing attention, like for highlighting and selection.|
|`contrast`|Complements `prime` and should be of a strongly contrasting hue.|
|`neutral`|Default background colour for undefined areas (e.g. window background).|
|`mid`|Separates an area from `bkgd` without drawing attention.  E.g. scrollbar and slider tracks.  May be `none`.|
|`text`|Default colour for text drawn over `bkgd`.|
|`altText`|The default colour for text drawn over 'prime' when highlighted or selected.  Can be same as 'text'|

These palette values are used to build the actual theme tables.  The `light` theme always uses `gui.palette.light` and the `dark` theme always uses `gui.palette.dark`.  Themes are built once at import time, so replacing `gui.palette` afterwards does not change them.

### Themes

`gui.themes.light` and `gui.themes.dark` are the built-in themes.  Each contains a `palette` field referencing the palette variant it was built from, and the following sections used by the widget modules:

|Section|Fields|
|-|-|
|`page`|`bkgd`, `stroke`, `strokeFocus`, `text`, `icon`, `iconHighlight`, `textHighlight`, `textHighlightBkgd`, `textSelect`, `textSelectBkgd`|
|`widget`|`text`, `bkgd`, `stroke`, `strokeFocus`|
|`input`|`text`, `bkgd`, `stroke`, `strokeFocus`|
|`window`|`bkgd`, `icon`, `text`, `stroke`|
|`button`|`bkgd`, `highlight`|
|`menubar`|`bkgd`, `text`, `highlight`|
|`menu`|`bkgd`, `stroke`, `highlight`, `text`, `icon`|
|`dropdown`|`bkgd`, `stroke`, `icon`, `iconHighlight`, `text`, `textHighlight`|
|`slider`|`bkgd`, `fore`, `foreStroke`, `foreHighlight`, `foreStrokeFocus`, `highlight`, `stroke`, `strokeFocus`|
|`toolbar`|`bkgd`, `groupStroke`, `icon`, `iconHighlight`|
|`desktop`|`bkgd`|

All colour fields are fill strings, so plain colours, gradients and pattern references are permitted.  The `icon` and `iconHighlight` fields are icon theme names from `gui.iconThemes`, such as `carbon` or `pearl`, and are suitable for passing to `gui.createIcon()`.

### Accessors

### gui.getTheme()

`gui.getTheme(Object)`

Returns the active theme table.  Themes are tracked at the `VectorScene` level, so the theme returned depends on the type of `Object` supplied:

- If `Object` is a `VectorViewport`, the nearest parent scene is used.
- If `Object` is a `VectorScene`, that scene is used directly.
- If `Object` is `nil`, the current global default theme is returned.
- Any other object class raises an exception.

If the scene has no theme assigned, it is assigned the global default theme (`gui.theme`) on first access.

Note: To get the theme for a window, access its `theme` field directly, which is set at window creation time.

### gui.setTheme()

`gui.setTheme(Object, Theme)`

Sets the active theme and returns the resolved theme table.  `Theme` is a theme name and is required.

- Passing `nil` for `Object` changes the global default theme (`gui.theme`).
- Passing a viewport or scene applies the theme to that scene state only.
- If `Theme` is not already loaded, `gui.setTheme()` executes `config:themes/<Theme>.tiri`.  The script must register its theme table in `gui.themes[Theme]`, normally by copying `light` or `dark` and overriding values.
- If the custom theme cannot be found, the theme falls back to `light`.

### gui.configureScene()

`gui.configureScene(Window, Scene)`

Called by each new `window` after its scene is created and its theme is applied.  The default implementation does nothing.  A custom theme can replace this function to add definitions, such as images and patterns for fills, to every window scene.

## Fonts, Icons And Sizing

### Fonts

`gui.fonts` provides shared font presets for common GUI roles: `default`, `window`, `button`, `filesys`, `icon`, `menu`, `page`, `titlebar`, `small`, `large`, `input`, `widget`, `label`.  Each preset can define the following field values:

|Field|Description|
|-|-|
|`face`|The font family name.  Multiple families separated by commas is permitted.|
|`style`|The font style, e.g. `Medium`, `Italic`, `Bold`, `Bold Italic`.  Defaults to `Regular`.|
|`size`|The font size in pixels.  May also be a percentage string such as `'130%'`, which is scaled against `gui.interface.fontSize`.|

Percentage sizes are converted to whole pixel numbers when `gui` is imported.  Other sizes are kept as declared, so some presets hold numeric strings such as `'12'`; use `tonumber()` when reading `size`.

### gui.getFontHeight()

`gui.getFontHeight(Font)`

For a given preset from `gui.fonts`, returns the font's recommended line spacing and height in pixels.  The metrics are read for the `Regular` style of `face` and cached in the preset's `spacing` and `height` fields.

```lua
line_spacing, height = gui.getFontHeight(gui.fonts.window)
```

### gui.fontList

`gui.fontList` is a thunk that resolves to a table of installed fonts, built from `fonts:fonts.cfg` and `fonts:options.cfg`.  It is evaluated on first use and the result is cached.

The table is keyed by font name.  Each entry contains:

|Field|Description|
|-|-|
|`name`|The font name.|
|`alias`|The name of the font that this font is an alias for, if any.|
|`styles`|An array of style names.  Defaults to `Regular` only.|
|`sizes`|An array of fixed point sizes, present only for fonts that declare them.|
|`hidden`|`true` if the font should be hidden from font selection lists.|
|`scalable`|`true` if the font is scalable.|

### gui.rgbToIconTheme()

`gui.rgbToIconTheme(Value)`

Returns `pearl` if the brightness of the colour supplied is greater than `0.5`, otherwise `carbon`.  Use it to choose an icon theme that contrasts with a background colour.  `Value` may be an RGB table or a string that `gui.strToRGB()` can parse.

### Icon themes

`gui.iconThemes` contains named icon presets: `default`, `carbon`, `yellow`, `orange`, `blue`, `ocean`, `green`, `red`, `indigo`, `rose`, `pink`, `grey` and `pearl`.

Each preset is a table with `first` and `last` RGB colours that define the vertical gradient applied to icons.  A preset may also define an RGB `stroke` that is applied to icon paths that have no stroke of their own.  Custom presets passed to `gui.createIcon()` use the same structure.

### Sizing

The `gui.sizing` table currently exposes:

```lua
gui.sizing = {
   widget = {
      width       = 160, -- Minimum recommended width for buttons, comboboxes, etc.
      gap         = 6, -- Pixel gap between widgets in a layout
      margin      = 6, -- Margins applicable to inner text and icons within widgets
      strokeWidth = 2  -- Standard width of strokes used for widget borders
   },
   page = {
      strokeWidth = 2
   }
}
```

These are shared defaults used by the widget modules and by helper functions such as `gui.separator()`.

### Interface

The `gui.interface` table currently exposes:

```lua
gui.interface = {
   dpi       = 160,       -- DPI used by gui.pixel() for physical units
   fontSize  = 12,        -- Base font size for percentage sizes in gui.fonts
   iconTheme = 'Default', -- Named folder to load the icons from
   iconSize  = 20         -- Recommended default size for icons (px)
}
```

### gui.pixel()

`gui.pixel(Value)`

Converts a size string into pixels. Supported units are: `px`, `in`, `mm`, `pt`, `dp`

- `Value` must be a non-negative whole number followed by an optional unit, e.g. `'16px'`.  Decimal or negative values raise an exception.
- `in`, `mm` and `pt` are converted using `gui.interface.dpi`.
- `dp` values are scaled by `gui.interface.dpi / 160`, so they equal `px` values at the default DPI.
- A value with no unit or an unrecognised unit is returned as a plain number.  Units are case sensitive.
- `nil` returns `0`.

Examples:

```lua
gui.pixel('16px')  -- 16
gui.pixel('12pt')  -- 12 * dpi / 72, i.e. 26.67 at the default 160 DPI
gui.pixel('24dp')  -- density-independent pixels at 160 DPI baseline
```

## Scene And Vector Helpers

### gui.forVector()

`gui.forVector(Vector, Function)`

Walks a vector tree depth-first, visiting the supplied vector, then its children and siblings. `Function` is called with each vector as its only argument:

```lua
gui.forVector(viewport, function(Vector)
   print(Vector)
end)
```

### gui.applyFill()

`gui.applyFill(Vector, Fill)`

Recursively applies `Fill` to the supplied vector, its children and its siblings where the existing fill is not `none`. If a vector has a stroke, the stroke is also updated to match.

### gui.simpleGradient()

`gradient = gui.simpleGradient(Scene, Name, Colours, X1, Y1, X2, Y2, Units, IgnoreClashes)`

Creates a `GradientLinear` object and registers it in `Scene` under `Name`.  The new gradient object is returned.

- `Colours` is either an array of at least two RGB tables, or a table with `first` and `last` RGB fields such as an entry from `gui.iconThemes`.
- Stops are spaced evenly unless an item includes an explicit `offset`.  Because RGB tables are immutable, set `offset` through the `KV` argument of `gui.srgb()` or `gui.nrgb()`.
- `X1`, `Y1`, `X2` and `Y2` are required and define the gradient vector.
- `Units` defaults to `boundingbox`.
- If a definition with `Name` already exists, an `ERR_ResourceExists` exception is raised.  If `IgnoreClashes` is true, the function returns `nil` instead.

The result can be used as `url(#Name)`.

Example:

```lua
gui.simpleGradient(scene, 'accent_fill', {
   gui.strToRGB('oklch(0.653 0.135 242.687)'),
   gui.strToRGB('oklch(0.631 0.194 29.442)')
}, 0, 0, 1, 0)
```

### gui.createIcon()

`Info = gui.createIcon(Scene, Path, Size, Theme, Name)`

Builds an icon pattern from an SVG resource and registers it in `Scene`.  If a definition named `Name` is already registered, the existing pattern is reused.

- `Path` is an icon path relative to the `icons:` volume, without the `.svg` extension, unless it already starts with `icons:`.
- `Size` defaults to `16`.
- `Theme` is required and may be either a preset name from `gui.iconThemes` or a custom table with the same structure.  An unrecognised name raises an exception.
- `Name` defaults to the icon path, or to a lower-case `theme/path` name when an icon theme name is used, e.g. `pearl/items/help`.

The returned table contains: `name`, `theme`, `size`, `path`, `fill`.  The `path` value is the resolved resource path, e.g. `icons:items/help.svg`.

Use `fill` as the vector fill reference:

```lua
icon = gui.createIcon(scene, 'items/help', 20, 'pearl')
viewport.new('VectorRectangle', { width=20, height=20, fill=icon.fill })
```

Using the fill in a `VectorRectangle` is akin to a cached bitmap and is fast to draw.  Applying it to a `VectorViewport` renders the icon live, which gives higher quality under transforms.

### gui.separator()

`Thickness = gui.separator(Viewport, Orientation, Pos, MarginA, MarginB)`

Draws a horizontal or vertical separator line in `Viewport` using the `window.stroke` colour of the viewport's theme.

- Set `Orientation` to `H` (horizontal) or `V` (vertical).  Only the first character is checked, case-insensitively, and any value other than `H` is treated as vertical.
- `Pos` is the vertical coordinate of a horizontal line, or the horizontal coordinate of a vertical line.  Providing a negative position, including negative zero, is treated as an offset from the far edge.
- `MarginA` and `MarginB` are optional offsets for either side of the separator.
- `Pos`, `MarginA` and `MarginB` may be numeric values or proportional values such as `100%`.
- The return value is the thickness of the separator, taken from `gui.sizing.widget.strokeWidth`.
