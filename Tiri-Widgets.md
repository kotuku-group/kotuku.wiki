Tiri's widgets are installed as indexed `gui/*` packages and are a standard feature of Kōtuku.  They are built on the [GUI API](Tiri-GUI-API), which provides the themes, fonts and fill effects that the widgets use.

This page documents the widget packages as of 2026-10-24.

## Using Widgets

To use a widget, `import` its package.  Each package adds a constructor to the `gui` namespace, named after the widget, e.g. `gui.toolbar()`.  Dialogs are added to `gui.dialog` instead, e.g. `gui.dialog.file()`.

```lua
import 'gui/window', 'gui/toolbar'

win = gui.window({ title = 'Example', insideWidth = 400, insideHeight = 300 })

toolbar = gui.toolbar({
   target      = win.clientViewport(),
   x           = 0,
   y           = 0,
   xOffset     = 0,
   createItems = function(Bar)
      Bar.addGroup(1, 'Clipboard', 3)
      Bar.addItem(2, 'Cut', 'Cut', 'tools/cut', itemCallback)
      Bar.addItem(3, 'Copy', 'Copy', 'tools/copy', itemCallback)
      Bar.addItem(4, 'Paste', 'Paste', 'tools/paste', itemCallback)
   end
})

win.show(true)
```

Each constructor takes a single table of options and returns a table that represents the widget.  Keep a reference to the returned table for as long as the widget is needed.  Some widgets, including windows, icons, panels, sliders and tooltips, are removed when their table is garbage collected.

The source code of each package is the definitive reference for state that isn't documented here.  It is installed in its original form, with comments where needed.

### Placement

Most widgets are created inside a `target` viewport and accept the same placement options:

|Option|Description|
|:-|:-|
|x, y|The top-left position of the widget.  Defaults to `0` when neither the position nor the matching offset is given.|
|xOffset, yOffset|Distance from the right or bottom edge of the target.  Used alone, an offset anchors the widget to that edge; combined with `x` or `y`, it stretches the widget between both edges.|
|width, height|The size of the widget.  Defaults are given in each widget's section.|

Default widths are taken from `gui.sizing.widget.width`, and default heights are derived from the widget's font so that they scale with the display density.  See [Sizing](Tiri-GUI-API#sizing).

### Labels

The combobox, input, slider and toggle can carry a label, and share these options for it:

|Option|Description|
|:-|:-|
|label|The label text.|
|labelPos|`left`, `right`, `top` or `bottom`.  Defaults to `left`, except for the toggle, which defaults to `right`.|
|labelWidth|The width in pixels of the slot that holds a `left` or `right` label.  Defaults to the width of the label text.  `top` and `bottom` labels ignore it.|
|labelAlign|The horizontal alignment of the label within its slot: `left` (the default), `centre` or `right`.|

The same rules apply to each of these widgets:

* An explicit or stretched `width` and `height` describe the whole widget, label included.  The body of the widget (its box or track) takes what remains.
* A side label reserves its slot plus `gui.sizing.widget.labelGap` across the width.  A stacked label reserves a line of the label font plus the gap down the height, and its slot spans the widget.  The gap always lies between the slot and the body.
* When a dimension is not given, the widget is sized as the label reservation plus the body's own default size, so a long label never shrinks the body.
* Side labels are centred vertically on the body, and stacked labels sit at the top or bottom of the widget.  `labelAlign` always aligns horizontally within the slot.
* Text that is wider than an explicit `labelWidth` is clipped to the slot.  The slot never grows.
* Labels are styled by the widget's `widget.text` theme set (the slider uses its `slider.text`), merged over the `gui.fonts.widget` preset.
* Labels follow the resizing of stretched widgets.

Widgets that share a `labelWidth` start their bodies at the same position, which lines up a column of controls whose labels differ in length:

```lua
y = 10
for _, name in array<str> { 'Name:', 'Resolution:', 'Mode:' } do
   gui.input({ target = viewport, x = 10, y = y, label = name, labelWidth = 90, labelAlign = 'right' })
   y += 32
end
```

Each widget exposes its label's `VectorText` as `labelText`.  The slider and toggle have additional label behaviour, described in their sections.  Custom widgets can use the same rules through [gui.layout](Tiri-GUI-API#guilayout).

### Themes

A widget takes its colours, fonts and fill effects from the theme of the scene that it is created in.  See [Themes](Tiri-GUI-API#themes).  Widgets that accept a `theme` option deep-merge it over the scene theme, so an override only needs to name the properties that change:

```lua
gui.button({ target = viewport, label = 'Save', theme = { bkgd = { fill = 'rgb(55 131 240)' }, text = { fill = 'white' } } })
```

Some widgets apply the option to their own section of the theme, while others apply it to the complete theme.  Each section below states which applies.

### Events

Many widgets report activity through an `events` table of callbacks:

```lua
events = {
   activate = function(Value)
      print('The widget has been activated.')
   end,
   focus = function()
      print('The user gave the focus to this widget.')
   end
}
```

The arguments differ between widgets and are listed in each section.  Many callbacks receive no arguments.  Callbacks run with the widget as their context, so the widget table is available as `&&`, and its fields as `&field`, in every callback.  For example, a toggle's `activate` callback can read the new state as `&value`.

The `events` table is kept by the widget, so callbacks can be added or replaced after creation.

## Index

<!-- toc -->

[Button](#button) | [Colour Picker](#colour-picker) | [Combobox](#combobox) | [Dialog](#dialog) | [Divider](#divider) | [File Dialog](#file-dialog) | [File View](#file-view) | [Font Dialog](#font-dialog) | [Icon](#icon) | [Input](#input) | [Menu](#menu) | [Menubar](#menubar) | [Panel](#panel) | [Scrollbar](#scrollbar) | [Slider](#slider) | [Toggle](#toggle) | [Toolbar](#toolbar) | [Tooltip](#tooltip) | [Window](#window) | [Views](#views)

<!-- /toc -->

## Button

`import 'gui/button'`

`gui.button({ Options... })`

Creates a push button with an optional label and icon.

|Option|Description|
|:-|:-|
|target|Required.  The viewport that will contain the button.|
|label|The text to display in the button.|
|icon|An optional icon to display before the label, e.g. `items/checkmark`.  An icon that fails to load is logged and omitted.  The icon's fill effect is chosen to match the colour of the label text.  Beside a label, the icon matches the height of the label font; without a label it is 80% of the button height, rounded to whole pixels, and is resized if a label is later added or removed.|
|tip|Optional hover text, shown in a [tooltip](#tooltip) when the pointer rests on the button for 0.75 seconds.  Recommended for buttons that show an icon without a label.  The `tip` field can be changed after creation.|
|primary|If `true`, the button is styled as the main action of a dialog or form, filled with the palette's `prime` colour.  The style is taken from `button.primary` in the theme and is applied before `theme`.|
|pulse|If `true`, `activate` is called when the button is pressed and repeatedly while it is held, rather than once on release.  Suitable for stepping controls such as increment buttons.|
|disabled|If `true`, the button is created in the disabled state.|
|events|Supported events are `activate`, `show`, `focus`, `lostFocus`, `cursorEntry`, `cursorExit`, `enable` and `disable`.  Each callback receives the button table.|
|theme|Overrides properties in the `button` section of the theme, e.g. `{ bkgd = { fill = 'rgb(55 131 240)' }, text = { fill = 'white' } }`.|
|width|The width of the button.  By default the width fits the icon and label.|
|height|The height of the button.  The default is derived from the button font.  The icon size and text padding scale with the height, and the text is centred vertically.|
|x, y, xOffset, yOffset|See [Placement](#placement).|

A button is activated by a click, or by Enter or Space while it has the focus.  A click is accepted only if the pointer moves less than four pixels between press and release.

|Method|Description|
|:-|:-|
|disable()|Disables the button.  A disabled button does not highlight on hover, ignores clicks and key presses, and is drawn with the `disabled` style.|
|enable()|Re-enables the button.|
|setLabel(Label)|Changes the label.  `nil` or an empty string removes it.  The button is not resized after creation, so a label that does not fit is clipped.|
|setIcon(Path)|Changes the icon.  `nil` removes it.  The button is not resized.  Raises an error if the icon cannot be loaded, in which case the current icon is retained.|
|setTheme(Override)|Styles this button instance.  `Override` is merged over the `button` section of the theme, after `primary` and the `theme` option.  Each call replaces the previous override, and `nil` removes it.  The override is kept when the window's theme changes through `setTheme()`, so an override that sets colours for one theme may need to be reissued for another.  The height and the label font are not changed.|

The button table exposes `viewport`, the button's viewport, and `text`, the `VectorText` of the label.

## Colour Picker

`import 'gui/colourpicker'`

`gui.dialog.colour({ Options... })`

Opens the colour picker window, in which the user edits a colour in OKLCH and manages saved palettes.  Existing callers of the retired `gui/colourdialog` package can migrate by changing their import to `gui/colourpicker`.

```lua
import 'gui/colourpicker'

gui.dialog.colour({
   colour   = 'oklch(0.62 0.18 258)',
   feedback = function(Colour, Status)
      if Status is 'closed' then print('Selected ' .. tostring(Colour)) end
   end
})
```

|Option|Description|
|:-|:-|
|colour|The initial colour as a CSS colour string.  `oklch()` and `oklab()` values are read directly, so colours outside sRGB are kept.  The default is `rgb(200,200,200)`, which is also used if the string cannot be parsed.|
|feedback|A callback with the prototype `function(Colour, Status)`.  `Colour` is a GUI RGB table (`gui.nrgb`) that includes the chosen alpha, plus the wide-gamut fields described below.  `Status` is the dialog's latest status.  While the dialog is open, every fresh colour change is reported with `Status` set to `'active'`.  These calls are limited to one per display refresh (the refresh rate reported by `GetDisplayInfo()`, or 60 Hz if it reports none), and the latest colour is always delivered.  The initial colour is not reported.  When the dialog finishes, the callback is called once more: with `'closed'` and the applied colour on Apply, or with `'cancelled'` and a `nil` `Colour` if the user cancels or closes the window.  Callers that only want the final result should ignore `'active'` calls.  In [palette mode](#palette-mode) a third argument, `Palette`, holds the edited palette.|
|palette|Edits a complete palette that the caller supplies, instead of the user's palettes.  See [Palette mode](#palette-mode).|
|gamut|The initial target gamut: `'srgb'`, `'p3'`, `'a98'` (Adobe RGB 1998), `'rec2020'` or `'none'`.  It overrides the user's saved setting for this window only.  An unrecognised value is ignored.|
|title|The window title.  Defaults to `Colour Picker`.|
|icon|The window icon.  Defaults to `tools/palette`.|
|modal|Set to `true` to make the window modal.|
|popOver|Keep the window in front of the referenced surface.|
|okLabel, cancelLabel|Replacement labels for the Apply and Cancel buttons.|
|theme|The name of the GUI theme for the window, passed as `gui.window()`'s `themeName` option.  Defaults to the global theme.|
|target|Accepted for compatibility with the former colour dialog, and ignored.|

The call returns the picker's table.  Its `window` field is the `gui.window()` table of the picker window, so `window.surface.id` is the ID of the window surface, and `colour` is the colour that Apply would return, kept up to date while the window is open.

### Palette mode

The `palette` option opens the picker on a fixed palette that the caller supplies, for example the colours of a theme:

```lua
gui.dialog.colour({
   palette = {
      name = 'Ocean Light', mode = 'interface', active = 'prime',
      swatches = array<table> {
         { id = 'neutral', name = 'Surface', colour = 'oklch(0.894 0 89.876)' },
         { id = 'bkgd', name = 'Background', colour = 'white' },
         ...
      }
   },
   feedback = function(Colour, Status, Palette)
      if Status != 'closed' then return end
      for swatch in values(Palette.swatches) do
         if swatch.changed then print(f'{swatch.id} = {swatch.colour.css}') end
      end
   end
})
```

|Key|Description|
|:-|:-|
|swatches|Required.  An array of 1 to 32 swatches.  Each has a `name`, a `colour` (a CSS colour string, or `none` for a transparent swatch), and optionally an `id` (the caller's key for the swatch, returned unchanged) and a `description`.  An invalid list raises `ERR_Args`.|
|name|The palette name shown in the Palette panel.|
|mode|A palette mode, such as `interface`, whose preview and contrast background are wanted.  It applies only if the first swatches are named after the mode's roles, in order; otherwise the palette is a Custom palette.|
|active|The swatch to edit first: its `id`, its `name` or its index.  The `colour` option is then ignored.  Without it, the scratch colour is edited first.|

The swatch colours can be edited, but swatches can't be added, removed, renamed, relinked or reordered, and the palette mode and name can't be changed.  The user's palette database is not loaded, nothing is saved (including the picker's preferences), and the Palette Manager tab is unavailable.  Reset restores the palette as it was given.

The feedback function's third argument, `Palette`, is `{ name, swatches }`, in the order given.  Each swatch is `{ id, name, colour, changed }`, where `colour` is a result colour as described below, and `changed` is `true` if it differs from the colour that was given.  `Palette` is `nil` when the dialog is cancelled.

### The result colour

The `r`, `g`, `b` and `a` fields of the colour are always sRGB, in the range 0 - 1, and `tostring(Colour)` gives an SVG colour string.  A colour outside sRGB is gamut-mapped to sRGB by reducing its chroma, unless the target gamut is `'none'`, in which case each channel is clipped.  The following fields keep the colour in the target gamut (the `gamut` option, or the user's choice) without converting it to sRGB.  With the `'none'` target, the target colour is the edited colour, unmapped.

|Field|Description|
|:-|:-|
|oklch|The target colour as a table of `{ l, c, h }`.  The hue is in degrees.|
|css|The target colour as a CSS `oklch()` string, with alpha if it is less than 1, for example `oklch(0.7 0.22 150)`.  Values are rounded to three decimal places.|
|p3|The target colour as encoded Display P3 channels, `{ r, g, b }`.  The channels are clipped to 0 - 1, except with the `'none'` target.|
|space|The target colour as encoded channels of the target gamut, `{ id, r, g, b }`, where `id` is the target's ID, for example `'rec2020'`.  The channels are clipped to 0 - 1.  Absent with the `'none'` target.|
|gamut|The ID of the target gamut: `'srgb'`, `'p3'`, `'a98'`, `'rec2020'` or `'none'`.|
|inSRGB, inP3|`true` if the edited colour, before mapping, is inside the sRGB or Display P3 gamut.|

The extra fields are not carried over by the colour table's methods that return a new colour, such as `withAlpha()` and `interpolate()`.

### Use from other languages

Programs written in other languages can run `colourpicker.tiri` directly as a Tiri script.  The options above other than `feedback` are set as script keys (`modal` takes `1` or `true`, and `popOver` a surface ID), and the window ID is returned as the script's first result.  The window stays open after the script returns.  When the dialog finishes, it sets the script key `response` to `apply` or `cancel`.  On Apply it also sets `rgb` to the sRGB colour as an SVG string, for example `rgb(0 191 52 / 0.5)`, and `css` to the target colour as an `oklch()` string.  Read these keys with `acGetKey()` once the window has closed.

### Stored data

The picker's preferences are saved to `user:config/colourpicker.json`.  The user's palettes are saved to `user:config/palettes.json`, a JSON object in the following format, which is also the format of the picker's palette Import and Export:

```json
{
  "format": "kotuku-palettes",
  "version": 1,
  "active": "palette-1730123456789-42",
  "palettes": [
    {
      "id": "palette-1730123456789-42",
      "name": "Brand",
      "mode": "custom",
      "description": "Colours for the product site.",
      "swatches": [
        { "name": "Ink", "l": 0.25, "c": 0.02, "h": 260, "alpha": 1, "description": "Body text." },
        { "name": "Ink Light", "l": 0.45, "c": 0.02, "h": 260, "alpha": 1, "base": 0,
          "link": { "l": { "mode": "delta", "v": 0.2 }, "c": { "mode": "delta", "v": 0 },
                    "h": { "mode": "delta", "v": 0 } } }
      ]
    }
  ]
}
```

|Field|Description|
|:-|:-|
|format|Must be `kotuku-palettes`.  Other files are refused.|
|version|The format version, currently 1.|
|active|The `id` of the palette that the picker edits.  If it matches no palette, the first palette is used.|
|palettes|An array of up to 500 palettes.  Invalid palettes are skipped, and a file with no valid palettes is refused.|

Each palette has a stable `id` string, a unique `name`, an optional `description`, and a `mode`: `custom`, `interface`, `web`, `dataviz`, `code` or `terminal`.  A mode other than `custom` reserves the first swatches for its roles.  `swatches` is an array of 1 to 32 swatches.  Each swatch has a `name`, an optional `description`, and its OKLCH colour as the numbers `l`, `c` and `h` (degrees) with an optional `alpha` (1 by default); a CSS `colour` string such as `"oklch(0.62 0.18 258)"` can be given instead of the numbers.  A linked swatch has `base`, the 0-based index of the swatch that it follows, and `link`, which gives each of `l`, `c` and `h` as a `delta` from the base or an `abs` (absolute) value.

The picker's colour maths, palette model and export generators are available to other scripts as `gui/colourpicker/colour` (namespace `colourmath`), `gui/colourpicker/palette` (`colourpalette`) and `gui/colourpicker/export` (`colourexport`).  These modules have no display dependencies.

## Combobox

`import 'gui/combobox'`

`gui.combobox({ Options... })`

Creates a text box with a drop-down list of preset values.

|Option|Description|
|:-|:-|
|target|Required.  The viewport that will contain the combobox.|
|items|Required unless `allowCustom` is `true`.  The list of drop-down items (see below).|
|text|The initial text.  Defaults to the label of the first item, unless `allowCustom` is `true`.|
|label|An optional text label.|
|labelPos|`left` (the default), `right`, `top` or `bottom`.  See [Labels](#labels).|
|labelWidth|The width of a side label's slot.  See [Labels](#labels).|
|labelAlign|`left` (the default), `centre` or `right`.  See [Labels](#labels).|
|allowCustom|If `true`, the user can type text that isn't in the list.|
|selectAll|If `true`, all initial text is selected.|
|disabled|If `true`, the combobox is created in the disabled state.|
|menuIcon|The drop-down icon.  Defaults to `arrows/down`.|
|events|Supported events are `activate`, `show`, `focus`, `lostFocus`, `enable` and `disable`.  `activate` receives the new text string, and is called only when the text changes.  The other callbacks receive no arguments.|
|theme|Overrides properties of the complete theme.  The box reads the `input` section.  For a square-cornered box with no fill or border, use `{ input = { path = gui.paths.plain, bkgd = { fill = 'none', stroke = 'none' } } }`.  The label reads `window.text`.  The `input.text` set is also applied to the drop-down list, and a `dropdown` section takes precedence over it, e.g. `{ input = { text = { fill = 'white' } }, dropdown = { text = { fill = 'black' } } }` for light text in a dark box over a light list.|
|width|The width of the widget, including any `left` or `right` label.  If no width is given, the box is at least `gui.sizing.widget.width` wide and widens to fit the drop-down list, and the widget adds the label reservation to it.  The drop-down list takes the width of the box.|
|height|The height of the widget, including any `top` or `bottom` label.  The default is the box height, which is derived from the widget font, plus the label reservation of a stacked label.  The text and drop-down icon are centred vertically in the box.|
|x, y, xOffset, yOffset|See [Placement](#placement).|

Each entry of `items` is a table with these keys:

|Key|Description|
|:-|:-|
|label|The text of the item.|
|icon|An optional icon to show beside the label.|
|disabled|If `true`, the item cannot be chosen.|
|feedback|An optional `function(Item)` that is called when the item is chosen, before `events.activate`.|
|group|Creates a group heading in place of an item.  A heading has a `group` string and no `label`.|

The list opens on a click, Enter, Space (if `allowCustom` is not set), or the Up and Down arrow keys.  While it is open, the arrow keys, Page Up and Page Down move through the items, Home and End select the first and last items (if `allowCustom` is not set), Enter chooses the highlighted item and Escape closes the list.  A list with more than eight items scrolls.

With `allowCustom`, `activate` is also called when the user presses Enter or the box loses the focus, if the text has changed.

With `allowCustom`, moving the focus to the box with Tab or Shift+Tab selects all of its text, so that typing replaces it.  Clicking the box places the caret at the pointer instead.  Home and End always move the caret in this mode, even while the list is open, so Shift+Home and Shift+End select text as usual.

|Method|Description|
|:-|:-|
|disable()|Disables the combobox and closes its list.|
|enable()|Re-enables the combobox.|
|setText(Text)|Replaces the text without calling `activate`.|
|setItems(Items)|Replaces the drop-down items.  If `allowCustom` is not set and the current text doesn't match an item, the text is reset to the first item.|
|setTheme(Override)|Styles this combobox instance.  `Override` is merged over the complete theme, after the `theme` option, and has the same form, including a `dropdown` section for the list.  Each call replaces the previous override, and `nil` removes it.  The override is kept when the window's theme changes through `setTheme()`.  The drop-down list is rebuilt with the same items; an open list is reopened with the same highlight.  The font and the height of the box are not changed.|

The combobox table exposes `viewport`, `text` (the `VectorText` of the box), `labelText` (the `VectorText` of the label, if there is one) and `menu` (the drop-down list).

## Dialog

`import 'gui/dialog'`

`gui.dialog.message({ Options... })`

Displays a message in a dialog window, with a button for each response.  The call returns once the window is shown; use `wait()` to block until the user responds.  Treat dialogs as short-lived: create them as needed and release all references once the user has responded.

```lua
gui.dialog.message({
   modal     = true,
   image     = 'items/warning',
   title     = 'Hamlet has a question',
   message   = 'To be or not to be?',
   userInput = 'That is the question',
   checkboxLabel = '\'Tis nobler to suffer',
   options = {
      { id=1, label='To be', icon='items/checkmark' },
      { id=2, label='Not to be', icon='items/cancel' }
   },
   feedback = function(Dialog, Response, State)
      if Response then print(f'Response {Response.id}, input {State.input}') end
   end
})
```

The dialog is built from standard widgets: the image is drawn beside the message, with the [input](#input) box, [toggle](#toggle) and any `content` beneath it.  Response [buttons](#button) occupy a separate action area.  The window width follows the widest message paragraph, normally between 300 and 600 pixels at 96 DPI.  These are window widths; the message column also allows room for the image, margins and a scrollbar gutter.

Long content scrolls vertically while the action area remains visible.  Buttons wrap onto right-aligned rows; a large action list scrolls independently.  A button too wide for one row is shortened with an ellipsis and retains its full label in a hover tip.  On narrow screens the decorative image is hidden to leave room for the text.  Focusing a control through Tab reveals it in its scrolling page.  Page Up and Page Down scroll the active page, or the message when the action area does not need scrolling.  Custom content handles its own Page Up and Page Down keys while it has focus.

|Option|Description|
|:-|:-|
|message|Required.  The message, as plain text.  Line breaks are preserved, and long lines are word-wrapped.  A word that is too long for a line, such as a file path, is broken between characters.|
|options|A list of responses, as a table or an array.  Each is displayed as a button, in the order given.  Each entry must include a `label` and may include an `icon`; `primary=true` makes it the default response.  `cancel=true` bypasses acceptance validation.  Negative numeric `id` values also bypass validation unless `cancel=false` is explicit.  Other keys are returned to the client unchanged.  Defaults to a single "Close Dialog" response.|
|feedback|A `function(Dialog, Response, State)` that receives the user's response.  `Response` is the chosen entry of `options`, or `nil` if the dialog was closed or cancelled.  `State` holds `checkbox` (a boolean) and, if the user typed anything, `input` (a string).  `State` is `nil` if the dialog was closed or cancelled.|
|title|The window title.  Defaults to `Confirmation Required`.|
|type|The kind of message, which chooses the default `image` (see below).|
|image|The icon to display beside the message, in the format `category/name`.  Set to `false` for a layout without an image, in which the message starts at the left margin.  An image that fails to load is logged and the same icon-free layout is used.|
|icon|The window icon, in the format `category/name`.  Defaults to `items/question`.|
|userInput|Adds an input box.  Set to `true` for an empty box, or to a string to pre-fill it.  The box receives the focus with its text selected.|
|secret|If `true`, the input box hides what the user types.|
|inputRequired|If `true`, accepting with empty or whitespace-only input keeps the dialog open, shows an inline error and returns focus to the input.  Feedback is called only after valid acceptance or cancellation.  Accepted text is preserved without trimming.|
|inputRequiredMessage|The inline explanation for required input.  Defaults to `Please enter a value.`|
|validate|An optional `function(Dialog, Response, State)` called before an accepting response, after the required-input check.  Return `true` or `nil` to accept, an error string to keep the dialog open with that explanation, or `false` for a generic explanation.  A validator returning mixed types needs a Tiri `:any` return annotation.  Cancellation bypasses this callback.|
|checkboxLabel|Adds a checkbox with this label.|
|checkboxState|If `true`, the checkbox is initially checked.|
|progress|Adds a progress bar beneath the input box and checkbox.  Set to `true` to start at zero, or to a number from 0 to 1.0 for the initial progress.  Update it with `updateProgress()`.|
|content|A `function(Dialog, Viewport, Width)` that adds custom widgets to the dialog.  `Viewport` is placed beneath the input box, checkbox and progress bar, and is `Width` pixels wide.  The function must return the height of its content.  Keep references to the widgets so that `feedback` can read them.|
|modal|If `true`, the dialog is modal, preventing interaction with other windows.|
|theme|A partial theme with the same section structure as `gui.themes`, forwarded to the dialog's [window](#window).  It is deep-merged over the dialog's default, which sets `window.bkgd` to the page background of the base theme, so `theme = { window = { bkgd = { fill = '#202e40' } } }` replaces only the background.|
|themeName|The name of the base theme, passed to `gui.window()`'s `themeName` option.  Defaults to the global theme.|
|popOver|Keep the dialog in front of the referenced surface.|
|quit|If `true`, closing the dialog sends a quit message to the application.  Defaults to `false`.|
|scale|Defaults to `true`, which scales the content of the dialog when the window is resized.  If `false`, the window can't be resized.  Maximum size hints remain within the screen budget.|
|maxWidth|Maximum client width in pixels.  Defaults to 600 pixels scaled by DPI; it is always capped by the screen budget.|
|maxHeight|Maximum client height in pixels.  Defaults to the screen budget.  Content exceeding this height scrolls.|

The screen budget is 90% of the associated monitor dimensions, less the native window frame.  An embedded parent can further reduce it.  Drivers without monitor dimensions use a 1024×768 screen scaled by DPI.  Size options must be positive numbers and leave room for the dialog controls; smaller limits raise an error.  Monitor dimensions do not report the exact desktop work area, so the reserved margin is conservative.

Validators run before `feedback`; returning `false` from `feedback` does not veto closing.  A Cancel response still reports its option table and state.  Escape and window close report a nil response and nil state.

The last option is the default response, unless another option sets `primary`.  Its button is styled as the primary button and receives the focus, so that Enter selects it.  If there is an input box, it receives the focus instead, and Enter in the box selects the default response.  Escape cancels the dialog, as closing the window does.

This prompt checks an application-specific constraint without discarding the user's input:

```lua
gui.dialog.message({
   message = 'Enter a name without slashes.',
   userInput = true,
   inputRequired = true,
   options = { { id=-1, label='Cancel' }, { id=1, label='Create' } },
   validate = function(Dialog, Response, State):any
      if State.input.find('/') != nil then return 'The name cannot contain a slash.' end
      return true
   end,
   feedback = function(Dialog, Response, State)
      if Response?.id is 1 then print(State.input) end
   end
})
```

The following example adds two labelled input boxes:

```lua
local name, path
gui.dialog.message({
   title   = 'Create Shortcut',
   message = 'Enter a name for the shortcut and the folder that it refers to.',
   options = { { id=0, label='Cancel', icon='items/cancel', cancel=true }, { id=1, label='Create', icon='items/checkmark' } },
   content = function(Dialog, Viewport, Width)
      name = gui.input({ target=Viewport, y=0, width=Width, label='Name:', labelWidth=60 })
      path = gui.input({ target=Viewport, y=name.viewport.height + 6, width=Width, label='Path:', labelWidth=60 })
      return path.viewport.y + path.viewport.height
   end,
   feedback = function(Dialog, Response, State)
      if Response?.id is 1 then print(name.getText(), path.getText()) end
   end
})
```

The `type` option chooses the default image:

|Type|Default image|
|:-|:-|
|error, critical|`items/error`|
|warning|`items/alert_circle`|
|help, question|`items/question`|
|request|`items/request`|
|info|`items/info`|

Any other value, including the default, uses `items/question`.

|Method|Description|
|:-|:-|
|updateProgress(Value)|Sets the progress bar to `Value`, normalised from 0 to 1.0.  Values outside that range are clamped.  Has no effect if the dialog has no progress bar.|
|setMessage(Message)|Changes the message.  The window height is adjusted within its limit and scrolling is updated; the width is unchanged.|
|wait()|Blocks until the user responds to the dialog or closes it.|

The dialog table exposes `window` (the [window](#window)), `viewport` (the client viewport that holds the content), `messageText` (the `VectorText` of the message), `buttons` (an array of the [buttons](#button), in the order of `options`), `input` (the [input](#input) box, if there is one) and `checkbox` (the [toggle](#toggle), if there is one) and `progress` (the [slider](#slider) that draws the progress bar, if there is one).  The progress bar is an anchored slider that is disabled so that the user can't change it; its theme keeps it at full opacity.  After failed validation, `validationError` holds the explanation and `validationText` displays it beneath the input, or beneath the message if there is no input.  Once the user has responded, the dialog table is cleared and the window is closed.

`gui.dialog.error(Title, Message, Options)` is a shortcut for an error dialog.  It sets the `type`, `title` and `message` options in `Options`, which is optional, and returns the dialog.

## Divider

`import 'gui/divider'`

`gui.divider({ Options... })`

Places a draggable divider between two viewports, so that the user can resize them.

```lua
gui.divider({ left=leftViewport, right=rightViewport, minA=50, minB=50 })
```

Give either a `left` and `right` pair for a vertical divider, or a `top` and `bottom` pair for a horizontal divider.  Both viewports must have the same parent.  The divider resizes the first viewport (A) and moves the second (B), so the second viewport must be positioned with `x` and `xOffset` for a left/right split, or `y` and `yOffset` for a top/bottom split.

|Option|Description|
|:-|:-|
|left, right|The viewports on the left (A) and right (B) of a vertical divider.|
|top, bottom|The viewports above (A) and below (B) a horizontal divider.|
|minA, minB|The minimum size of the A and B sides, in pixels.  Default to `5`.|
|maxA|The maximum size of the A side, in pixels.|
|offsetA, offsetB|Insets the ends of the divider from the A and B edges of the parent.|
|proportional|Defaults to `true`, which keeps the divider at the same relative position when the parent is resized.  Set to `false` to keep the A side at a fixed size.|
|style|Set to `none` to draw no divider graphics.  Any other value draws the default pattern.|

The divider is `gui.sizing.widget.gap` pixels thick.  The pointer is locked to the divider while it is dragged.  The divider table exposes `viewport`, the viewport of the divider strip.  The strip colour is derived from the `window.stroke` and `window.bkgd` sections of the theme, and follows theme changes made with the window's `setTheme()`.

## File Dialog

`import 'gui/filedialog'`

`gui.dialog.file({ Options... })`

Prompts the user to select existing files or a folder, or to name a new file.  The dialog presents a path box, a [file view](#file-view) with a toolbar, and OK and Cancel buttons.  The call returns once the window is shown, and the response is reported to `feedback`.  Treat dialogs as short-lived: release all references once the user has responded.

The returned table is tracked as a resource, as for a [window](#window).  The dialog's callbacks do not retain it, so the client must keep a reference until `feedback` has been called.  If every reference is cleared, the dialog and any overwrite confirmation that it has open are closed during garbage collection, without calling `feedback`.  Releasing the reference is therefore the way to dismiss a dialog that is no longer needed, e.g. when the window that opened it closes.

```lua
local dialog:table
dialog = gui.dialog.file({
   feedback = function(Dialog, Path, Files)
      dialog = nil
      if Files then print(Path .. Files[0].filename) end
   end
})
```

|Option|Description|
|:-|:-|
|feedback|A `function(Dialog, Path, Files)` that receives the user's response.  `Path` is the folder of the selection, and `Files` is an `array<table>` of the chosen items in display order, each with a `filename`.  `Files` is `nil` if nothing is selected, and both are `nil` if the dialog is cancelled or closed.|
|path|The initial folder, or a file path to pre-fill the filename box.|
|title|The window title.  Defaults to `Select a file`, or `Select a folder` with `selectFolder`.|
|icon|The window icon.  Defaults to `folders/folder`.|
|width, height|The size of the window's client area, in pixels or as a unit string such as `'600dp'`.  Defaults to `750dp` by `825dp`.  Values below `375dp` by `225dp` are raised to that minimum.|
|okLabel, cancelLabel|Replacement labels for the OK and Cancel buttons.|
|multiSelect|If `true`, the user can select more than one file.  Defaults to `false`.|
|allowNew|If `true`, a filename box is shown so that the dialog can be used to name a new file.|
|warnExists|If `true`, the user must confirm the response when any chosen file already exists.|
|selectFolder|If `true`, the dialog selects a folder.  Only folders are listed, and `Path` is the selected folder, or the folder being viewed if none is selected.  `Files` is always `nil`.  `multiSelect`, `allowNew`, `warnExists` and `filterList` are ignored.|
|filterList|Filters offered to the user, e.g. `{ { name='JPEG Images', ext={ 'jpg', 'jpeg' }, selected=true } }`.  `ext` can be a string or a list of strings.  More than one filter can be selected.  The dialog works on copies, so the client's tables are not modified.|
|strictFilter|If `true`, the user cannot deselect every filter (which would show all files).  The first filter is selected if none is.|
|modal|If `true`, the dialog is modal.|
|popOver|Keep the dialog in front of the referenced surface.|
|target|The surface over which the overwrite confirmation is shown.|

With `allowNew`, a non-empty filename box takes precedence when no more than one item is selected, in which case `Files` holds a single entry for the typed name.  Two or more selected items take precedence over the filename box.  Pressing Enter in the filename box accepts the dialog.  Activating a folder navigates into it rather than accepting it.

The dialog table exposes `window`, `windowID`, `fileview`, `pathbox`, `filebox` (with `allowNew`) and `currentPath`.

## File View

`import 'gui/fileview'`

`gui.fileview({ Options... })`

Fills a viewport with a file system browser, presented in a [column view](#column-view) or [list view](#list-view).

```lua
gui.fileview({
   target      = viewport,
   path        = 'documents:',
   showParent  = true,
   style       = 'list',
   events = {
      pathChanged = function(FileView, Path)
      end
   },
   fileSelected = function(FileView)
      print(FileView.selectionPath())
   end
})
```

|Option|Description|
|:-|:-|
|target|Required.  The viewport that will host the file view.|
|path|The initial folder.  If `nil`, the view lists the volumes.|
|style|`column` (the default) or `list`.|
|fileSelected|A `function(FileView)` that is called when the user activates a file.  Use `selection()`, `selectionFile()` and `selectionPath()` to identify it.|
|events|An optional table containing `pathChanged = function(FileView, Path)`, called after the folder changes.|
|autoMode|`open`, `edit` or `view` to run that command on a file when the user activates it.|
|filterList|Filters offered to the user, as for the [file dialog](#file-dialog).  The toolbar shows a Filter button when this is set.|
|strictFilter|If `true`, the user cannot deselect every filter.|
|limitPath|Limits browsing to this folder and its sub-folders.|
|multiSelect|If `true`, the user can select more than one item.|
|hideExtensions|If `true`, file extensions are not displayed.|
|hideFiles|If `true`, only folders are listed.|
|showParent|If `true`, a `...` item that opens the parent folder is listed first.|
|showHidden|If `true`, hidden files are listed.|
|showSystem|If `true`, system files are listed.|
|sysKeys|If `true`, Ctrl+C, Ctrl+X and Ctrl+V copy, cut and paste the selected files.  Ctrl+A is provided by the view in multiple-selection mode, and Delete always prompts to delete the selection.|
|toolbar|Adds a toolbar to the view.  `true` or `all` enables the navigation, clipboard and actions groups.  A table enables the named groups: `navigation` (previous and next file), `clipboard` (cut, copy, paste), `actions` (bookmark, create folder, rename, delete) and `settings` (column view, list view, font).  The Root and Parent buttons are always present.|
|viewOptions|Options passed to the underlying view.  They are merged over the file view's defaults, so an explicit `viewOptions.multiSelect` overrides `multiSelect`.  Set `viewOptions.dragDrop` to `false` to disable drag and drop.|
|transferComplete|A `function(FileView, Sources, Dest, Error, Results)` that is called when a transfer started by a drop, `transferFiles()`, `copyFilesTo()` or `moveFilesTo()` has finished.  `Sources` lists the accepted paths.  `Results` is described under `transferFiles()`.|
|dragBrowseDelay|The number of seconds that a drag must rest on a folder, parent or volume row before that location is opened.  The default is `1`.  `false` or `0` disables browsing during a drag.|

The `showHidden`, `showSystem` and `showDocs` preferences are also read from `user:config/filesystem.json`.  `showDocs` is accepted, but has no effect.

The view is refreshed when the folder changes.  Where the platform supports it, the folder is watched for changes; otherwise it is polled once per second.

|Method|Description|
|:-|:-|
|browse(Path)|Browses the folder at `Path`, or the volume list if `Path` is `nil`.  Returns the new path.|
|parentFolder()|Browses the parent of the current folder.|
|refresh()|Rereads the current folder.|
|filter(Pattern)|Limits the listing to names that match the regular expression `Pattern`, e.g. `[[.*\.tiri$]]`.  `nil` removes the filter.  The filter is not shown to the user.|
|selection()|Returns the name of the selected lead item as it appears to the user.|
|selectionFile()|Returns the file name of the selected lead item.|
|selectionPath()|Returns the full path of the selected lead item.|
|openFiles(), editFiles(), viewFiles()|Runs the open, edit or view command for the selected files.|
|copyFiles(), cutFiles()|Places the selected files on the clipboard for copying or moving.|
|pasteFiles()|Pastes files from the clipboard to the current folder.|
|copyFilesTo(Path)|Copies the selected files and folders to the folder `Path` with `transferFiles()`.  The copy runs on the next message cycle, and failures are reported in a dialog.|
|moveFilesTo(Path)|Moves the selected files and folders to the folder `Path` with `transferFiles()`.  The move runs on the next message cycle, and failures are reported in a dialog.|
|createFolder()|Prompts the user for the name of a new folder.  At the volume level, `createShortcut()` is called instead.|
|createShortcut()|Prompts the user to create a volume shortcut.|
|renameFile()|Prompts the user to rename the selected lead item.|
|deleteFiles()|Prompts the user, then deletes the selected files.|
|transferFiles(Sources, Dest, Operation, Callback)|Copies or moves the fully qualified paths in `Sources` into the folder `Dest`.  Folder paths end with a slash.  `Operation` is `copy` (the default) or `move`; any other value raises `ERR_NoSupport`.  Sources that are already in `Dest`, and folders that would be transferred into themselves or their own sub-folders, are skipped.  The transfer runs on the next message cycle with the usual progress, overwrite and error prompts.  A moved source is removed only after its destination is complete; a rename is used where possible, otherwise the item is copied and the source deleted.  On completion `Callback(Results)` and `transferComplete` are called.  Returns the number of sources accepted; if none are accepted, nothing is scheduled and neither is called.|
|setStyle(Style)|Replaces the view with a `list` or `column` view and reloads the folder.  A drag from the old view is cancelled.|
|bytesFree(), bytesUsed(), byteSize()|Return the free, used and total space of the browsed storage device.|
|free()|Releases the view, its refresh timer and its file system subscriptions.  Call this before discarding a file view.|

`Results` has the fields `operation`, `dest`, `error` (`ERR_Okay`, `ERR_Cancelled` or `ERR_File`), the counts `completed`, `skipped`, `cancelled` and `failed`, and `items`.  `items` holds one `{ source, dest, status, reason, error }` entry for each path in `Sources`, in the same order, with one of these statuses:

|Status|Meaning|
|:-|:-|
|completed|The destination was written.  For a move, the source has also been removed.|
|skipped|The item was deliberately not transferred, and the source is unchanged.  `reason` is `in-destination` (already in `Dest`), `descendant` (a folder into itself or a sub-folder), `exists` (the user declined to overwrite), `identical` (a move to the item's current location) or `name` (the source has no name).|
|cancelled|The operation was cancelled (`reason` is `user`) or ended by an earlier failure (`aborted`) before the item completed.  The source is unchanged, but a partial destination can remain.|
|failed|The item could not be transferred (`reason` is `transfer`), or for a move its source could not be removed (`delete`).  The source remains, in part if its removal was partial.|
|accepted|The item was queued but not processed.|

The first failure ends the operation, and later items are reported as `cancelled` with the reason `aborted`.

Files and folders can be dragged between file views when the window was created with `dragDrop=true`.  The dragged paths are captured when the drag starts, so changing folder or refreshing does not change what is copied.  A drop on a folder or volume row transfers into that location, and any other drop transfers into the current folder.  A plain or Ctrl drop copies.  A Shift drop between file views in the same process moves: the destination performs the move and reports per-item results to the source view, which never deletes anything itself.  Alt and Ctrl+Shift drops are refused.  Files dropped from other applications are always copied, and Shift or Alt drops from them are refused.  Files dragged out to other applications are offered as copies only.  The regular clipboard is not used.  Volumes cannot be dragged.

While dragging files, resting the pointer on a folder, parent or volume row for `dragBrowseDelay` seconds opens that location, so that a drop can reach a folder that was not visible when the drag started.  This applies to any file drag that the view accepts.  Each row opens once: after a folder opens, the pointer must move before another row can open.  Moving to another row, leaving the view, pressing Escape, releasing the button or replacing the view with `setStyle()` restarts or cancels the delay.  A drag that the view rejects, such as an Alt drag, does not open rows.  A dragged folder is never opened.  The dragged files do not change when either view navigates.  The folder opened during a drag stays open after the drag ends or is cancelled.  A drop goes to the row or folder under the pointer at release, and later navigation cannot redirect it.

Each item has a `path` field that holds its fully qualified location, independent of the displayed name.  Folder paths end with a slash.

The file view table exposes `path` (the current folder), `view` (the underlying view), `toolbar` and `theme` (the theme of the view).

The view, the toolbar, the filter list and the folder text colour follow theme changes made with the window's `setTheme()`.  `setStyle()` creates a new view and toolbar from the window's current theme, so overrides set with `view.setTheme()` or `toolbar.setTheme()` must be reapplied after it.  `FileView.view.selectedItems()` returns every selected item; `selection()`, `selectionFile()` and `selectionPath()` refer only to the selected lead.  Reloading a folder clears the selection.

## Font Dialog

`import 'gui/fontdialog'`

`gui.dialog.font({ Options... })`

Prompts the user to choose a font family, size and style, with a live preview.  The call returns the dialog table once the window is shown, and the outcome is delivered to `feedback`.

```lua
gui.dialog.font({
   properties = { face = 'Noto Sans', size = '14pt', style = 'Bold' },
   feedback   = function(Result)
      if Result then text.fontStyle = gui.fontStyle(Result.properties) end
   end
})
```

|Option|Description|
|:-|:-|
|feedback|A `function(Result)` that is called once when the dialog closes.  `Result` is a table of the selection, or `nil` if the user cancelled or the window was closed.|
|properties|The initial font, as a table of font definition keys and values, e.g. `{ face = 'Noto Sans, Arial', size = '12pt', style = 'Bold Italic', fill = '#203040' }`.  `gui.fontStyle(properties)` must be a valid font definition; see the Vector module's `ReadTextStyle()`.  The `face` key may list several families, from which the first installed family is used, and aliases are followed.  If no family is installed, or there is no `face` key, the dialog opens on its Body copy preset and the other keys are applied to it.  Families with fixed sizes use their nearest size, and a style name that the family doesn't provide is ignored.  The `properties` of a result are accepted.|
|example|Replaces the preview text.|
|bkgd|The fill of the preview's background, e.g. `'#203040'`.  Defaults to the page background of the window theme.|
|align|The initial paragraph alignment: `left`, `centre`, `right` or `justify`.  Any other value raises an error.|
|letterCase|The initial letter case: `none`, `upper`, `lower` or `title`.  Any other value raises an error.|
|paragraphSpacing|The initial space between paragraphs, as a multiple of the font size.  The value is rounded to one decimal place and limited to the range 0 to 2.  A value that isn't a number raises an error.|
|resultFilter|A table or array of `Result` field names, e.g. `{ 'properties', 'align' }`.  `Result` then holds only those fields.  Names that aren't `Result` fields are ignored, and an empty list returns an empty table.  A cancelled dialog still returns `nil`.  If omitted, every field except `settings` is returned.|
|features|A table or array of the panels to show, e.g. `{ 'list', 'preview', 'sizing', 'style' }`.  The names are `list`, `presets`, `preview`, `sizing`, `style`, `glyphs`, `fill`, `stroke`, `effects` and `alignment`.  All panels are shown if omitted.  An unknown name or an empty list raises an error.  The layout adapts to the selection: without the preview, the small panels share a scrolling area of two columns, or a single column in a slim window without key hints if there are at most three of them.  Settings for hidden panels keep their initial values and are still returned in `Result`.|
|title|The window title.  Defaults to `Select Font`.|
|icon|The window icon.  Defaults to `items/font`.|
|okLabel, cancelLabel|Labels of the Select and Cancel buttons.|
|theme|The name of the theme for the window.|
|modal|If `true`, the dialog is modal.|
|popOver|Keep the dialog in front of the referenced surface.|

The `Result` table has these fields:

|Field|Description|
|:-|:-|
|properties|The selection as a table of canonical font definition keys and their string values, e.g. `{ face = 'Noto Sans', size = '12pt', style = 'Bold', kerning = 'metrics', stroke = 'none', ... }`.  [gui.fontStyle(Result.properties)](Tiri-GUI-API#guifontstyle) is a valid font definition for the VectorText `fontStyle` field, and the table can be passed back through the `properties` option.  The table has no defined key order; the Vector module's `NormaliseTextStyle()` gives the canonical definition string.  The `size` is in points.  A style with a conventional name is a `style` key, e.g. `style = 'Semi Bold Italic'`.  Other styles of a variable family are given as separate `weight`, `width`, `italic` and axis tag keys, e.g. `weight = '550'`, `width = '75%'`, `italic = 'yes'`.  The `features` key holds the OpenType feature settings that the family provides, e.g. `features = 'kern 1, liga 0, smcp 1'`, or `none` if there are no such settings.|
|align|The paragraph alignment: `left`, `centre`, `right` or `justify`.  A bitmap family can't be justified, so `justify` is returned as `left` for it.|
|letterCase|The letter case: `none`, `upper`, `lower` or `title`.  The dialog shows the case in its preview only; the client applies it to its own text.|
|paragraphSpacing|The space between paragraphs, as a multiple of the font size.  The VectorText `ParagraphSpacing` field is in pixels, so multiply by the font size.|
|settings|A copy of every setting in the dialog.  Only returned if named in `resultFilter`.|

Fill and stroke opacity, stroke, kerning, drop shadow, outer glow and blend mode are part of `properties` and `settings`.  The fill and the stroke each have their own opacity, which `settings` holds as `opacity` and `strokeOpacity` (percentages) and `properties` holds as the alpha channel of the `fill` and `stroke` colours.  A definition's `opacity` key opens as the same opacity for both.  The stroke is centred on the glyph edges.  Kerning is `metrics` or `none`; a definition that requests `optical` kerning opens with `metrics`, and a `strokeAlign` key is ignored.  Bitmap fonts have no outlines, so the fill opacity slider and the Stroke and Effects panels are disabled for them.  Their fill is drawn fully opaque, and their fill opacity, stroke, shadow, glow and blend settings are left out of `properties` and `settings`.

Choosing a bitmap font limits the sizes to those that the font provides.

The paragraph settings are not part of a font definition.  To reopen the dialog with every setting of an earlier selection, pass back `properties`, `align`, `letterCase` and `paragraphSpacing`:

```lua
gui.dialog.font({
   properties = choice.properties, align = choice.align, letterCase = choice.letterCase,
   paragraphSpacing = choice.paragraphSpacing,
   feedback = function(Result)
      if Result then choice = Result end
   end
})
```

The preview's sample text and its Paragraph / Waterfall view are not part of the selection.  Use `example` to set the sample text.

To use the dialog from a language other than Tiri, activate `fontdialog.tiri` as a script with the options as string keys.  The `properties` key is given as a font definition string, e.g. `face=Noto Sans; size=12pt; style=Bold`.  The surface ID of the window is returned.  When the dialog closes, the script's `response` key is `select` or `cancel`, and on selection the `fontStyle` key describes the font as a font definition string (`gui.fontStyle()` of the result's `properties`, in no defined key order), and the `align`, `letterCase` and `paragraphSpacing` keys describe the paragraph.  The paragraph keys are also accepted as options.

## Icon

`import 'gui/icon'`

`gui.icon({ Options... })`

Creates a clickable icon with an optional label beneath it.

```lua
gui.icon({
   target = viewport,
   x      = 10,
   y      = 10,
   label  = 'File Manager',
   image  = 'programs/filemanager',
   events = {
      activate = function(Event)
         if Event.name is 'dblclick' then print('Icon opened.') end
      end
   }
})
```

|Option|Description|
|:-|:-|
|target|Required.  The viewport that will contain the icon.|
|image|Required.  The icon to display, in the format `category/name`.  A path that includes a volume, such as `assets:logo.svg`, loads a custom SVG file.|
|label|Text to display beneath the icon.  Long labels are word-wrapped, and the icon widens to fit its longest word.|
|size|The size of the image in pixels.  Defaults to `66`.|
|x, y|The top-left position of the icon.|
|draggable|If `true`, the user can drag the icon.|
|disabled|If `true`, the icon is created in the disabled state.|
|events|Supported events are `activate`, `show`, `enable` and `disable`.  `activate` receives a table whose `name` is `click`, `dblclick` or `altclick` (a release of the second mouse button).  The other callbacks receive no arguments.|
|theme|Overrides properties in the `icon` section of the theme.  `effect` is the [fill effect](Tiri-GUI-API#fill-effects) of the image, e.g. `{ effect = 'fill(blue) emboss()' }`, and `text` styles the label.|

|Method|Description|
|:-|:-|
|setImage(Path)|Replaces the image.  Raises an error if the image cannot be loaded, in which case the current image is retained.|
|setLabel(Label)|Replaces the label.  `nil` or an empty string removes it.|
|setTheme(Override)|Styles this icon instance.  `Override` is merged over the `icon` section of the theme, after the `theme` option.  Each call replaces the previous override, and `nil` removes it.  The override is kept when the window's theme changes through `setTheme()`.  The label is rebuilt, so a change to its font can change the size of the icon.|
|disable()|Disables the icon, which is drawn at half opacity and ignores input.|
|enable()|Re-enables the icon.|

The icon table exposes `viewport`, `image`, `label` and `disabled`.

## Input

`import 'gui/input'`

`gui.input({ Options... })`

Creates a text input box.  The box holds a single line of text unless `multiline` is set.

|Option|Description|
|:-|:-|
|target|Required.  The viewport that will contain the input box.|
|text|The initial text.|
|label|An optional text label.|
|labelPos|`left` (the default), `right`, `top` or `bottom`.  See [Labels](#labels).|
|labelWidth|The width of a side label's slot.  See [Labels](#labels).|
|labelAlign|`left` (the default), `centre` or `right`.  See [Labels](#labels).|
|placeholder|Text shown in the box while it is empty.|
|secret|If `true`, the text is hidden, e.g. for a password.  Cannot be combined with `multiline`.|
|multiline|If `true`, the box holds multiple lines of text.  See [Multi-line inputs](#multi-line-inputs).  This option can only be set on creation.|
|selectAll|If `true`, all initial text is selected.|
|readOnly|If `true`, the user cannot edit the text.  See also `setReadOnly()`.|
|disabled|If `true`, the input box is created in the disabled state.|
|maxLength|The maximum number of characters (not bytes) that the user can enter.  Edits that would exceed the limit are rejected.  In a multi-line box, the limit applies to the whole text and each line break counts as one character.|
|inputMask|A regular expression that restricts the text.  An empty string always passes.  When the mask is tested depends on `maskMode`.  In a multi-line box, the mask is tested against the whole text, including line breaks.|
|maskMode|`commit` (the default) or `keystroke`.  In `commit` mode, the mask is tested when the user presses Enter or the box loses the focus, and failing text reverts to the last text that passed.  In `keystroke` mode, every edit is tested and an edit that would produce non-matching text is rejected, so the mask must also match partial input, e.g. `^[0-9]*$` rather than `^[0-9]{4}$`.|
|events|Supported events are `activate`, `change`, `keypress`, `show`, `focus`, `lostFocus`, `cursorEntry`, `cursorExit`, `enable` and `disable` (see below).|
|theme|Overrides properties in the `input` section of the theme, e.g. `{ bkgd = { stroke = 'none' } }`.  The font and colour of the text are set through `text`, which holds font definition keys, e.g. `{ text = { face = 'Noto Sans Mono', style = 'Bold', size = '11pt', fill = 'rgb(255 0 0)' } }`.  The widget positions the text itself.  A multi-line box takes overrides for its scrollbar from `scrollbar`, e.g. `{ scrollbar = { thickness = 8 } }`.  The scrollbar sits against the inside of the border, with its track rounded to match the right-hand corners of `bkgd` and a `margin` that keeps the slider out of the rounded ends.|
|width|The width of the widget, including any `left` or `right` label.  If no width is given, the box is `gui.sizing.widget.width` wide and the widget adds the label reservation to it.|
|height|The height of the widget, including any `top` or `bottom` label.  The default is the box height, which is derived from the input font, plus the label reservation of a stacked label.  The text of a single-line box is centred vertically in the box.  A multi-line box is four lines high by default.|
|x, y, xOffset, yOffset|See [Placement](#placement).|

Event callbacks:

|Event|Description|
|:-|:-|
|activate|Receives `{ text, state }`.  `state` is `activated` when the user presses Enter (Ctrl+Enter in a multi-line box), which always reports, or `lost-focus` when the box loses the focus with text that differs from the last activation or `setText()`.|
|change|Receives `{ text }`, the proposed new text, after every user edit that passes `maxLength` and, in `keystroke` mode, `inputMask`.  Returning `false` rejects the edit and restores the previous text; any other return value accepts it.  `change` is also called when commit-time validation reverts the text.  It is not called for `setText()`.|
|keypress|Receives `{ qualifiers, value, unicode }` for each key press.  Return `KRES_HANDLED` to stop delivery to enclosing widgets and surface/global action handlers.|
|show, focus, lostFocus, cursorEntry, cursorExit, enable, disable|Receive no arguments.|

Moving the focus to the input box with Tab or Shift+Tab selects all of its text, so that typing replaces it.  Clicking the box places the caret at the pointer instead, and the selection is left unchanged when the window regains the focus.

The keys that the box edits with are consumed, so they do not reach enclosing widgets such as a [list view](#views): printable characters, the arrow keys, Home, End, Backspace, Delete, Insert, Ctrl+A and the clipboard keys, Enter in a multi-line box, and Enter or Ctrl+Enter when it activates the box.  Other keys, such as Tab, Page Up, Page Down and the function keys, continue to enclosing widgets and shortcuts.  Escape moves the focus to the parent viewport of the input widget, unless a `keypress` handler returns `KRES_HANDLED` for it.  Escape is not consumed, so an enclosing dialog still cancels on the same press.

|Method|Description|
|:-|:-|
|getText()|Returns the current text.  An empty box returns an empty string.|
|setText(Text)|Replaces the text.  The text is not subject to `inputMask`, `maskMode` or `maxLength`, and `change` is not called.  A multi-line box scrolls back to the top.|
|setReadOnly(ReadOnly)|Changes the read-only state.|
|setTheme(Override)|Styles this input instance.  `Override` is merged over the `input` section of the theme, after the `theme` option.  Each call replaces the previous override, and `nil` removes it.  The override is kept when the window's theme changes through `setTheme()`.  The font and the height of the box are not changed.|
|disable()|Disables the input box.|
|enable()|Re-enables the input box.|

The input table exposes `viewport`, `text` (the `VectorText` of the box) and `labelText` (the `VectorText` of the label, if there is one).  A multi-line box also exposes `page` and `scrollbar` (see below).

### Multi-line inputs

```lua
notes = gui.input({ target=viewport, width=300, multiline=true, placeholder='Notes',
   events = { activate = function(Event) saveNotes(Event.text) end } })
```

A multi-line box wraps its text to the width of the box.  Enter starts a new line and Ctrl+Enter activates the box, so that a form can still be submitted from the keyboard.  When the text is taller than the box, a vertical scrollbar appears and the mouse wheel scrolls the text.  The caret is kept in view as it moves, whether by typing, the arrow keys or the pointer.

The text is drawn on `page`, a viewport that is as tall as the text and moves within the box.  `scrollbar` is the [scrollbar](#scrollbar) of the page; call `scrollbar.scrollPage(X, Y)` to scroll programmatically.  A side label is aligned with the first line of the box.

## Menu

`import 'gui/menu'`

`gui.menu({ Options... })`

Creates a menu in its own surface, for use as a pop-up or as the drop-down of a [menubar](#menubar).  The menu is hidden until `show()` is called.

```lua
menu = gui.menu({
   popup = true,
   items = {
      { label='New File', icon='items/file_new', qualifier='CTRL', key='N', onActivate=newFile },
      { label='Open File', icon='office/documents', qualifier='CTRL', key='O', onActivate=openFile },
      { group='Recent' },
      { label='notes.txt', onActivate=openRecent }
   }
})

menu.show()
```

|Option|Description|
|:-|:-|
|items|Required.  The list of menu items (see below).  Available as `Menu.items`.|
|popup|If `true`, the menu opens at the pointer, takes the focus, handles its own keyboard navigation and shortcuts, and hides when it loses the focus.|
|relative|A viewport that the menu is positioned against.  `x` and `y` are then offsets from it.|
|x, y|The position of the menu.|
|target|The surface that will contain the menu.  Defaults to the desktop.|
|client|A viewport whose keyboard input is forwarded to a non-popup menu while it is visible.|
|hostScene|A `VectorScene` whose definitions, such as patterns referenced by `url()` fills, are made available to the menu.|
|events|An optional table containing `activate` and `highlight` callbacks (see below).  Both also apply to submenus.|
|prepare|A `function(Config)` that is called before the hidden menu is shown (see below).|
|showIcons|Set to `false` to hide item icons.|
|theme|A partial theme with the same section structure as `gui.themes`, e.g. `{ menu = { bkgd = { fill = 'url(#frame)' } } }`.  Only the `menu` section styles this widget; submenus inherit it.|

`events.activate` is a `function(Item)` called after the item's own `onActivate` callback.  `events.highlight` is a `function(Item)` called when a selectable item becomes highlighted.

Menu callbacks run with the menu that owns the item as their context, so `&&` refers to that menu.  `Item` is always the original item configuration.

A menu adopts the theme of the window that it belongs to, taken from the first of `relative`, the parent menu (for submenus), `hostScene` and `client` that is defined.  The theme is assigned to the menu's own scene, so anything drawn inside the menu uses it too.  A menu with none of these options uses the global default theme.

Each entry of `items` is a table with these keys:

|Key|Description|
|:-|:-|
|label|The text of the item.|
|id|An optional identifier, for use with the item methods.|
|icon|An optional icon to display beside the label.|
|disabled|If `true`, the item cannot be highlighted or activated.|
|checkable|If `true`, the item is a checkable leaf that toggles its `checked` state when it is activated.|
|checked|The state of a checkable item.  Defaults to `false`.|
|qualifier|Shortcut modifiers, joined with `+`: `CTRL` or `CONTROL`, `SHIFT`, `ALT`, and `CMD` or `COMMAND`, e.g. `CTRL+SHIFT`.  Case-insensitive.|
|key|The shortcut key: a letter, a digit, `F1` to `F20`, a named key such as `Home`, `Page_Up` or `Delete`, or punctuation such as `+` or `-`.|
|onActivate|A `function(Item)` that is called when the item is activated.|
|items|A list of items for a submenu.  The item then opens the submenu rather than activating.|
|prepare|A `function(Config)` for a submenu, called before it opens.|
|menu|An alternative way of declaring a submenu, as `{ menu = { label, icon, items, prepare } }`.|
|group|Creates a group heading in place of an item.  A heading has a `group` string and no `label`.|

Custom keys are permitted in item tables and are ignored by the menu.  Prefix them with `c_` to distinguish them from reserved keys.

### Preparation

Use `prepare` to refresh labels, disabled and checked states, shortcuts or the list of items before a menu opens.  The callback may edit `Config`, or replace `Menu.items` (`&items`) with a new list.  The menu rebuilds its content after the callback returns.  No return value is required.

```lua
gui.menu({
   items   = array<table> { { id='save', label='Save', onActivate=saveDocument } },
   prepare = function(Config)
      Config[0].disabled = not documentModified
   end
})
```

Preparation runs when `show()` opens a hidden menu, including through `toggle()` or a menubar.  It does not run during construction, when the menu is already visible, or for shortcut activation alone.  If the callback raises an error, the menu stays hidden and preparation is tried again the next time it opens.  Call `show()` rather than showing the menu's surface directly.  The rows of a menu are recreated by preparation, so do not retain references to them.

### Checkable items

Checkable items reserve a checkmark column after the widest label and before the shortcuts.  Icons remain to the left of the labels.  Checkmarks are shown even when `showIcons` is `false`.

Pointer, keyboard and shortcut activation all toggle the state once before `onActivate` is called, so read `Item.checked` to apply the new setting.  Activation closes the menu as normal, and the state persists when it is reopened.  Disabled items do not toggle.

```lua
{ id='grid', label='Show Grid', checkable=true, checked=false, qualifier='CTRL', key='G',
  onActivate=function(Item) print(f'Grid enabled: {Item.checked}') end }
```

If the application changes `checked` directly, the checkmark is updated the next time the menu is shown.

### Shortcuts

For menus attached to a [menubar](#menubar), `key` and `qualifier` invoke the item's callbacks while the hosting window has the focus.  This includes nested submenus and menus that have never been opened.  No separate keyboard handler is needed, and dispatch neither opens menus nor moves the focus.

Modifiers must match exactly: `CTRL+S` does not also match `CTRL+SHIFT+S`.  Either the left or right modifier key works, and lock keys such as Caps Lock are ignored.  `+` accepts Shift+Equals, the keypad Plus and the Plus key.  Disabled items, items in disabled submenus and items of disabled menubar entries are excluded.  If several enabled items declare the same shortcut, the first in menu order wins.  Bare F10 is reserved for activating the menubar.  An invalid key name or modifier token registers no shortcut.

Pop-up menus receive keyboard navigation and shortcuts through their own focused viewport.  The arrow keys navigate, Right opens a submenu, Left returns to the parent menu, Enter or Space activates the highlighted item, and Escape closes the current menu.

Other standalone menus do not listen for shortcuts.  A host can call `gui.findMenuShortcut(Config, Qualifiers, Code, Unicode)` from its own keyboard handler to find the path to a matching item, and pass a non-`nil` result to `menu.activateShortcut(Path)`.  This calls the same callbacks as ordinary activation, without showing the menu.

### Menu methods

|Method|Description|
|:-|:-|
|show()|Shows the menu, after preparing it if necessary.|
|hide()|Hides the menu and any open submenu.|
|toggle(TimeLapse)|Shows the menu if it is hidden, or hides it if it is visible.  A change is ignored if the menu changed state less than `TimeLapse` seconds ago (5 by default), which prevents a click from closing and reopening a menu.  Returns `1` when showing and `0` when hiding.|
|getItem(Reference)|Returns the configuration of the item identified by `Reference`, which is an item `id`, a label, a zero-based index or an item table.|
|selectItem(Reference)|Highlights an item.  Returns `false` if it cannot be highlighted.|
|setChecked(Reference, Checked)|Changes the state of a checkable item without calling any callbacks.  Returns `false` for an unknown or non-checkable item.|
|getChecked(Reference)|Returns the state of a checkable item, or `nil` for an unknown or non-checkable item.|
|activate(Reference)|Activates an item, or the highlighted item if `Reference` is `nil`.  Returns `false` if nothing was activated.|
|activateShortcut(Path)|Activates the item at the end of a path returned by `gui.findMenuShortcut()`.|
|step(Count)|Moves the highlight by `Count` items, skipping items that cannot be selected.|
|moveToEnd(Last)|Highlights the first selectable item, or the last if `Last` is `true`.|
|handleKey(Qualifiers, Code)|Applies a navigation key to the menu.  Returns `false` if the key was not used.|

`events.highlight` is called once for each change of highlight from pointer movement, keyboard navigation or `selectItem()`.  Moving over the same item again does not call it, and neither do disabled items, group headings or a cleared highlight.  For a submenu item, the context is the submenu that owns it.  Hiding and reopening a menu resets the highlight.

The menu table exposes `surface`, `visible`, `items`, `events`, `hItem` (the highlighted row) and `currentMenu` (the open submenu).

## Menubar

`import 'gui/menubar'`

`gui.menubar({ Options... })`

Creates a horizontal menu bar.  Each item is a label with an optional icon, and can open a [menu](#menu) or call a function.

```lua
gui.menubar({
   target = viewport,
   x = 0, y = 0, xOffset = 0,
   createItems = function(Bar)
      Bar.addItem(1, 'File', 'devices/harddisk', nil, {
         { label='New File', icon='items/file_new', qualifier='CTRL', key='N', onActivate=clicked },
         { label='Open File', icon='office/documents', qualifier='CTRL', key='O', onActivate=clicked },
         { label='Save File', icon='items/file_save', qualifier='CTRL', key='S', onActivate=clicked }
      })
      Bar.addItem(2, 'Edit', 'tools/edit', nil, {
         { label='Undo', icon='items/undo', qualifier='CTRL', key='Z', onActivate=clicked },
         { menu={ label='Clipboard', icon='items/clipboard',
             items={
               { label='Cut', icon='tools/cut', qualifier='CTRL', key='X', onActivate=clicked },
               { label='Copy', icon='tools/copy', qualifier='CTRL', key='C', onActivate=clicked },
               { label='Paste', icon='tools/paste', qualifier='CTRL', key='V', onActivate=clicked }
             }
           }
         }
      })
      Bar.addItem(3, 'Help', nil, function(ID, Name) showHelp() end)
   end
})
```

|Option|Description|
|:-|:-|
|target|Required.  The viewport that will contain the menubar.|
|createItems|Required.  A `function(Bar)` that adds the items by calling `Bar.addItem()`.|
|disabled|If `true`, the menubar is created in the disabled state.|
|x, y|The top-left position of the menubar.  Default to `0`.|
|xOffset|The distance from the right edge of the target.  Defaults to `0`.|
|theme|A partial theme matching `gui.themes`.  `theme.menubar` styles the bar; the sibling `theme.menu` styles its dropdowns and their submenus.|

The height of the menubar is determined by its font and margins.  Custom text fonts expand its height as needed.

For example, `theme = { menubar = { text = { fill = '#ffffff' } }, menu = { bkgd = { fill = '#202e40' } } }`
changes the bar's text and its dropdown backgrounds independently.  Both widgets accept the same override table.
Unspecified properties inherit the window theme.  Overrides apply during construction without modifying shared
themes or the supplied table; changing the table afterwards does not restyle existing widgets.

Menu `theme.menu` supports `bkgd`, `border`, `text`, `highlight`, and `icon`.  Menubar `theme.menubar` supports
`bkgd`, `text`, `highlight`, and `focus`.  These are partial vector property tables, except for menu `icon`, which
uses the icon theme string format.  Text overrides hold font definition keys such as `face`, `size`, `style` and `fill`; menu rows
and menubar hit regions accommodate custom fonts.

Existing standalone menu code using a flat override such as `theme = { bkgd = { fill = '#202e40' } }` must wrap it
in the menu section: `theme = { menu = { bkgd = { fill = '#202e40' } } }`.  Dropdown overrides belong in the sibling
`theme.menu` section, rather than `theme.menubar.menu`.

|Method|Description|
|:-|:-|
|addItem(ID, Label, Icon, Function, Menu, Prepare)|Adds an item and returns its table.  `ID` must be unique.  `Label` is the label, and `Icon` is an optional icon in the format `category/name`.  `Function` is an optional `function(ID, Label)` that is called when the item is chosen, or when its menu is opened by a click or key press.  `Menu` is the configuration of the item's [menu](#menu).  `Prepare` is an optional `prepare(Config)` callback for the menu; when it is given, `Menu` may be empty or `nil`.|
|removeItem(ID)|Removes an item.  Returns `false` if it does not exist.|
|setItemLabel(ID, Label)|Changes the label of an item and recalculates the layout.  Returns `false` if the item does not exist.|
|disableItem(ID)|Disables an item, closing its menu if it is open.|
|enableItem(ID)|Re-enables an item.|
|disable()|Disables the whole menubar.|
|enable()|Re-enables the menubar.|
|arrange()|Recalculates the layout.|
|setTheme(Override)|Styles this menubar instance.  `Override` is a partial theme in the same form as the `theme` option: `menubar` styles the bar and `menu` styles its menus.  It is merged after the `theme` option.  Each call replaces the previous override, and `nil` removes it.  The override is kept when the window's theme changes through `setTheme()`.  The items are laid out again, so their widths follow the new text style, but the height of the bar is not changed.  The item menus are recreated when they are next opened; an open menu is reopened with the same highlight, and open submenus are closed.|

### Keyboard

F10 moves the focus to the menubar.  While the menubar has the focus, Left and Right move between items, and Enter, Space or Down opens the highlighted item's menu.

Items receive Alt-letter mnemonics from the letters A to Z.  The first pass reserves the first capital letter of each label, with earlier items winning duplicates.  A second pass gives each remaining item the first free letter of its label, scanning from after its first capital and wrapping to the beginning.  Matching is case-insensitive, and punctuation and digits are skipped.  Items with no free letter have no mnemonic.  For example, `File`, `Format` and `Open` receive Alt+F, Alt+R and Alt+O.

Pressing the left Alt key with an assigned letter focuses the menubar and opens the item's menu, or calls its function if it has no menu.  Mnemonics take priority over menu shortcuts with the same Alt-letter binding, while unassigned letters still use normal shortcut lookup.  Ctrl, Shift or Command combined with Alt do not activate mnemonics.  Only the focused window handles them.

Adding, removing or renaming items recalculates the mnemonics.  Disabled items retain their letters but cannot be activated, which keeps the other assignments stable.  Once the menubar has been laid out, the item table returned by `addItem()` exposes its uppercase `mnemonic` letter, or `nil` if it has none.

## Panel

`import 'gui/panel'`

`gui.panel({ Options... })`

Creates a panel: a rounded card with a header row and a body viewport for the client's content.  The header shows a title on the left and meta text on the right, and can hold widgets in place of either, as well as action widgets at its right end.  Widgets registered with the panel are disabled while it is hidden or disabled, which takes them out of the tab order.

```lua
import 'gui/panel', 'gui/button', 'gui/slider'

rel = gui.panel({
   target = column, x = 6, y = 14, xOffset = 6, height = 136,
   title  = 'Relationship',
   meta   = 'vs base',
   events = {
      metaActivate = function() clearBase() end, -- Makes the meta clickable
      resize = function(Width, Height) relayoutRows(Width) end
   }
})

swap = gui.button({ target = rel.header, icon = 'layout/swap', tip = 'Swap colour with base',
   events = { activate = function() swapColours() end } })
rel.headerItem('trail', swap)

rel.addWidget(gui.slider({ target = rel.body, x = 0, xOffset = 0, y = 4 }))

rel.hide() -- The swap button and slider are disabled and leave the tab order
```

`examples/panel.tiri` demonstrates each feature, including a flush list.

|Option|Description|
|:-|:-|
|target|Required.  The viewport that will contain the panel.|
|title, meta|The header text.  Both default to an empty string.|
|header|Defaults to `true`.  Set to `false` for a plain card without a header, divider or header text.|
|truncate|`meta` (the default) or `title`: the header text that is shortened first when the header is too narrow.  See [Header layout](#header-layout).|
|padding|The inset of the body from the panel edges, as a table of pixel values: `{ left, right, top, bottom }`.  Each side is optional.  A missing side defaults to `gui.sizing.widget.margin`, or for a `flush` or scrolling panel to the border width at the left, right and bottom and `0` at the top.  `0` is permitted.  The table is copied, so it can be shared between panels.|
|flush|If `true`, the default padding places the body against the inside of the border at the left, right and bottom, and against the divider at the top.  Use it for a panel that is filled by a single area of interaction, such as a list view.  See [Flush panels](#flush-panels).|
|scroll|`vertical`, `horizontal` or `both`.  Makes the body scroll: see [Scrolling](#scrolling).|
|metaTip|Hover text for a clickable meta.  See [Clickable meta](#clickable-meta).|
|hidden|If `true`, the panel is created hidden.  No `hide` event is reported.|
|disabled|If `true`, the panel is created disabled.  No `disable` event is reported.|
|events|Supported events are `resize`, `metaActivate`, `show`, `hide`, `enable` and `disable`.  `resize(Width, Height)` receives the size of the body, and is called when the panel is first laid out and whenever its viewport changes size.  Defining `metaActivate` makes the meta clickable.  The other callbacks receive no arguments.|
|theme|Overrides properties in the `panel` section of the theme, e.g. `{ title = { fill = 'rgb(255 0 0)' }, headerHeight = 31 }`.  See [Theme tables](Tiri-GUI-API#theme-tables).|
|width, height|The size of the panel.  Defaults to `gui.sizing.widget.width * 2` by `gui.sizing.widget.width`.|
|x, y, xOffset, yOffset|See [Placement](#placement).|

The panel follows the size of its viewport.  Resize a panel by changing `viewport.width` or `viewport.height`, or stretch it with offsets; its background, divider and header follow.

Retain the returned table for as long as the panel is needed.  When it is garbage collected, the panel's viewport is freed with all of its content, its flash timer and tooltip are cancelled, and registered widgets get their own `enable()` and `disable()` methods back.

|Method|Description|
|:-|:-|
|setTitle(Text)|Changes the title.|
|setMeta(Text, Options)|Changes the meta.  `Options.prefix` and `Options.suffix` are added before and after `Text`, and are kept whole when the meta is shortened, e.g. `setMeta(name, { prefix = 'vs ', suffix = ' on panel' })`.  A call without `Options` removes any previous prefix and suffix.|
|flash(Text, Seconds)|Shows a message in the meta position, then restores the meta text or meta item.  `Seconds` defaults to `gui.interface.flashTime`.  A new flash replaces a running one.|
|headerItem(Slot, Widget)|Places a widget in the `lead`, `meta` or `trail` slot of the header, and registers it if it has `enable()` and `disable()` methods.  The widget must be created with `target = panel.header`.  A lead or meta item replaces any previous item in its slot.  Returns the widget.  Raises an error for a panel without a header.|
|removeHeaderItem(Widget)|Removes a widget from the header layout and unregisters it.  The title or meta text that it replaced is restored.  The widget is not freed.|
|relayout()|Lays out the header again.  Call it after a header item changes its own width, or after changing `events.metaActivate`.|
|addWidget(Widget)|Registers a widget.  Returns the widget, so it can wrap a constructor: `slider = panel.addWidget(gui.slider({ ... }))`.  Raises an error if the widget has no `enable()` and `disable()` methods.  See [Registration](#registration).|
|removeWidget(Widget)|Unregisters a widget and restores its own `enable()` and `disable()` methods.  The widget returns to the state last set by the client.  It is not freed.|
|widgets()|Returns an array of the registered widgets in registration order, which is normally the tab order.|
|show(), hide()|Changes the visibility of the panel.  The registered widgets are enabled or disabled to match.|
|enable(), disable()|Enables or disables the panel's registered widgets and its clickable meta.  The panel is not drawn differently.|
|bodySize()|Returns the width and height of the body.|
|innerCorners()|Returns the horizontal and vertical radii of the inside of the border, in pixels.|
|setTheme(Override)|Styles this panel instance.  `Override` is merged over the `panel` section of the theme, after the `theme` option.  Each call replaces the previous override, and `nil` removes it.  The override is kept when the window's theme changes through `setTheme()`.  The header is laid out again, but fonts, the header height, the divider height and the padding are not changed.|

|Field|Description|
|:-|:-|
|viewport|The panel's viewport.|
|header|The viewport of the header row, or `nil` if the panel has no header.  Use it as the `target` of header items.|
|body|The viewport for the client's content, below the divider and inset by `padding`.|
|padding|The padding of the body as a `{ left, right, top, bottom }` table, with the defaults filled in.  Read-only.|
|page, scrollbar|The scrolled page and its [scrollbar](#scrollbar).  Present only with the `scroll` option.|
|titleText, metaText|The `VectorText` objects of the title and meta.|
|bkgd, divider|The `VectorRectangle` objects of the background and the divider below the header.|
|headerFill|The `VectorRectangle` of the header fill, or `nil` if the theme does not define `header`, or if its fill is the same as the background's.  A theme change can create or remove it.|
|headerHeight|The height of the header in pixels, excluding the divider.|
|hidden, disabled|The current state of the panel.  Read-only; use the methods to change them.|
|metaTip|The hover text of a clickable meta.  Can be changed at any time.|
|events|The `events` table.  Callbacks can be added or replaced after creation.|

### Header layout

```
┌──────────────────────────────────────────────────────────────┐
│ [lead: title | item]       [meta: text | item] [trail items] │
├──────────────────────────────────────────────────────────────┤
│ body (inset by padding)                                      │
└──────────────────────────────────────────────────────────────┘
```

* **lead** is the title text, or a widget in its place.  It starts `headerPad` pixels from the left edge.
* **meta** is right-aligned text, or a widget in its place.  A meta widget starts `metaGap` pixels after the lead and is stretched over the remaining width.  The panel sets the width through the widget's `setWidth(Width)` method if it has one, or through `viewport.width` otherwise.
* **trail** widgets are placed from the right edge, `headerPad` pixels in, in the order that they were added, with `gui.sizing.widget.gap` between them.  The meta ends one gap to the left of the last trail widget.
* Header widgets are centred vertically.  Any table with a `viewport` field can be a header item, which includes every `gui` widget.
* The header height is the larger line height of the title and meta fonts, plus `gui.sizing.widget.margin`, so the header scales with the display density.  A header item that is taller than the header, such as a default [button](#button), is centred and overflows it.  `headerHeight` in the theme sets the height directly.
* The title's capitals are centred vertically, and the meta shares the title's baseline.

When the title and meta do not fit, with at least `metaGap` between them, the text named by `truncate` is shortened first with an ellipsis, then the other.  Text is cut at UTF-8 character boundaries.  A meta prefix or suffix is never shortened, and neither is a lead widget: with a lead widget, only the meta text is shortened.  With a meta widget, the title is shortened only if it does not fit on its own, and the widget takes the remaining width.

The header is laid out again when the panel is resized, when the title or meta changes, when a flash starts or ends, and when header items are added or removed.  A header item that changes its own width, such as a combobox whose label changes, does not notify the panel.  Call `relayout()` afterwards.

### Clickable meta

While `events.metaActivate` is defined, the meta text is clickable.  The click area covers the text with `gui.sizing.widget.margin` pixels on each side, and shows a hand cursor.  The `metaHighlight` style is applied to the meta while the pointer is over the area, and `metaTip` is shown in a [tooltip](#tooltip) after the pointer has rested there for 0.75 seconds.

A click activates the meta if the pointer moves less than four pixels between press and release.  Drags are ignored, and so are clicks while the panel is disabled.  The meta is not clickable while it is empty, while a meta widget replaces it, or during a flash.

The click area is updated when the header is laid out, so a client can make the meta clickable for a time by setting `panel.events.metaActivate` to a function or `nil`, then calling `relayout()`.

### Flash messages

`flash()` shows a short message, such as "copied", in the meta position.  The message is styled and shortened like the meta text, without the meta prefix or suffix.  A meta widget is hidden during the flash and shown again when it ends.  The panel manages the visibility of its meta widget while it is in the header.

### Registration

Registration lets a panel take its controls out of the tab order: the tab order skips disabled widgets, and the panel disables its registered widgets while it is hidden or disabled.  A registrable widget has `enable()` and `disable()` methods and a `disabled` field, as the button, combobox, icon, input, slider and toggle do.

* The panel keeps the state that the client asked for, separately from the widget's actual state.  The state is taken from the widget's `disabled` field when it is registered.
* A registered widget is enabled only when the client wants it enabled, the panel is visible and the panel is not disabled.
* `hide()` and `disable()` disable every registered widget.  `show()` and `enable()` re-enable only the widgets that the client wants enabled.
* While the panel suppresses a widget, a client call to the widget's `enable()` or `disable()` changes the wanted state and leaves the widget disabled.  The new state takes effect when the panel is shown or enabled.  To do this, the panel replaces the widget's `enable` and `disable` fields with its own functions until `removeWidget()` is called.
* The widget's `disabled` field reports its actual state, so it reads `true` while the panel suppresses the widget.
* The panel suppresses a widget by calling the widget's own `disable()`, so the widget's `disable` and `enable` events are reported.
* Registering a widget twice has no effect.  Registration does not change the tab order, and does not free widgets: registered widgets are children of the panel's viewports and are freed with them.

### Scrolling

With the `scroll` option, the body holds a clipping frame, and the frame holds `page`, which is scrolled by a [scrollbar](#scrollbar).  By default the body of a scrolling panel meets the inside of the border at the left, right and bottom, so the scrollbar sits against the border, and meets the divider at the top.  Where a bar meets a rounded corner of the border, its track is rounded to match and the slider is kept out of the rounded end.  This applies only while the body meets the border on both sides of the corner.  Create the content in `page`, inset it from the edges of the page as required, and set the page size in the scrolled directions.  The page fills the frame until then.

```lua
notes = gui.panel({ target = viewport, width = 300, height = 400, title = 'Notes', scroll = 'vertical' })
for i in {0 to 40} do
   notes.page.new('VectorText', { x = gui.sizing.widget.margin, y = (i + 1) * 20, string = f'Note {i + 1}' })
end
notes.page.height = (40 * 20) + 6
```

`scroll = 'both'` creates both bars.  The frame is available as `scrollbar.view`.  The panel styles the bars with the scrollbar's `setTheme()`, so an override that the client sets on `panel.scrollbar` is replaced when the panel's theme changes.

### Flush panels

A flush panel is intended to be filled by a single area of interaction, such as a list view, whose own scrollbar should meet the panel's border.  `flush = true` changes the default padding to place the body against the inside of the border at the left, right and bottom, and against the divider at the top.  The `padding` option overrides individual sides, e.g. `padding = { top = 4, bottom = 4 }`.  Without a header, the default top padding of `0` places the body against the top of the panel, over the border.  The header keeps its normal insets.

```lua
files = gui.panel({ target = viewport, width = 300, height = 260, title = 'Files', flush = true })
gui.listView({ target = files.body, borderless = true, scrollDirection = 'vertical', items = fileItems })
```

With a small padding, an opaque client area can cover the rounded corners of the background, which a flush panel does by default at the bottom.  A padding of at least the radius returned by `innerCorners()` avoids this.

The corner radius of a panel is relative to its header height `h`, not to the size of the panel.  A percentage `cornerX` or `cornerY` in the panel theme, such as the standard `'7%'`, is applied to `sqrt(h * h)`, and a number is a fixed radius in pixels.  A panel without a header uses the height that its header would have, so panels with and without headers have matching corners.

A flush panel can also use `scroll`, in which case the frame fills the flush body.

## Scrollbar

`import 'gui/scrollbar'`

`gui.scrollbar({ Options... })`

Adds scrollbars that move a page of content within a view.

```lua
view = target.new('VectorViewport', { x=0, y=0, xOffset=0, yOffset=0, overflow='hidden' })
page = view.new('VectorViewport', { x=0, y=0, width=800, height=2000 })
gui.scrollbar({ target=target, view=view, page=page })
```

|Option|Description|
|:-|:-|
|target|Required.  The viewport that will contain the scrollbars.  It must not be the view.|
|view|Required.  A viewport within `target` that displays part of the page.  Its `overflow` must be `hidden`, and its `xOffset` and `yOffset` must be `0`.  The scrollbar sets the view's offsets to make room for the bars.|
|page|Required.  A child of `view` that holds the content.  The scrollbar moves the page to scroll it, so give it a fixed width and height.|
|direction|`vertical` or `horizontal` to create only one scrollbar.  `all` or `nil` creates both.|
|theme|Overrides properties of the complete theme, e.g. `{ scrollbar = { thickness = 10 } }`.  The bars read `scrollbar_v` or `scrollbar_h`, falling back to `scrollbar`.  A bar's `bkgd` style is applied to its track, and `margin` keeps the slider that many pixels from each end of the track, e.g. to avoid the rounded corners of `{ bkgd = { rounding = { 0, 0, 5, 5, 5, 5, 0, 0 } }, margin = 5 }`.  A `{ Start, End }` pair sets the top or left end and the bottom or right end separately, e.g. `margin = { 0, 5 }`.|

A scrollbar is hidden while the page fits within the view.  The bars respond to dragging, clicks on the track (which move by most of the view), and the mouse wheel over the page.  Horizontal wheel movement scrolls horizontally.

|Method|Description|
|:-|:-|
|scrollPage(DeltaX, DeltaY)|Moves the page by `(DeltaX, DeltaY)` pixels, within the limits of the view.|
|keyPress(Qualifiers, Code)|Applies a key press from the client's keyboard subscription.  Returns `true` if the key was used.  The arrow keys scroll by a line, Page Up and Page Down by most of the view, and Home and End move to the start or end of the page.  Keys with Ctrl, Alt or Command are not used.|
|setFixedPageSize(Width, Height)|Sets a fixed page size.|
|setDynamicPageSize(NominalWidth, MinWidth, Height)|Sets dynamic page mode, in which the page width expands to the width of the view.  `NominalWidth` declares the length of the longest content, and `MinWidth` is optional.  Dynamic mode is not compatible with horizontal scrolling.|
|changeViewport(View, Page)|Replaces the view and page.  The subscriptions held on the previous view and page are released.|
|setTheme(Override)|Styles this scrollbar instance.  `Override` is merged over the complete theme, after the `theme` option, and has the same form.  Each call replaces the previous override, and `nil` removes it.  The override is kept when the window's theme changes through `setTheme()`.  The bar thickness is not changed.|

The scrollbar table exposes `hbar` and `vbar`, the state of the horizontal and vertical bars.  Each has a `viewport` field that refers to the bar's viewport.  The `viewport` field of the scrollbar table refers to the vertical bar's viewport, or to the horizontal bar's if there is no vertical bar.

## Slider

`import 'gui/slider'`

`gui.slider({ Options... })`

Creates a horizontal or vertical slider that selects a value from a range.

```lua
gui.slider({
   target = viewport,
   label  = 'Volume:',
   value  = 0.8,
   min    = 0,
   max    = 1,
   step   = 0.05,
   events = {
      activate = function(Value)
         print('Slider value: ' .. Value)
      end
   }
})
```

|Option|Description|
|:-|:-|
|target|Required.  The viewport that will contain the slider.|
|min|The minimum value.  Defaults to `0`.|
|max|The maximum value.  Defaults to `1`.  Must be greater than `min`.|
|value|The initial value, snapped to the nearest step.  Defaults to the midpoint of the range.|
|step|The interval between selectable values, counted from `min`.  User input and `setValue()` snap to the nearest step, and `max` is always selectable even if the range is not a multiple of the step.  Defaults to `0`, which permits any value.|
|increment|The change for one arrow key press or wheel event.  Defaults to `step`, or one percent of the range if `step` is `0`.  Unlike `step`, the increment does not snap values, so a continuous slider can have a coarse keyboard and wheel increment.  Values set by the increment are still snapped to `step`.|
|orientation|Set to `vertical` for a vertical slider.  Defaults to horizontal.|
|label|An optional label.  Vertical sliders rotate the text to read from bottom to top.|
|labelPos|`left` (the default), `right`, `top` or `bottom`.  See [Labels](#labels).  Sliders also accept `in-min` and `in-max`, which draw the label inside the track (see [Inside labels](#inside-labels)).|
|labelWidth|The width of a side label's slot.  For a rotated label on a vertical slider, it defaults to the label's line height.  See [Labels](#labels).|
|labelAlign|`left` (the default), `centre` or `right`.  See [Labels](#labels).  Rotated labels on vertical sliders align their line within the slot, and a centred `top` or `bottom` rotated label is centred on the track.|
|valuePos|Shows the value as text: `in-min`, `in-centre`, `in-max`, `out-min`, `out-centre` or `out-max` (see below).  Defaults to `nil`, which shows no value.|
|valueWidth|The length in pixels reserved for value text at either end of the track, i.e. `out-min` and `out-max`.  Defaults to the length of the widest value in the range.  Sliders that share a `valueWidth` have equal track lengths regardless of their ranges.  Text longer than `valueWidth` is not clipped and extends away from the track.|
|valueFormat|A function `valueFormat(Value)` that returns the value text, for values that are not shown as plain numbers, e.g. a playback time.  Defaults to `nil`, which shows the value with the precision of `step`.  The space reserved for outside text is measured from the text for `min` and `max`.  If the text depends on something other than the value, call `refreshValue()` when it changes.|
|ticks|Tick marks (see below).|
|tickPos|The side of the track for tick marks: `end` (the default) below a horizontal track or to the right of a vertical track, `start` for the opposite side, or `both`.  Tick space is reserved within explicit widget dimensions; default dimensions expand to fit it.|
|thickness|The breadth of the track in pixels, i.e. its height when horizontal.  The track is centred across the widget if the widget is broader.  The default is derived from the widget font.|
|thumbSize|The breadth of the thumb across the track, in pixels or as a percentage of `thickness`, e.g. `'150%'`.  Defaults to `'100%'`.  Values above 100% give a thumb that is larger than the track.|
|thumbLength|The length of the thumb along the track, in pixels or as a percentage of `thickness`.  Defaults to `thumbSize`, giving a square thumb.  Combine with `thumbSize` for a rectangular thumb, e.g. `thumbSize=18, thumbLength=8`.|
|anchored|If `true`, the thumb's minimum end is anchored to the minimum end of the track, i.e. the left of a horizontal slider or the bottom of a vertical slider, and the thumb's length grows with the value, giving a filled bar.  Dragging resizes the thumb instead of moving it.  Input and values are otherwise unchanged, so the value at the thumb's maximum end is the same as for a moving thumb, and a click on the thumb starts a drag instead of moving the value to the pointer.|
|keyboard|Set to `false` to disable keyboard input.  The slider is then excluded from the tab order, which suits interfaces whose own key bindings use the arrow keys.|
|disabled|If `true`, the slider is created in the disabled state.|
|events|Supported events are `activate`, `press`, `show`, `focus`, `lostFocus`, `enable` and `disable`.  `activate` receives the new value.  `press` is called when the user presses the pointer on the track or thumb of an enabled slider, before a click moves the value or a drag begins, e.g. to pause playback that the slider follows.  The other callbacks receive no arguments.|
|theme|Overrides properties in the `slider` section of the theme, e.g. `{ slideFill = { fill = 'black' } }`.  The thumb is styled by `slideFill` or `thumbFill` according to the `style` option.  Tick marks are styled by the `tick` set, e.g. `{ tick = { stroke = 'white', opacity = 1 } }`.  Set `overhang = true` for a thumb that overhangs the ends of the track: the thumb centre travels the full length of the track, which is inset from the widget by half the thumb length so that the thumb stays within the widget.  Tick marks and track clicks follow the thumb centre as usual.  By default the thumb is kept within the track.|
|width|The width of the widget in pixels or as a percentage, including the label.  Without a label, defaults to 100 pixels for horizontal sliders, or to the larger of `thickness` and the thumb size for vertical sliders.  Omit when using `x` and `xOffset` to stretch the widget.|
|height|The height of the widget, including the label.  Without a label, defaults to the larger of `thickness` and the thumb size for horizontal sliders, or to 100 pixels for vertical sliders.  Omit when using `y` and `yOffset` to stretch the widget.|
|x, y, xOffset, yOffset|See [Placement](#placement).|

### Ticks

`ticks` accepts these forms:

- `true` draws one tick per `step`, and requires `step` to be greater than `0`.
- A number draws a tick at every interval of that size, counted from `min`.
- `{ major=25, minor=5 }` draws long major ticks and shorter minor ticks.  `minor` is optional and must be smaller than `major`.  A minor tick that coincides with a major tick is drawn once.
- An `array<double>` draws ticks at those values only.  Values outside the range are ignored.

Interval ticks always include `min` and `max`, even if the range is not a multiple of the interval.  Ticks are a visual scale only and do not affect snapping, which follows `step`; set `step` to the tick interval if the value should land on ticks.  If ticks would be closer than 4 pixels, minor ticks are dropped and then every Nth major tick is drawn, keeping both ends.

### Value text

Inside positions (`in-*`) draw the value over the track and thumb.  Outside positions (`out-*`) reserve space within the widget dimensions; default dimensions expand to fit it.  The minimum end is the left of a horizontal slider and the bottom of a vertical slider, and `out-centre` appears below a horizontal track or to the right of a vertical track.  The text follows the orientation of the slider: on a vertical slider it is rotated to read up the track, in the same way as the label.  For inside and `out-centre` positions, default dimensions expand along the track to fit the widest value.  If a fixed track is too short or too narrow for inside text, the text is scaled down with a transform to fit; its font size is unchanged.

The number of decimal places is the number needed to write `step`, `min` and `max` exactly, up to ten.  Continuous sliders (`step=0`) use two decimal places.  The text is updated before `activate` is called, including for programmatic changes while the slider is disabled.

### Inside labels

`labelPos='in-min'` and `labelPos='in-max'` draw the label over the minimum or maximum end of the track, in the same way as inside value text.  The label has no slot, so `labelWidth` and `labelAlign` do not apply, although they are still validated.  The label is drawn in front of the thumb and behind any value text, and it does not intercept input.

An inside label can be combined with inside value text at the other end of the track or in its centre, e.g. `labelPos='in-min', valuePos='in-max'`, or with any outside value position.  Setting `labelPos` and `valuePos` to the same end, e.g. both `in-min`, raises an error.

Default dimensions expand along the track so that the label and any inside value text fit at full size without overlapping.  A centred value is kept clear of the label on both sides.  If a fixed track is too short or too narrow, the label and value are scaled down together; the scale is based on the widest value, so the label size does not change with the value.

```lua
gui.slider({ target=viewport, width=270, min=0, max=10, step=0.1, label='Gain', labelPos='in-min', valuePos='in-max' })
```

### Slider input

The arrow keys move the value by one increment, and Home and End move it to `min` and `max`.  On a slider with ticks, Page Up and Page Down move to the next drawn tick in that direction, still snapped to `step`, or to `max` or `min` if no tick remains.  Without ticks they move ten increments.

Rolling the wheel up increases the value and rolling it down decreases it, by one increment per wheel event.  The size of the reported movement is ignored because display drivers scale it differently.  Horizontal wheel movement adjusts horizontal sliders, with movement to the right increasing the value.

A click on the track moves the thumb to the pointer.  Dragging follows the pointer even when an ancestor scales the slider, for example through a view box.

|Method|Description|
|:-|:-|
|setValue(Value, Silent)|Sets the value after clamping it to the range and snapping it to the nearest step.  `activate` is called only if the value changes and `Silent` is not `true`.  Use a silent update to reflect external state, such as a playback position, without feeding it back to the client.|
|setRange(Min, Max)|Changes the range.  The current value is clamped and snapped to the new range, and tick marks are regenerated.|
|refreshValue()|Redraws the value text.  `setValue()` redraws it only when the value changes, so call this when the text from `valueFormat` changes for the same value.|
|setTicks(Ticks)|Replaces the tick specification, using any form accepted by `ticks`.  Pass `nil` to remove the ticks and release their space.|
|disable()|Disables the slider, which then ignores pointer and keyboard input.|
|enable()|Re-enables the slider.|
|setTheme(Override)|Styles this slider instance.  `Override` is merged over the `slider` section of the theme, after the `theme` option.  Each call replaces the previous override, and `nil` removes it.  The override is kept when the window's theme changes through `setTheme()`.  The size of the track and thumb, the fonts and the layout are not changed, so a change to `overhang` has no effect.|

The slider table has these readable fields:

|Field|Description|
|:-|:-|
|value|The current value.|
|min, max|The range.|
|step|The interval between selectable values, or `0` if any value is permitted.|
|increment|The configured increment, or `nil` for the default.  Can be changed at any time.|
|orientation|`V` for a vertical slider, otherwise `H`.|
|thickness|The breadth of the track in pixels.|
|thumbSize, thumbLength|The thumb size as configured.  `thumbLength` is `nil` if it follows `thumbSize`.|
|ticks, tickPos|The tick specification as configured, and the side that carries the ticks.|
|disabled, hasFocus|The current state of the widget.|
|events|The event callbacks.  They can be changed at any time.|
|viewport|The viewport of the widget.|

## Toggle

`import 'gui/toggle'`

`gui.toggle({ Options... })`

Creates an on/off toggle, drawn as a checkbox with a label.

The `gui/checkbox` package and `gui.checkbox()` remain available for backwards compatibility.  They pass all options to `gui.toggle()` and return the same interface.  New code should use `gui/toggle`.

|Option|Description|
|:-|:-|
|target|Required.  The viewport that will contain the toggle.|
|label|An optional label.  A click on the label changes the state, as a click on the box does.|
|labelPos|`right` (the default), `left`, `top` or `bottom`.  See [Labels](#labels).|
|labelWidth|The width of a side label's slot.  A toggle with a `left` label and the same `labelWidth` as other widgets starts its box at the same position as their bodies.  See [Labels](#labels).|
|labelAlign|`left` (the default), `centre` or `right`.  See [Labels](#labels).  The slot of a `top` or `bottom` label is as wide as the wider of the box and the label text, not the whole widget.|
|value|The initial state: `true` for on, or `false` for off (the default).  Legacy numeric `1` and `0` are also accepted and converted to booleans.  Other values are rejected.|
|disabled|If `true`, the toggle is created in the disabled state.|
|events|Supported events are `activate`, `show`, `focus`, `lostFocus`, `enable` and `disable`.  The callbacks receive no arguments; read the new state in `activate` as `&value`.|
|theme|Overrides properties of the complete theme, e.g. `{ input = { bkgd = { fill = 'white' } } }`.|
|width|The width of the widget, including the label.  By default the width fits the box and label, or the box alone if there is no label.  The box and label are always placed together from the left of the widget, so any extra width, including that of a toggle stretched with `x` and `xOffset`, is clickable space after them.|
|height|The height of the widget, including any `top` or `bottom` label.  The box is a square of the height that remains after the label, and its checkmark scales with it.  The default is the box height, which is derived from the widget font, plus the label reservation of a stacked label.|
|x, y, xOffset, yOffset|See [Placement](#placement).|

The toggle changes state on a click, or on Enter or Space while it has the focus.  It is styled by the `input` section of the theme, and its label by `widget.text`.

|Method|Description|
|:-|:-|
|setState(State)|Sets the boolean `value`, updates the checkmark and schedules a redraw.  `State` must be a boolean.  Does not call `activate`, and works while the toggle is disabled.|
|setTheme(Override)|Styles this toggle instance.  `Override` is merged over the complete theme, after the `theme` option, and has the same form, e.g. `{ input = { bkgd = { fill = 'white' } } }`.  Each call replaces the previous override, and `nil` removes it.  The override is kept when the window's theme changes through `setTheme()`.|
|disable()|Disables the toggle.|
|enable()|Re-enables the toggle.|

The toggle table exposes `value` (the current boolean state), `viewport` and `labelText` (the `VectorText` of the label, if there is one).  Use `setState()` to change the state so that the checkmark stays synchronised.  The label was previously exposed as `text`.

Disabled toggles ignore pointer and keyboard activation.  Disabling an ancestor vector also blocks input to the toggle.  User activation updates `value` and the checkmark before calling `activate`; read the state as `&value`, without comparing it to numeric `1`.

## Toolbar

`import 'gui/toolbar'`

`gui.toolbar({ Options... })`

Creates a bar of items, typically shown as icons.  Each item calls a function when it is chosen.

```lua
tbar = gui.toolbar({
   target = viewport,
   x = 0, y = 0, xOffset = 0,
   createItems = function(Bar)
      Bar.addGroup(1, 'Navigation', 2)
      Bar.addItem(2, 'Root', 'Root Directory', 'devices/harddisk', itemCallback)
      Bar.addItem(3, 'Parent', 'Parent Folder', 'arrows/arrow_nw', itemCallback)
      Bar.addGroup(4, 'Clipboard', 3)
      Bar.addItem(5, 'Cut', 'Cut', 'tools/cut', itemCallback)
      Bar.addItem(6, 'Copy', 'Copy', 'tools/copy', itemCallback)
      Bar.addItem(7, 'Paste', 'Paste', 'tools/paste', itemCallback)
   end
})
```

|Option|Description|
|:-|:-|
|target|Required.  The viewport that will contain the toolbar.|
|createItems|Required.  A `function(Bar)` that adds the items with the methods below.|
|orientation|`horizontal` or `vertical`.  Defaults to `vertical` if both `y` and `yOffset` are given, otherwise `horizontal`.|
|x, y|The top-left position of the toolbar.|
|xOffset, yOffset|Offsets from the right and bottom edges of the target.|
|width, height|An explicit length for a horizontal or vertical toolbar.  Without an offset or explicit length, the length fits the items.  The breadth is always set by the size of the items.|
|flush|If `true`, the toolbar is drawn without rounded corners or group margins, and groups are replaced by breaks, so that it sits flush against the edges of its container.|
|cellMargin|The space around each item, in pixels.  Defaults to `6`.|
|groupMargin|The margin around groups, in pixels.  Defaults to `6`.|
|theme|Overrides properties of the complete theme.  The toolbar reads the `toolbar` section, e.g. `{ toolbar = { iconSize = 32, icon = 'fill(orange) emboss()' } }`.  The hover fill is `button.highlight.fill`, and selected items are filled with `palette.prime`.|

The size of the icons, and therefore of the toolbar, is the `iconSize` of the theme's `toolbar` section.  Icons are styled by its `icon` [fill effect](Tiri-GUI-API#fill-effects), and highlighted icons by `iconHighlight`.

|Method|Description|
|:-|:-|
|addItem(ID, Label, Tip, Icon, Function)|Adds an item.  `ID` is a unique number.  `Label` is shown if the item has no icon.  `Tip` is optional text that is shown in a [tooltip](#tooltip) when the pointer rests on the item.  `Icon` is an optional icon in the format `category/name`.  `Function` is a `function(Bar, Item)` that is called when the item is chosen.|
|addGroup(ID, Name, Span)|Starts a group that frames the next `Span` items.  To group Cut, Copy and Paste items under "Clipboard", call `addGroup()` with a `Span` of `3`, then add the three items.|
|addBreak()|Inserts a visual break after the last item.|
|disableItem(ID)|Disables an item.|
|enableItem(ID)|Re-enables an item.|
|selectItem(ID, Exclusive)|Draws an item with the selected background to show that it is active.  If `Exclusive` is `true`, other selected items are deselected.  Raises `ERR_Search` if the item does not exist.|
|deselectItem(ID)|Reverses `selectItem()`.  Raises `ERR_Search` if the item does not exist.|
|applySticker(ID, Content)|Adds a small badge to the corner of an item.  A number from 0 to 9 is printed in the badge, a larger number shows a plus sign, and a negative number is ignored.  A string shows its first character.  `nil` gives an empty badge.|
|removeSticker(ID)|Removes the badge from an item.|
|setTheme(Override)|Styles this toolbar instance.  `Override` is merged over the complete theme, after the `theme` option, and has the same form, e.g. `{ toolbar = { bkgd = { fill = 'white' } } }`.  Each call replaces the previous override, and `nil` removes it.  The override is kept when the window's theme changes through `setTheme()`.  The icons are rebuilt and the items are laid out again, but `iconSize` is not changed, so the breadth of the toolbar stays the same.|

An item is chosen by a click, or by Enter or Space while the toolbar has the focus.  The arrow keys move between items.

The toolbar table exposes `viewport`, the viewport of the toolbar.

## Tooltip

`import 'gui/tooltip'`

`gui.tooltip({ Options... })`

Shows a short message beside the pointer.  The tooltip is shown immediately and disappears when the pointer moves by more than a few pixels or a button is pressed.  To show a tooltip when the pointer rests on a viewport, use [`gui.hoverTip()`](#hover-tips) instead.

|Option|Description|
|:-|:-|
|text|The text to display.  Text wider than `maxWidth` is word-wrapped, and line breaks are preserved, so a blank line (`\n\n`) can separate paragraphs.|
|target|Optional viewport that the tooltip describes.  It selects the theme and the monitor.|
|maxWidth|The maximum width of the tooltip in pixels, including padding.  Defaults to 360.|
|theme|Replaces the `tooltip` section of the theme.|

Only one tooltip can be displayed at a time.  `gui.tooltip()` returns `nil` if another tooltip is still on display, or if there is no pointer, e.g. before any display has been shown or in headless mode.

The tooltip is positioned above the pointer, or below it if there is no room, and is kept within the monitor of the target.  The returned table exposes `surface`, the tooltip's surface.  Retain the table for as long as the tooltip is needed, because the tooltip is removed when the table is garbage collected.

```lua
self.tip = gui.tooltip({ target = Viewport, text = 'Save the document' })
```

### Hover tips

`gui.hoverTip({ Options... })`

Shows a tooltip when the pointer rests on a viewport.  The delay starts when the pointer enters the target and is cancelled when the pointer leaves it or a button is pressed.  [Buttons](#button) and [toolbars](#toolbar) use it for their `tip` text.

|Option|Description|
|:-|:-|
|target|The viewport to watch.  Required.|
|text|The text to display, or a function that returns it.  A function is called when the delay expires, so the text can follow the state of the target.  Nothing is shown if the text is `nil` or empty.|
|delay|Seconds that the pointer must rest on the target.  Defaults to 0.75.  A delay of 0 shows the tooltip as soon as the pointer enters.|
|maxWidth|Passed to `gui.tooltip()`.|
|theme|Passed to `gui.tooltip()`.|

The returned table has the following fields and methods.  The `text` and `delay` fields can be changed at any time.

|Name|Description|
|:-|:-|
|start()|Starts the delay, or restarts it if it is running.  Use this when the content under the pointer changes, e.g. when the pointer moves to another toolbar item.|
|cancel()|Stops the delay and removes the tooltip if it is displayed.|
|show()|Shows the tooltip immediately.|
|free()|Stops watching the target.|
|tooltip|The displayed tooltip, or `nil`.|

The target's input subscription holds the returned table, so the hover tip lasts as long as the target and the table doesn't need to be retained.

```lua
gui.hoverTip({ target = viewport, text = function() return glStatus end })
```

## Window

`import 'gui/window'`

`gui.window({ Options... })`

Creates a window with its own surface, scene and theme.  The window is hidden until `show()` is called.  The returned table is tracked as a resource: if every reference to it is cleared, the window is closed during garbage collection.

```lua
import 'gui/window'

win = gui.window({ title = 'Editor', insideWidth = 640, insideHeight = 480, minWidth = 320, minHeight = 240 })
viewport = win.clientViewport()
win.show(true)
processing.sleep()
```

|Option|Description|
|:-|:-|
|title|The text of the titlebar.  Defaults to `Window`.|
|icon|The icon of the host window, shown in the taskbar and task switcher.  `category/name` refers to the `icons:` volume, and a path with a volume is used as-is.|
|width, height|The size of the window, including the frame.  Default to 600 and 400.|
|insideWidth, insideHeight|An alternative to `width` and `height` that defines the size of the client area.|
|x, y|The position of the window.  By default it is placed 10% of the way into the space of the monitor.|
|minWidth, minHeight|The minimum size of the client area.|
|maxWidth, maxHeight|The maximum size of the client area.|
|zoom|Enables the window zoom keys and reserves them from widget and menu shortcuts.  Defaults to `true`.  `false` disables the keys; the zoom methods remain available.|
|aspectRatio|If `true`, resizing keeps the proportions of `minWidth` and `minHeight`.  A minimum that is not fully specified takes the window's proportions, and defaults to a quarter of the window's size.|
|themeName|The name of the base theme for the window.  Defaults to `gui.theme`.  See [Window themes](#window-themes).|
|theme|Overrides properties of the complete theme for this window, e.g. `{ window = { bkgd = { fill = 'white' } } }`.  The overrides apply to the window's widgets and to the popups that it opens.|
|events|Supported events are `show`, `hide`, `focus`, `lostFocus`, `close`, `maximise`, `rebuild` and `zoom`.  The callbacks receive no arguments, except `rebuild`, which receives the window and the new theme table (see `setTheme()`), and `zoom`, which receives the new zoom level.  If `close` returns `true`, the window stays open.|
|quit|If `true` (the default), closing the window sends a quit message to the application.  Set to `false` for secondary windows and dialogs.|
|modal|If `true`, the window is modal.|
|popOver|Keep the window in front of this surface.  A window table is also accepted.|
|parent|The surface that will contain the window.  Defaults to the desktop.  A window table is also accepted.|
|stickToFront|If `true`, the window stays in front of other windows.|
|maximise|Set to `true` to enable `maximise()`.  Fixed-size windows cannot be maximised.|
|presence|The `SPT` presence of the host window, e.g. `SPT_NONE`.  Defaults to `SPT_HOST`.|
|composite|If `true`, the window's surface is composited.|
|noMargins, borderless|If `true`, the window has no frame margins and `margins` is zero.|
|enableControllers|If `true`, the window grabs game controller input.|
|dragDrop|If `true`, drag and drop operations that are dropped on the window are delivered to the registered viewport under the pointer, such as a view created with `dragDrop=true`.  Viewports register by setting their `dropTarget` field.|

|Method|Description|
|:-|:-|
|show(Centre)|Shows the window.  If `Centre` is `true`, the window is first centred over its `popOver` surface, its parent, or the monitor.|
|hide()|Hides the window.|
|clientViewport(Options)|Returns the viewport for the window's content, creating it on the first call with any `VectorViewport` `Options`.  It fills the window and preserves its aspect ratio by default.|
|setTitle(Title)|Changes the window title.|
|setZoom(Level)|Applies a positive, finite zoom level, clamped to the window's limits.  Invalid levels raise `ERR_Args`.  See [Window zoom](#window-zoom).|
|zoomIn(), zoomOut()|Multiply or divide the current zoom by 1.25, stopping at the limits.|
|resetZoom()|Restores a zoom of 1, subject to the current limits.|
|setTheme(Theme, Rebuild)|Replaces the window's theme with the complete theme table `Theme`.  See [Window themes](#window-themes).|
|getSize()|Returns the position and size of the window, including the frame, as `{ x, y, width, height }`.|
|getClientSize()|Returns the position and size of the client area as `{ x, y, width, height }`.|
|resize(X, Y, Width, Height)|Changes the position and size of the window, including the frame.  `nil` values are unchanged.|
|resizeClientArea(Width, Height)|Changes the size of the client area.  `nil` values are unchanged.|
|sizeHints(MinWidth, MinHeight, MaxWidth, MaxHeight, EnforceAspect)|Changes the size limits of the window.|
|maximise()|Maximises the window, if `maximise` is enabled.|
|moveToBack()|Moves the window behind other windows.|
|moveToFront()|Moves the window in front of other windows.|
|parentSize()|Returns the width and height of the monitor that hosts the window.|

The window table has these readable fields:

|Field|Description|
|:-|:-|
|surface|The window's surface.|
|scene|The window's `VectorScene`.|
|viewport|The top-level viewport of the scene, which contains the window background.|
|theme|The theme table of the window.  `setTheme()` replaces it.|
|margins|The recommended gaps around content, as `{ left, top, right, bottom }`.  `6` on each side unless `noMargins` or `borderless` is set.|
|client|The size of the host frame on each side, as `{ left, top, right, bottom }`.|
|title|The current title.|
|zoom|The current zoom level, initially 1.  Read-only by convention; change it through the zoom methods.|

### Window zoom

By default Ctrl+Plus (including Ctrl+= and keypad Plus), Ctrl+Minus and Ctrl+0 zoom the window in, out and back to its original scale.  Key repeat is accepted.  Alt and Command exclude a combination, leaving Ctrl+Alt available for AltGr input.  These keys use native keyboard reservations while zoom is enabled: ordinary vector, surface and global action handlers cannot act on them.  Menu items can display their shortcut labels and still activate when clicked.  A focused popup reserves the same combinations without forwarding them to the window; close it before zooming.

With `aspectRatio=true`, zoom resizes both sides of the window by the same factor, preserving its centre where possible and keeping the frame on its monitor.  The minimum and maximum client dimensions and available monitor space bound the zoom.  Reset restores the client size recorded at construction.  Resizing with the handles updates `zoom` as the current client width divided by the original width.  Zoom requests are ignored while the display reports `SCR_MAXIMISE`.

Other windows keep their surface size and zoom through a view box on `window.viewport`.  Content reflows within a logical area of `surface.width / zoom` by `surface.height / zoom`.  The logical area stays within the window's minimum and maximum dimensions, and zoom stays between 0.25 and 4.  A step crossing a limit stops at that limit.  A fixed-size window whose minimum and maximum dimensions are equal therefore stays at 1.  Once created, this view box follows every surface resize, including at 1; shrinking a zoomed window can reduce the zoom to preserve the minimum logical area.  An application's client view box and background `resizeEvent` are preserved.

`events.zoom(Level)` runs in the window context after the zoom changes through a key, method or surface resize.  A request that leaves the zoom unchanged sends no event.  Menus and buttons can call the same methods even when `zoom=false`:

```lua
win.zoomIn()
win.setZoom(2)
win.resetZoom()
```

### Window themes

Each window gives its scene a theme name of its own, `window-<SceneID>`, and registers it in `gui.themes`.  Without a `theme` option the entry refers to the base theme table, and no copy is made.  With a `theme` option the entry is a merged copy of the base theme.  Widgets and popups such as menus and dropdowns find the theme through this name, so changes to it affect only that window.  The entry is removed from `gui.themes` when the window's surface is freed.

`setTheme(Theme, Rebuild)` installs a new theme at run time.  `Theme` must be a complete theme table, such as a copy of `gui.themes.dark` with modified values.  The window does not merge it with the current theme.  To change part of the theme, merge the changes yourself:

```lua
win.setTheme(table.merge(win.theme, { window = { bkgd = { fill = 'rgb(20 20 20)' } } }, true, true))
```

To restyle a window with another palette, icon style or edge sizing, build a complete theme with [gui.buildTheme()](Tiri-GUI-API#guibuildtheme):

```lua
win.setTheme(gui.buildTheme('dark', { palette = gui.palettes.greenland, edgeWidth = 2 }))
```

The window installs a copy of `Theme`.  If `Theme` lacks `scheme`, `palette` or `init`, those values are taken from the current theme, and `menubar.menu` is linked to `menu` if it is missing.  The theme's `init()` function is then called for the scene, and the window background is restyled.  The theme of other windows and the stock `light` and `dark` tables do not change.

Widgets that support theme updates restyle in place.  They update fills, strokes, stroke widths, opacity and text colour, but not values that affect size, such as font sizes and widget heights.  Support is currently limited to the [button](#button), [column view](#column-view), [combobox](#combobox), [divider](#divider), [file view](#file-view), [icon](#icon), [input](#input), [list view](#list-view), [menubar](#menubar), [panel](#panel), [scrollbar](#scrollbar), [slider](#slider), [toggle](#toggle) and [toolbar](#toolbar); other widgets keep their current look.  Popups that are opened later use the new theme, as do tooltips.  A `gui.menu` that the client has already created keeps its look until it is created again; menubar menus and combobox drop-down lists are recreated by their widgets.

If `Rebuild` is `true` and `events.rebuild` is defined, the window calls `rebuild(Window, Theme)` instead of restyling its widgets.  The client frees its old widgets and creates new ones, which take every value from the new theme, including sizes.  If `Rebuild` is `true` and there is no `rebuild` callback, a message is logged and the widgets restyle in place.

---

# Views

There are two views: `gui.listView()` shows a vertical list of items, and `gui.columnView()` shows items as rows of a table.  Both are built on a common library, so they share their options, item format, selection behaviour and methods.

`import 'gui/listview'` or `import 'gui/columnview'`, or `import 'gui/view'` for both.

```lua
gui.listView({
   target = viewport,
   items  = {
      { id=1, name='document.txt', icon='filetypes/text' },
      { id=2, name='config', icon='folders/folder' }
   },
   events = {
      itemActivated = function(View, Reason, Item)
         print('Activated ' .. Item.name)
      end
   }
})
```

Items are tables.  These attributes are standard, and any others are for the client:

|Key|Description|
|:-|:-|
|id|An identifier for the client's use.|
|name|The text of the item.  List views can use another attribute with `textAttrib`.|
|icon|An icon to display with the item, in the format `category/name`.|
|hidden|If `true`, the item is not displayed and cannot be selected.|
|insensitive|If `true`, a single click does not activate the item in a sensitive view, and column view checkboxes cannot be changed.|

A view stores its own copy of each item, which is the table found in `View.items` and passed to callbacks.  Changes to the original table are not seen by the view; use `setItem()` instead.  Fields that begin with `_`, and `viewState`, are reserved for the view.

An attribute value can be a table with a `value` to display and a `sort` key, e.g. `{ value='Documents', sort='0documents' }`, to sort items differently from their displayed text.  Use the same form for that attribute in every item, because sorting compares values of the same type.

## View options

|Option|Description|
|:-|:-|
|target|Required.  The viewport that will contain the view.|
|items|The initial list of items.|
|disabled|If `true`, the view is created in the disabled state.|
|multiSelect|If `true`, more than one item can be selected.  Defaults to `false`.|
|sensitive|If `true`, a single click activates an item, rather than a double click.|
|showIcons|Defaults to `true`.  Set to `false` to hide list view icons and remove their reserved space.|
|borderless|If `true`, no border is drawn around the view.|
|scrollDirection|The scrollbars to create: `all` (the default), `vertical` or `horizontal`.|
|events|Callbacks for selection, editing and drag and drop events (see below).|
|editable|An `array<str>` of the item attributes that the user can edit in place, e.g. `array<str> { 'name' }`.  See [Editing](#editing) for list views and [Column editing](#column-editing) for column views.|
|dragDrop|If `true`, items can be dragged from the view and the view accepts drops.  See [Drag and drop](#drag-and-drop).|
|dropOperations|The operations that drops onto the view may request: a list of `copy` and `move`.  The default is `{ 'copy' }`.  See [Drag and drop](#drag-and-drop).|
|theme|Overrides properties of the complete theme.  Item text, selection and hover colours come from the `list` section, e.g. `{ list = { text = { face = 'Inconsolata' } } }` to change the font.  The background, border and item icons come from the `page` section.|
|x, y, xOffset, yOffset, width, height|The placement of the view.  By default the view fills its target.|

## View events

Selection events are given in the `events` table, and each is a `function(View, Reason, Item)`:

|Event|Description|
|:-|:-|
|itemSelected|An item was selected.|
|itemDeselected|An item was deselected.|
|itemActivated|An item was activated, e.g. by a double click or Enter.  A double click that starts an edit does not activate the item.|
|activeChange|The active item changed.  `Item` is the new active item, or `nil`.|

`focus` and `lostFocus` events are also supported, and receive the view.

Views with `editable` attributes support two further events:

|Event|Description|
|:-|:-|
|editStart|`function(View, Item, Attrib)`.  Called before an edit starts.  Return `false` to prevent it.|
|itemEdited|`function(View, Reason, Item, Attrib, Value, Old)`.  Called when the user commits a changed value.  `Value` and `Old` are strings.  Return `false` to reject the change; otherwise the view writes `Value` to the item.  `Reason` is `user` for commits made from the keyboard or by focus loss, and `manual` for `endEdit(true)`.|

`Reason` is one of:

|Reason|Description|
|:-|:-|
|user|The change was made by user interaction (a click or key press).|
|manual|The change was made by the application.|
|inverted|The item was deselected by `invertSelection()`.|
|clear|The item was removed from the view by `clearView()` or `loadItems()`.|

Each selection change commits the complete selection before reporting deselections, followed by selections, in display order.  Unchanged items and empty changes generate no events.  If a callback changes the selection or the items, the remaining notifications of the previous change are not sent.  Selection methods do not activate items, except `selectNext()` and `selectPrev()`.

## View fields

|Field|Description|
|:-|:-|
|items|The view's items, in display order.|
|hItem|The highlighted item, set by pointer hover or keyboard navigation.|
|kItem|The keyboard target: the item that Enter and Space act on.  It is set by keyboard navigation and pointer presses, and is never changed by pointer hover.|
|sItem|The selected lead, or `nil` if nothing is selected.  Deselecting or removing the lead chooses the first remaining selected item in display order.|
|activeItem|The active item.|
|editing|`{ item, attrib }` while an edit is open, otherwise `nil`.  Read-only.|
|viewport|The view's viewport.|
|theme|The theme that the view uses.|

## View methods

|Method|Description|
|:-|:-|
|addItem(Item)|Adds `Item` to the end of the view.|
|addItems(Items)|Adds a list of items to the end of the view.|
|loadItems(Items)|Replaces all items with `Items`.|
|removeItem(Item)|Removes an item.|
|clearView()|Removes all items, reporting each removed selected item with reason `clear`.|
|setItem(Item, Values)|Sets the key-values in `Values` on `Item` and refreshes the view.  List views refresh the row in place; see [Updating rows](#updating-rows).|
|raiseItem(Item), lowerItem(Item)|Moves an item up or down by one position.|
|revealItem(Item)|Scrolls the view so that the item is visible.|
|targetItem(Item)|Makes a visible item the keyboard target, as keyboard navigation does: the item is highlighted and scrolled into view.  The selection is unchanged.|
|sortView(Attrib, Ascending)|Sorts the items by `Attrib`, which must appear in every item.  String values are sorted case-insensitively.|
|selectItems(Conditional)|Selects the visible items for which `Conditional(Item)` returns `true`.  In single-selection mode only the first match is selected.  If nothing matches, the selection is unchanged.|
|selectAll()|Selects every visible item in multiple-selection mode.  In single-selection mode, the selected item is kept, or the first visible item is selected if nothing is.|
|deselectAll()|Deselects every item.|
|invertSelection()|Inverts the selection of visible items in multiple-selection mode.  Single-selection and sensitive views are unchanged.|
|selectNext(Filter), selectPrev(Filter)|Selects and activates the next or previous item for which the optional `Filter(Item)` returns `true`.|
|selectedItems()|Returns a new `array<table>` of the selected items, in display order.  Modifying the array does not change the selection.|
|itemDimensions(Item)|Returns the position and size of an item's row as `{ x, y, width, height }`.|
|editItem(Item, Attrib)|Opens an editor on `Attrib` of `Item`, which defaults to the first `editable` attribute.  Any open edit is committed first.  Returns `true` if the edit started, or `false` if the item is hidden or insensitive, the attribute is not editable, the view is disabled or `editStart` refused it.|
|endEdit(Commit)|Ends the open edit, committing the value if `Commit` is `true`.  Returns `false` if no edit was open, or if `itemEdited` rejected the value, in which case the editor stays open.|
|disable(), enable()|Disables or re-enables the view.|
|setTheme(Override)|Styles this view instance.  `Override` is merged over the complete theme, after the `theme` option, and has the same form, e.g. `{ list = { text = { fill = 'navy' } } }`.  Each call replaces the previous override, and `nil` removes it.  The override is kept when the window's theme changes through `setTheme()`.  See [View themes](#view-themes).|
|free()|Releases the view and all of its resources.|

## View themes

A view restyles itself when the window's theme changes through `setTheme()`, or when `setTheme()` is called on the view.  The background, the border, item text and highlights, the column view banner and checkboxes are recoloured, and item and sort icons are rebuilt for the new icon theme.  Fonts, row heights and column widths are not changed.  The selection, the highlighted item, the keyboard target and the scroll position are kept.

List view rows with a `constructItem` callback receive `update` for each row, so the callback can re-read `View.theme`.  The `constructHighlight` callback is then called for each row.  Column view custom cells receive `update` in the same way.

## Selection

Views default to single selection; set `multiSelect=true` for multiple selection.  A plain click replaces the selection.  Ctrl+click toggles one item, Shift+click selects the range from the anchor to the clicked item, and Ctrl+Shift+click adds that range.  Hidden items are excluded from ranges, while items that are scrolled out of sight are included.  The range anchor follows its item through sorting; if it is missing or hidden, the selected lead is used, then the clicked item.  Hovering does not move the anchor.

The arrow keys, Home and End move the highlight and the keyboard target without changing the selection.  Holding Shift selects the range, and Ctrl+Shift adds it.  Space toggles the highlighted item, exclusively in single-selection mode, and Shift+Space selects a range in multiple-selection mode.  Ctrl+A selects all visible items in multiple-selection mode.

Enter activates the keyboard target.  If the target is not selected, it is selected exclusively first; otherwise the current selection is kept.  In a sensitive view, a plain click activates the item.  Modified clicks never activate, and clicks on empty space do not change the selection.

Sorting and rebuilding keep the selection.  Hiding an item with `setItem()` deselects it.

## Drag and drop

A view created with `dragDrop=true` supports drag and drop through further entries in its `events` table.  Drops are only delivered if the window was created with `dragDrop=true`, or the scene otherwise has the `VPF_DROP_TARGETS` flag.

|Event|Description|
|:-|:-|
|dragStart|`function(View, Session)`.  Called when the pointer moves at least 4 units from a press over an item.  Return a payload table to start the drag, or `nil` to refuse it.|
|dragEnd|`function(View, Session, Outcome)`.  Called once for every drag that `dragStart` accepted.  `Outcome` is `dropped` if the drop was delivered and not refused, or `cancelled`.  Acceptance does not mean that any resulting work, such as a file transfer, has finished.|
|dragResult|`function(View, Session, Results)`.  Called at most once, when a destination in the same script reports the results of the work that the drop started (see `reportResults` below).|
|dragDrop|`function(View, Item, Drop)`.  Called when something is dropped on the view.  `Item` is the item under the pointer, or `nil` for empty space.  Return `false` to refuse the drop, which is then reported to the source as cancelled.  Any other return value accepts it.|
|dragOver|`function(View, Item, Drop)`.  Optional.  Called while a drag hovers over the view, at least every 50ms, and once more at release.  Return `true` to accept the drop at that position.  Without this event, every drag with an available operation is accepted.|
|dragLeave|`function(View, Item, Drop)`.  Optional.  Called when hover feedback ends: the drag leaves the view, is cancelled or released, or the view is destroyed.|
|dragPrepare|`function(View, Item, Drop)`.  Optional.  Called once at release, after `dragOver`, to resolve the destination.  The value returned is passed to `dragDrop` as `Drop.state`, and `false` refuses the drop.|

Pressing an item that is already part of a multiple selection keeps the selection, so that the whole group can be dragged.  If the press ends without a drag, the selection is reduced to that item.  Pressing an unselected item selects it and drags it alone.  The release that ends a drag never selects or activates an item, and presses on row controls such as column view checkboxes never start a drag.  A press always acts on the row under the pointer, even if the view or its rows appeared beneath a stationary pointer.

The `Session` table contains `id`, the item number of the drag; `items`, an `array<table>` of the dragged items in display order; `x` and `y`, the press position in page coordinates; `requested`, which is `true` once a destination has requested the data; `operation`, the operation that an accepting destination requested; and `results`, once a destination has reported them.  The items are those in the view when the drag started, and they may since have been removed.

The payload returned by `dragStart` is copied when the drag starts, so later changes to the view's items, selection or path cannot change what a destination receives.  It supports these keys:

|Key|Description|
|:-|:-|
|files|A list of fully qualified paths.  A destination that requests `DATA_FILE` receives them in a receipt.|
|datatypes|A string of `DATA_*` byte values, in order of preference.  Defaults to `DATA_FILE` if `files` is set.|
|receipt|`function(Session, Datatype, Requester)` for any other datatype.  It returns the receipt XML, or `nil` if the datatype is not supported.|
|operations|The operations that the source permits: a list of `copy` and `move`.  The default is `{ 'copy' }`.|
|preview|A surface that follows the pointer during the drag.  The view takes ownership and frees it when the drag ends.|

The `Drop` table contains these fields:

|Field|Description|
|:-|:-|
|source, item, datatypes|Identify the drag.  For a drop from another application, `source` is the Display object and `item` is `-1`.|
|x, y|The drop position in page coordinates.|
|qualifiers|The `KQ_SHIFT`, `KQ_CTRL` and `KQ_ALT` qualifiers held at the time.|
|operation|The requested operation, `copy` or `move` (see below).|
|session|The source's `Session` table if the drag started from a view in the same script, otherwise `nil`.|
|state|The value returned by `dragPrepare`.  Only available in `dragDrop`.|
|reportResults|`function(Results)`.  Passes the results of the work started by the drop to the source's `dragResult` event.  Only the first call is delivered, and it has no effect if `session` is `nil`.|

Request the data within the `dragDrop` callback, while the source can still answer, with `input.requestItem(Drop.source, Drop.item, 'file', Callback)`.  The callback runs before `requestItem()` returns.  Long operations such as file copies should then be scheduled with `processing.delayedCall()`, and their outcome reported with `Drop.reportResults()`.

The operation follows the qualifiers.  A plain or Ctrl drop requests a copy.  A Shift drop requests a move, which is available only if the source's `operations` and the destination's `dropOperations` option both include `move`.  Moves are therefore only possible between views in the same script.  Alt and Ctrl+Shift request a link, which is not supported.  If the requested operation is not available, the drop is refused rather than changed to another operation.  A source never removes moved data itself: the destination performs the move and reports per-item results, which the source can use to update its contents.

Drops from other applications are delivered through the same events, and are always copies.  Hovering, `dragOver` and `dragPrepare` run as for an internal drag, but the data can arrive after the button has been released.  The destination is therefore fixed at release: `dragDrop` receives a copy of the item and the position that were under the pointer at that time, and the `state` from `dragPrepare`, even if the rows have since been replaced, scrolled or navigated.  If the view has been destroyed by the time the data arrives, the drop is refused.  Use `dragPrepare` to resolve anything else that depends on the view's current state, such as a destination folder.

Drops are accepted over the area that holds the rows, including empty space.  Column view headings, scrollbars and toolbars are not drop targets.  While a drag hovers near an edge of the view, the view scrolls, even if the pointer is stationary.  Freeing the source view cancels its drag.

## Column View

`gui.columnView({ Options... })`

Displays items as rows of a table, with a banner of column titles.

|Option|Description|
|:-|:-|
|columns|The list of columns to display (see below).|
|columnResized|`function(View, Attrib, Width)`.  Called once each time the user finishes resizing a column.  `Width` is in the same units as the column's `width`, so it can be saved and passed back as `width` to restore the column in a later session.  See [Column widths](#column-widths).|
|destroyItem|`function(Item, Viewport)`.  Called once before an item's row is released, after its custom cells have received `destroy`.  `Viewport` is the row viewport.  See [Custom cells](#custom-cells).|

Each column is a table with these keys:

|Key|Description|
|:-|:-|
|attrib|Required.  The item attribute that the column displays.|
|title|The title shown in the banner.  Defaults to `Untitled`.|
|width|The width of the column, in multiples of the font height.  Defaults to `8`.|
|type|How values are formatted: `bytesize`, `date` (`YYYY-MM-DD` with an optional time), `numeric`, `seconds` (as `m:ss`) or `float`.  Any other value displays the value as text.  Numeric types also sort numerically.|
|align|`left` (the default) or `right`.|
|showIcons|If `true`, item icons are shown in this column.|
|checkBoxes|If `true`, the column shows a checkbox for each item, whose state is the item's `attrib` value as a boolean.|
|disabled|If `true`, the column's checkboxes cannot be changed by the user.|
|constructCell|`function(Item, Viewport, Reason, Column)`.  Draws the content of each cell in the column in place of the built-in icon and text.  Cannot be combined with `checkBoxes`.  See [Custom cells](#custom-cells).|

```lua
columns = {
   { attrib='name',        title='Name', width=16, showIcons=true },
   { attrib='size',        title='Size', width=7, type='bytesize', align='right' },
   { attrib='dateCreated', title='Date', width=10, type='date', align='right' },
   { attrib='enabled',     title='On', width=3, checkBoxes=true }
}
```

A click on a column title sorts the view by that column, and a second click reverses the order.  The user can resize columns by dragging the separators in the banner; see [Column widths](#column-widths).

A click on a checkbox toggles it.  Space toggles the checkbox of the active checkbox column for the keyboard target, and Alt+Left or Alt+Right moves to another checkbox column.  Ctrl+Space selects the row independently of the checkboxes.  Each change calls `events.itemChecked(View, Reason, Item, Column, Checked)`, where `Column` is the column table.

|Method|Description|
|:-|:-|
|setColumns(View, Columns)|Replaces the columns.  `View` must be the column view itself, e.g. `view.setColumns(view, columns)`.|
|sortColumn(View, Column, Ascending)|Sorts the items by `Column`, which is an `attrib` name, a zero-based index or a column table.  `View` must be the column view itself.|
|relayout()|Lays out the rows again after the `hidden` field of items in `View.items` has been changed directly, keeping the rows, the scroll position and any open edit.  Cell content is not redrawn; use `setItem()` or `refreshItem()` for items whose other attributes changed.|
|refreshItem(Item)|Redraws the cells and highlight of `Item` in place, after its attributes have been changed directly.  Custom cells receive `update`.  The row is not laid out again; call `relayout()` after changing `hidden`.|
|setChecked(Item, Column, Checked)|Changes a checkbox, reporting the change with reason `manual`.  `Column` is an `attrib` name, a zero-based index or a column table.  Returns `false` if the state is unchanged.|
|resetColumnWidths(Attrib)|Forgets the width the user set for the column `Attrib`, or for every column if `Attrib` is `nil`, and rebuilds the columns as `setColumns()` does with the widths from their definitions.  Does nothing if there is no user width to remove.|

### Column widths

A width that the user sets by dragging a column separator is kept by `setColumns()`, `rebuild()` and `clearView()`, for as long as a column with the same `attrib` is defined with the same `width`:

* If the new definition has the same `width` as when the user resized the column, the user's width is used.
* If the client defines the column with a different `width`, the new `width` is used and the user's width is forgotten.  This is how a client deliberately resets a column.
* A column that is removed by `setColumns()` and added back later with the same `width` gets the user's width again.

User widths are kept in the same font-relative units as `width`, so they scale with the theme font in the same way as the other columns.  `columnResized(View, Attrib, Width)` reports each completed resize in those units; a client that saves `Width` and passes it back as the column's `width` gets the same column width.  The callback runs as a view dispatch, so it must not change the structure of the view.

```lua
view = gui.columnView({
   columns = columns,
   columnResized = function(View, Attrib, Width)
      settings.widths[Attrib] = Width -- Applied to the column definitions when the view is next created
   end
})
```

### Column editing

Each attribute in `editable` makes its column editable in place.  Checkbox and custom cell columns cannot be edited: naming one in `editable`, or making an editable column a checkbox or custom cell column with `setColumns()`, raises an error.  An attribute without a column is ignored until a column displays it.

```lua
gui.columnView({
   target   = body,
   columns  = columns,
   items    = items,
   editable = array<str> { 'name', 'comment' },
   events   = {
      itemEdited = function(View, Reason, Item, Attrib, Value, Old)
         if Attrib is 'name' then return renameFile(Item, Value) end
      end
   }
})
```

Editing works as described for [list views](#editing), with these differences:

* A double-click on the text of an editable cell edits that cell.  A double-click on any other cell, or beside the text, activates the item.  A cell without a value has no text to click, but it can be edited with F2, Tab or `editItem()`.
* F2 and `editItem()` without an attribute edit the first editable column in display order.
* Tab and Shift+Tab move through the editable columns in display order, then wrap to the first or last editable column of the next or previous row.  Up and Down keep the column.
* The editor holds the raw value, not the formatted text, e.g. `1024` rather than `1 KB` in a `bytesize` column.  For a table value only its `value` key is changed; the client updates any `sort` key in `itemEdited`.  The editor's text is always left-aligned, also in right-aligned columns.
* An edit in a column that is scrolled out of view scrolls it into view.
* A click on a column title commits the edit before the view is sorted.  The edit is kept when the view is sorted by `sortColumn()` and when a column is resized.
* Besides the changes listed for list views, `setColumns()` and `rebuild()` cancel the edit without an `itemEdited` call.  `setItem()` updates the cells of its item in place, so changes to other items keep the edit.

### Custom cells

A column with a `constructCell` callback draws its own content in each of its cells.  Custom cells follow the rules of list view [custom rows](#custom-rows), applied to each cell rather than each row.  This section lists only the differences.

```lua
columns = {
   { attrib='name', title='Name', width=12 },
   { attrib='progress', title='Progress', width=10, type='float',
     constructCell = function(Item, Viewport, Reason, Column)
        if Reason is 'create' then
           Item.content ?= { }
           Item.content.bar = Viewport.new('VectorRectangle', { x=4, y=4, yOffset=4, fill='rgb(64,160,96)' })
        elseif Reason is 'destroy' then
           Item.content.bar = nil
           return
        end
        Item.content.bar.width = (Viewport.width - 8) * (Item.progress ?? 0)
     end }
}
```

- **Callback.**  `constructCell(Item, Viewport, Reason, Column)` has the same reasons as `constructItem`, with `Column` (the view's column table) added, so one function can serve several columns.  `Viewport` is the cell viewport.  There is no `constructHighlight`: the built-in row highlight is drawn behind the cells and never recolours client content, so use `state` to switch text colours, e.g. to `theme.list.textSelect`.
- **Geometry.**  Each cell viewport is a child of its column, as wide as the column and as high as a text line, and clips its content.  It moves with sorting, hiding, horizontal scrolling and the resizing of other columns without notifying the client.  When the user resizes the column itself, the cell is resized at once and receives one `layout` per message cycle.
- **Updates.**  `setItem()`, `refreshItem()` and theme changes send `update` to every custom cell of the item.  `setColumns()` and `rebuild()` replace the column viewports, so each cell receives `destroy` and then `create`, not `update`.
- **Storage.**  `Item.content` is reserved for the client and is shared by every custom cell of the item.  Keep each cell's vectors under a separate key, e.g. `Item.content[Column.attrib]`.
- **Cleanup.**  Before an item is released, each created cell receives `destroy` in column order, then `destroyItem(Item, Viewport)` is called with the row viewport.
- **Sorting.**  The `attrib` key is still required.  A click on the column title sorts by `Item[attrib]`, and `type` sets the sort order, even though the cell does not display the formatted value.
- **Restrictions.**  `constructCell` cannot be combined with `checkBoxes`, and a custom cell column cannot be named in `editable`.  Both are checked by `gui.columnView()` and `setColumns()`, which raise an error and leave the view unchanged.  `showIcons` has no effect on a custom cell column.
- **Errors.**  If `create` fails in any cell, the whole item is released, cells that were already created receive `destroy`, and the error is raised to the caller.  Callbacks must not change the structure of the view; this includes `sortColumn()`, `sortView()`, `setColumns()`, `setChecked()`, `setItem()`, `refreshItem()` and `relayout()`.
- **Input.**  The view hit-tests whole rows, so a click on ordinary cell content selects the row.  Content with its own input subscription or `cursor` takes the pointer over its area, as described in [Interactive content](#interactive-content).

`examples/columnview_custom_cells.tiri` demonstrates a progress bar column and a colour swatch column, with in-place updates, sorting, resizing and cleanup.

## List View

`gui.listView({ Options... })`

Displays items as a vertical list of rows.

|Option|Description|
|:-|:-|
|textAttrib|The attribute to use as the text of each item.  Defaults to `name`.|
|rowHeight|The height of each row in pixels.  Must be finite and positive.  Defaults to the line height of the page font.|
|rowSpacing|The gap between rows in pixels.  Must be finite and non-negative.  Defaults to `1`.|
|compact|If `1`, each row's hit area is limited to the width of the widest item, rather than the width of the view.|
|constructItem|`function(Item, Viewport, Reason)`.  Draws the content of each row in place of the built-in icon and text.  See [Custom rows](#custom-rows).|
|constructHighlight|`function(Item, Viewport, Reason)`.  Draws the selection and hover decoration of each row.  See [Custom rows](#custom-rows).|
|destroyItem|`function(Item, Viewport)`.  Called once before a row is released, for clients that own resources outside the row viewport.|

|Method|Description|
|:-|:-|
|refreshItem(Item)|Redraws the content and highlight of `Item` in place.  Use this after changing item attributes directly.|
|relayout()|Lays out the rows again after the `hidden` field of items in `View.items` has been changed directly.  A hidden item is deselected, and it stops being the highlighted item and the keyboard target.  Row content is not redrawn; call `refreshItem()` for items whose other attributes changed.  This filters a long list with one layout, where `setItem()` lays out the list once per item.|

### Editing

A list view can let the user rename items in place.  The only attribute that can be listed in `editable` is the `textAttrib`, and `editable` cannot be combined with `constructItem`; both raise an error.

```lua
gui.listView({
   target   = body,
   items    = items,
   editable = array<str> { 'name' },
   events   = {
      editStart  = function(View, Item, Attrib) return Item.name != '..' end,
      itemEdited = function(View, Reason, Item, Attrib, Value, Old)
         return Value.trim() != '' -- false rejects the change
      end
   }
})
```

An edit starts when the user double-clicks the text of an item, presses F2 on the keyboard target, or the client calls `editItem()`.  A double click elsewhere in the row activates the item as usual.  Sensitive views activate on the first click, so they are edited with F2 or `editItem()` only.  The editor holds the raw value of the attribute, with all of its text selected; for a table value it is the `value` key.  The edit box has no fill or stroke in any state, whatever the theme, so the editor's text appears in place of the row text.  The caret is drawn in the colour of the editor's text.

|Key|Action|
|:-|:-|
|Enter|Commits the value and closes the editor.|
|Escape|Closes the editor without changing the item.|
|Tab, Shift+Tab|Commits the value and edits the next or previous visible row.  On the last or first row, the editor closes.|
|Down, Up|Commits the value and edits the next or previous visible row.  On the last or first row, the editor stays open.|

Moving the focus elsewhere, e.g. by clicking another row, also commits the value.  While the editor is open, the view does not act on the keys that the user types.

A commit calls `itemEdited` only if the value has changed.  If it returns `false`, a keyboard commit keeps the editor open with the user's text, and a commit by focus loss discards the text.  Otherwise the view writes the value: into the `value` key of a table value, or as a string.  A client doing slow work, such as renaming a file, can accept the value and correct it later with `setItem()`.  If `itemEdited` raises an exception, the change is treated as rejected before the exception is passed on.

The edit is kept when items are added, sorted or moved, when the view scrolls or is resized, and when other items change.  The editor follows changes to the height of its row.  It is cancelled, without an `itemEdited` call, when the client changes the edited attribute with `setItem()`, hides, removes or makes the item insensitive, clears or reloads the view, disables it, changes its theme or frees it.

### Custom rows

Each item is drawn in its own row viewport.  The list owns the row viewports and is responsible for their layout, scrolling, hit testing, selection and keyboard navigation.  The optional `constructItem` and `constructHighlight` callbacks let the client draw the content and the highlight of each row.  Rows fill the available width of the view and clip their content.  All rows have the height given by the `rowHeight` option, unless an item sets its own `rowHeight` field.  Change an item's height with `setItem(Item, { rowHeight=N })`, or set the field directly and call `relayout()`; a `nil` value restores the view's row height.

The `Item` passed to a callback is the view's own copy of the item, i.e. the table found in `View.items`.  `Viewport` is the row viewport, with its position and size already set.  Neither callback returns a value.

#### Content

`constructItem(Item, Viewport, Reason)` replaces the built-in icon and text.  It does not replace the built-in selection background.  `Reason` is one of:

|Reason|Description|
|:-|:-|
|create|Called once for each new row.  Create the complete content from the current data, geometry and `Item.viewState`.|
|update|The item data or the view's theme changed (`setItem()`, `refreshItem()`, `rebuild()` or a theme change).  Update existing children; do not recreate them.|
|layout|The width or height of the row changed, e.g. after a resize or because a scrollbar appeared.  Reposition or resize existing content.|
|state|A value in `Item.viewState` changed.  Update the styling of the content if needed.|
|destroy|Called once before the row is released, while `Viewport` is still valid.  Release anything that is not a child of `Viewport`.|

The built-in selection background never recolours client content.  Use `state` to switch text colours when the row is selected, e.g. to `theme.list.textSelect`.

#### Highlight

`constructHighlight(Item, Viewport, Reason)` replaces the built-in highlight, including the built-in recolouring of text and icons.  `Reason` is the effective appearance of the row:

|Reason|Description|
|:-|:-|
|selected|The item is selected, whether or not it is highlighted.|
|highlighted|The item is highlighted (pointer hover or keyboard navigation) but not selected.|
|deselected|The item is neither selected nor highlighted.  Hide or remove the decoration.|

Selection takes priority over highlighting.  Deselecting an item under the pointer therefore reports `highlighted`, and moving the pointer away reports `deselected`.  These are appearance states, not selection events; use the `events` callbacks to follow selection changes.

The highlight callback is called after the content is created, after any state change, and after every content `update` or `layout`, so the same reason can arrive repeatedly.  Create vectors on first use and update or hide them on later calls, so that repeated calls never duplicate them.  Place the decoration behind the content with `acMoveToBack()`.

The callbacks are independent:

|constructItem|constructHighlight|Result|
|:-|:-|:-|
|Absent|Absent|Built-in icon and text with the built-in highlight.|
|Present|Absent|Client content on the built-in selection and hover background.|
|Absent|Present|Built-in icon and text without built-in recolouring; client highlight.|
|Present|Present|Client content and client highlight.|

#### Row state

The list maintains `Item.viewState` for every row.  Treat it as read-only.

|Field|Description|
|:-|:-|
|selected|The item is selected.|
|highlighted|The item is highlighted by pointer hover or keyboard navigation, independent of selection.|
|focused|The item is the keyboard target (`kItem`) and the view has the focus.  Pointer hover does not change it.|
|disabled|The view is disabled.|

When a row is created, `viewState` is initialised before `create`, then the highlight callback is called.  When the state changes, `viewState` is updated, the content receives `state`, and then the highlight callback receives the effective reason.  Rendering never produces selection or activation events.

#### Ownership and cleanup

- The list creates, positions and frees the row viewports.  Do not free, move or resize `Viewport`.
- Vectors created inside `Viewport` belong to the client, but are released with the row viewport.
- `Item.content` and `Item.highlightContent` are reserved for client storage.  The list never reads or frees their values.
- Fields that begin with `_`, and `viewState`, belong to the list.  `setItem()` rejects them.
- Hit testing is performed by the list over the whole row.  Client content that takes input for itself changes this; see [Interactive content](#interactive-content).

Before a row is released, the list calls `constructItem(..., 'destroy')` if the content was created, then `destroyItem(Item, Viewport)`, then frees the viewport.  Each callback releases only its own resources.  This happens exactly once per row, whether the row is removed, replaced by `loadItems()` or `clearView()`, freed with the view, or destroyed with its parent viewport.

#### Interactive content

Ordinary client vectors are inert: the list hit-tests the whole row and the content plays no part in it.  A row can also hold content that takes input for itself, such as a child viewport with its own input subscription or a `cursor` setting, or a widget like an [input box](#input) or a [button](#button).  This is supported, with the limits below.

- **The pointer is shared by area.**  Content that takes input consumes the press, so the list does not highlight, select or activate the row while the pointer is over it.  The rest of the row continues to behave normally, so clicking beside the content still selects the row.
- **The focus can move into a row.**  A widget in a row joins the tab order of the window, and Tab moves between the widgets of successive rows.
- **A focused widget claims its keys.**  Key presses go to the focused widget first and reach the list only if the widget does not consume them.  An [input box](#input) consumes the keys that it edits with: printable characters including Space, the arrow keys, Home, End, Backspace, Delete, Ctrl+A and the clipboard keys, and Enter when it activates the box.  A [button](#button) or [toggle](#toggle) consumes Enter and Space.  Keys that a widget does not use, such as Tab, Page Up and Page Down, and the function keys, still reach the list.
- **Escape leaves an input box.**  Escape moves the focus from an input box to its parent viewport, i.e. the row, so that the list receives the keys that follow.  Escape itself is not consumed, so an enclosing dialog can still cancel on the same press.  A `keypress` handler that returns `KRES_HANDLED` for Escape keeps the focus in the box.

Custom widgets in a row follow the same rule: a keyboard subscription that acts on a key returns `KRES_HANDLED` to stop it from reaching the list.  `examples/pattern_collection.tiri` lists the parameters of a pattern with an input box on each row.

An opaque widget covers the built-in selection background over its own area.  Give the widget a transparent background, or draw the selection with `constructHighlight`, if the row must still read as selected underneath it.

#### Errors and restrictions

Callbacks may modify their own vectors and storage, but must not add, remove or sort items, or refresh the view.  Such calls raise an error while a callback is running; defer them, e.g. with `processing.delayedCall()`.

Errors raised by a callback are not hidden, and the list does not fall back to built-in rendering.  If `create` fails, the row is released and removed from the view, the remaining new rows are laid out, and the first error is raised to the caller of `addItems()`.  If a cleanup callback fails, every row is still released and the error is raised once cleanup is complete.  Errors from the other reasons are raised to the caller of the operation that triggered them.

### Updating rows

`setItem(Item, Values)` and `refreshItem(Item)` refresh a row in place: the row viewport, the selection, the keyboard target and the scroll position are preserved.  Changing `hidden` through `setItem()` also lays out the list again and deselects a hidden item.  Rows that are out of view can be refreshed in the same way.

Adding, removing, sorting and reordering rows preserve the scroll position, clamped to the new extent.  Only `revealItem()` and keyboard navigation scroll to a row.  `loadItems()` and `clearView()` return to the top.

### Example

A palette row with a swatch, name and right-aligned hex value:

```lua
gui.listView({
   target = viewport, rowHeight = 28, scrollDirection = 'vertical',
   items = { { name='Sky', hex='#4080ff' }, { name='Leaf', hex='#40c040' } },
   constructItem = function(Item, Viewport, Reason)
      if Reason is 'create' then
         Item.content = {
            swatch = Viewport.new('VectorRectangle', { x=6, y=4, width=20, height=20, fill=Item.hex }),
            name   = Viewport.new('VectorText', { x=32, y=19, string=Item.name, fill='#ffffff' }),
            hex    = Viewport.new('VectorText', { x=Viewport.width - 8, y=19, align='right', string=Item.hex,
               fill='#ffffff' })
         }
      elseif Reason is 'update' then
         Item.content.swatch.fill = Item.hex
         Item.content.name.string = Item.name
         Item.content.hex.string  = Item.hex
      elseif Reason is 'layout' then
         Item.content.hex.x = Viewport.width - 8
      end
   end
})
```

`examples/custom_listview.tiri` demonstrates custom content and a custom highlight together, including in-place updates while scrolled, structural changes and cleanup.
