# Translating Filter Forge blending to Kōtuku

Translate a Filter Forge `Blend5` node to `CompositeFX`. Bind the foreground to `Input` and the background to `Mix` so that ordered blends such as Overlay and Hard Light use the correct operands. Use `VCS_SRGB` for the filter when matching blends authored in sRGB.

## Blend5 mode mapping

| Mode | Filter Forge blend | `CompositeFX.Operator` |
| ---: | --- | --- |
| 0 | Normal | `OP::OVER` |
| 1 | Darken | `OP::DARKEN` |
| 2 | Multiply | `OP::MULTIPLY` |
| 3 | Color Burn | `OP::BURN` |
| 4 | Linear Burn | `OP::LINEAR_BURN` |
| 5 | Lighten | `OP::LIGHTEN` |
| 6 | Screen | `OP::SCREEN` |
| 7 | Color Dodge | `OP::DODGE` |
| 8 | Linear Dodge | `OP::LINEAR_DODGE` |
| 9 | Overlay | `OP::OVERLAY` |
| 10 | Soft Light | `OP::SOFT_LIGHT` |
| 11 | Hard Light | `OP::HARD_LIGHT` |
| 12 | Vivid Light | `OP::VIVID_LIGHT` |
| 13 | Linear Light | `OP::LINEAR_LIGHT` |
| 14 | Pin Light | `OP::PIN_LIGHT` |
| 15 | Hue | `OP::HUE` |
| 16 | Saturation | `OP::SATURATION` |
| 17 | Color | `OP::COLOUR` |
| 18 | Luminosity | `OP::LUMINOSITY` |

Linear Dodge uses source-over coverage, with clipped RGB addition where the foreground overlaps the background.  For colour or luminance blends confined to the backdrop's silhouette, use `CAM::PRESERVE_MIX`.

Set `Amount` for a constant strength, or bind an earlier mask result to `AmountMask`.  A scalar mask supplies its value directly.  Choose `LUMINANCE` or an RGB channel for an opaque image mask whose intensity controls the blend.  Use the default `ALPHA` when the mask stores strength as coverage.

## Cross-fading between translucent images

Use `COPY` when the mask chooses between the two images.  The effective weight is `Amount × mask`.  At weight zero the result is the backdrop.  At weight one it is the foreground.  Intermediate weights interpolate both premultiplied colour and alpha.

The following Tiri example assumes that `foreground`, `background` and `weight_map` are earlier effects in `filter`.

```tiri
filter.new('CompositeFX', {
   input=foreground, mix=background, operator=OP_COPY,
   amount=1, amountMask=weight_map, maskChannel=MCH_LUMINANCE
})
```

Use the same control with `feComposite` in an SVG document that declares `xmlns:xvg="http://www.kotuku.dev/xmlns/svg"` and permits Kōtuku extensions.

```xml
<feComposite in="foreground" in2="background" xvg:operator="copy"
   xvg:amountMask="weight_map" xvg:maskChannel="luminance"/>
```
