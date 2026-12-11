# Translating seamless Filter Forge textures to Kōtuku

Choose the tile width and height in filter primitive units before translating a periodic generator.  Use
`primitiveUnits="userSpaceOnUse"` when the source tile dimensions are in user units.  Keep the authored origin in
the same coordinate system.  A one-value SVG `period` sets both axes, while two values set the X and Y periods in
order.  Set an axis to `0` to keep it open.

## Inclined Checker2

Translate `Checker2` with `Inclined=true` to `PavingFX.Layout = LAY::DIAMOND`, or `layout="diamond"` in
`xvg:fePaving`.  Map `RepeatH` and `RepeatV` to `PeriodX` and `PeriodY`, and set `ElementWidth` and `ElementHeight`
to the tile width and height divided by the corresponding repeat counts.  `ElementColour` colours diamonds centred
in each repeat cell, and `AlternateColour` colours diamonds centred on its corners.  Use zero `jointWidth` for an
unbroken checkerboard.  Equal element dimensions give squares inclined at 45 degrees.  Each cell contains both
colour parities, so repeat counts can be odd or even.

This example represents `RepeatH=3`, `RepeatV=3` on a 24 × 24 tile.

```svg
<filter id="checker" xmlns:xvg="http://www.kotuku.dev/xmlns/svg"
        filterUnits="userSpaceOnUse" primitiveUnits="userSpaceOnUse"
        x="0" y="0" width="24" height="24">
  <xvg:fePaving layout="diamond" elementSize="8" period="3" jointWidth="0"
                elementColor="white" alternateColor="black"/>
</filter>
```

## Rotated PerlinNoise2

Use `TurbulenceFX` through `xvg:feFractalNoise` for a rotated seamless Perlin field.  Map the resolved horizontal and
vertical sampling frequencies to `baseFrequency`, and specify the angle in degrees.  For a tile of width `W` and
height `H`, choose whole periods `PX` and `PY` and use `FX = PX / W` and `FY = PY / H`.  Unequal frequencies
preserve directional stretch.  Match the source's octave settings with `numOctaves`, `persistence` and `lacunarity`.
Several periodic octaves require integer `lacunarity`.  Each rotated periodic axis requires a positive frequency.
Use the explicit periods with `stitchTiles="noStitch"`.

The following settings produce a 32 × 32 repeating texture with unequal frequencies and a 132-degree rotation.

```svg
<xvg:feFractalNoise xmlns:xvg="http://www.kotuku.dev/xmlns/svg"
                   type="fractalNoise" seed="7" baseFrequency="0.125 0.25"
                   numOctaves="3" lacunarity="3" period="4 8" angle="132"/>
```

## Rotated cellular textures

Use `CellularFX` through `xvg:feCellular` for periodic Worley noise.  Set `cellSize` to the horizontal and vertical
cell dimensions, then choose whole cell counts for `period`.  The resulting tile dimensions are
`PeriodX * CellWidth` and `PeriodY * CellHeight`.  Set `angle` to rotate the pattern inside that tile.  Several
periodic octaves require integer `lacunarity`, and the `cell` mode uses one octave.

```svg
<xvg:feCellular xmlns:xvg="http://www.kotuku.dev/xmlns/svg"
                seed="12" cellSize="8 6" period="4" angle="45"
                mode="f2-f1" numOctaves="3" lacunarity="3"/>
```

Both noise effects snap a rotated domain to integer lattice translations so shifts by the specified tile dimensions
repeat exactly.  This can adjust the effective angle and stretch, especially for small periods.  Animated angles
can step when the nearest integer basis changes.
