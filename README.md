# woodworking

A [Facet](https://github.com/firstlayer-xyz/facet) library for woodworking: named
imperial dimensional lumber, sheet goods, and dowels; the full set of saw cuts;
classic joinery; and a renderable cut sheet.

```
var W = lib "github.com/firstlayer-xyz/woodworking@<sha>"

fn Main() Solid {
    return W.Lumber(size: "2x4", length: 24 in)
        .Crosscut(at: 18 in)
        .Miter(angle: 45 deg, end: "right")
        .Solid()
}
```

> Pin the import to a release SHA. Use `@main` only while developing.

## The `Board` model

Every piece of stock is a **`Board`** — a `Solid` in a fixed local frame plus a
label and species. The frame is always:

- **length → +X, width → +Y, thickness → +Z**, with the bounding-box minimum at
  the origin.

Cuts and joinery are methods that return a new `Board` (re-anchored to the
origin, freshly cut faces recolored to the wood tone). When you're done shaping,
call `.Solid()` and place it with the stdlib (`Move` / `Rotate` / `Align*` /
`Union`). The six faces have one consistent vocabulary used by every method:

| name      | face / end    |
|-----------|---------------|
| `"left"`  | end at x = 0  |
| `"right"` | end at x = L  |
| `"front"` | edge at y = 0 |
| `"back"`  | edge at y = W |
| `"bottom"`| face at z = 0 |
| `"top"`   | face at z = T |

### Accessors

| method | returns |
|--------|---------|
| `Board.Solid()` | the geometry, for assembly |
| `Board.Length()` | X extent (stock length — survives miters) |
| `Board.Width()` | Y extent |
| `Board.Thickness()` | Z extent |
| `Board.Volume(unit: 1 in)` | enclosed volume (board feet, etc.) |
| `Board.Named(label:)` | set the cut-sheet label |
| `Board.Species(name:)` | recolor by species |

## Materials

| constructor | description |
|-------------|-------------|
| `Board(thickness:, width:, length:)` | generic milled board (the low-level primitive) |
| `Lumber(size:, length:)` | named lumber, e.g. `"2x4"` → milled **1.5 × 3.5 in** |
| `Sheet(thickness:, width: 48 in, length: 96 in, material: "plywood")` | sheet good (defaults to a 4×8 ft panel) |
| `Dowel(diameter:, length:, species: "birch")` | round stock |

`Lumber` returns **true milled dimensions** using the US softwood rule (nominal
< 2 → −0.25 in, 2–6 → −0.5 in, > 6 → −0.75 in). So `"2x4"` → 1.5 × 3.5,
`"4x4"` → 3.5 × 3.5, `"1x12"` → 0.75 × 11.25. Any well-formed `"TxW"` works;
malformed input is a hard error.

Species (drives color): `pine`, `oak`, `walnut`, `maple`, `birch`, `cherry`,
`plywood`, `mdf`, `osb`.

## Cuts

| method | description |
|--------|-------------|
| `Crosscut(at:, keep: "left")` | square cut to length |
| `Rip(width:, keep: "front")` | cut to width |
| `Miter(angle:, end: "right")` | angled across the width (about Z) |
| `Bevel(angle:, end: "right")` | angled through the thickness (about Y) |
| `Dado(width:, depth:, at:, face: "top")` | channel **across** the board |
| `Groove(width:, depth:, at:, face: "top")` | channel **along** the board |
| `Rabbet(width:, depth:, side:)` | L-notch down a long edge |

A compound miter is `.Miter(...).Bevel(...)`.

## Joinery

Mortise and tenon share a single `Tenon` spec, so the pair always fits
(clearance is added to the mortise only):

```
var t = W.Tenon(length: 1 in, width: 1.5 in, thickness: 0.5 in)   # clearance defaults to 0.2 mm
rail.Tenon(t: t, end: "right")            # central tongue at the end
post.Mortise(t: t, at: 6 in, face: "top")  # matching pocket
```

| method | description |
|--------|-------------|
| `Tenon(t:, end: "right")` | centered tongue at the end |
| `Mortise(t:, at:, face: "top")` | matching pocket, sized to the tenon + clearance |
| `HalfLap(length:, end: "right", face: "top")` | end lap |
| `CrossLap(width:, at:, face: "top")` | mid lap (two interlock) |
| `FingerJoint(count:, depth:, end: "right", offset: false)` | box joint; `offset` toggles the mating set |
| `PocketHole(at:, angle: 15 deg, diameter: 0.25 in, end: "right")` | angled pocket-screw bore |

## Cut sheet

`CutSheet(parts: [Board])` lays each board flat in a column with an extruded
text label (name + `T × W × L`) — a renderable BOM:

```
fn Main() []Solid {
    return W.CutSheet(parts: [
        W.Lumber(size: "2x4", length: 16 in).Named(label: "leg (x4)"),
        W.Sheet(thickness: 0.75 in, width: 14 in, length: 14 in).Named(label: "top"),
    ])
}
```

## Examples

- [`examples/picture-frame.fct`](examples/picture-frame.fct) — a mitered frame (miter + corner assembly).
- [`examples/box.fct`](examples/box.fct) — a finger-jointed box with an inset bottom.
- [`examples/stool.fct`](examples/stool.fct) — a 2×4/4×4 stool with mortise-tenon aprons, plus a cut sheet (`-entry CutList`).

## Notes

- Internal helpers (`speciesColor`, `milled`, `faceZ`, `inchStr`, `dimLabel`,
  `Board.withSolid`) are exported because Facet has no privacy marker, but they
  are implementation details — prefer the documented surface above.
- All assembly uses the stdlib transforms; the library adds no positioning
  primitives of its own.
