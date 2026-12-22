# Collage layouts, tone presets and parametric masks

Date: 2026-12-15
Status: proposed (direction agreed; nothing built yet)
Idea source: ReelGrid (iOS multi-video collage app) listing, reviewed 2026-12-15

## Why

ReelGrid is a video app, but three of its ideas apply to Graphene's still and graphic work:

- **multi-image layouts** - pick a layout (grids, 70/30 splits, filmstrip, bento, polaroid piles)
  and drop images into cells;
- **tone controls and filters** - sliders and one-click looks;
- **creative frame shapes** - hexagons and other regular shapes.

Graphene's rules do not change: supplied originals are never modified (D4), Protected assets'
appearance is never altered, one Canvas2D renderer draws the editor, thumbnails and export (D3),
all document edits are pure operations in `src/model/ops.ts`, and schema changes stay additive in
schema v1.

## Picks and order

| # | Feature | Size | Build order |
|---|---|---|---|
| D | Parametric mask shapes (hexagon / regular n-gon) | S | 1 |
| C | Tone controls + named filter presets (Editable assets only) | S-M | 2 |
| A | Collage layouts (catalogue + insert frames + slots) | M | 3 |
| B | Shuffle photos between frames | S | 4, with A |
| E | Frame style presets (polaroid, filmstrip, mount) | S | 5, after A |
| F | Canvas presets 4:3 and 3:2 | XS | 5 |

Rough sizes: S = about a session, M = a day or two. Each item is its own `feature/*` branch and
PR into `dev`; `docs/PROGRESS.md`, the README feature table and `docs/DECISIONS.md` are updated in
the same PR.

---

## A. Collage layouts

**Goal.** Pick a layout ("2x2", "70/30 split", "1x3 filmstrip", "bento") and Graphene inserts that
many empty, editable image frames inside the canvas margins, with even gaps. The frames are
ordinary `ImageElement` layers, filled the existing ways: **Map template assets** (the
`SlotsDialog` in `Dialogs.tsx`) or dragging from Uploads onto a frame (`placeAsset(asset, at,
targetFrameId)` in `store/actions.ts`). No new fill flow and no renderer change.

**`src/model/collage.ts`** (new, pure, unit-tested):

- `COLLAGE_LAYOUTS: { id, label, family, cells: Rect[] }[]` - cells are fractional rects
  `{ x, y, w, h }` in 0..1 of the layout box, so one layout works on any canvas size or aspect.
  v1 catalogue:
  - **Grid** - `2x2`, `2x3`, `3x2`, `3x3`
  - **Split** - 50/50 and 70/30, vertical and horizontal
  - **Strip** - `1x3`, `1x4`, `3x1`, `4x1` (filmstrip / contact sheet)
  - **Bento** - two asymmetric compositions (one large cell + two stacked, one large + a row)
- `resolveLayout(layout, box, gap)` -> pixel rects: shrink internal edges by `gap / 2`, clamp to
  the box, keep positive sizes; every rect stays inside the box and no cells overlap.
- `collageElements(layout, box, opts)` -> `{ elements, slots }`:
  - one `createEmptyFrame` per cell, named "Photo 1", "Photo 2", ..., `placeholder: "Drop a photo
    or map a file"`, `slotId: "collage-<n>"`;
  - matching `AssetSlot` entries appended to `doc.slots` (`label: "Photo 1"`, `description: the
    cell position`), so the existing Map template assets dialog fills them with no changes;
  - opts: `gap`, optional `cornerRadius`, optional `stroke` (border, reuses the existing image
    outline in `renderer.ts`), optional `shadow` on each frame;
  - wrapped in a `GroupElement` named after the layout (existing `groupElements` /
    `syncGroupBounds`), so the collage moves and deletes as one unit and can be ungrouped.

**Where it lives in the UI.**

- **Templates tab** (`LeftPanel.tsx`, `TemplatesTab`): a "Collage layouts" section under the BNI
  sample, grouped by family, with small thumbnails drawn from the same fractional rects.
- Clicking a layout opens a modal (new case in the `Dialog` union in `store/editor.ts` and
  `Dialogs.tsx`, same pattern as `new`): gap, border, corner radius, and **area** - whole canvas
  minus `project.margin` (default), or the bounds of the selected frame if one frame is selected.
  "Insert" commits the group in one undo step and selects it.

**Slot hygiene.** Add a pure `pruneSlots(doc)` op: drop `doc.slots` entries no element references;
run it when elements are deleted so discarded collages do not leave dead slots. Check the BNI
template's slots still behave the same (its slots are referenced by its frames).

**Tests.** `src/model/collage.test.ts`: every layout resolves inside the box with no overlap and
exact gaps on 1080x1080, 1080x1920, 1920x1080 and 2480x3508; slot ids unique; `pruneSlots`.
E2E: insert a 2x2 layout, map four uploaded files through SlotsDialog, confirm four filled image
elements and unchanged original SHA-256, export, undo returns to the previous document.

---

## B. Shuffle photos between frames

- Pure op `shuffleFrameAssets(doc, ids, seed)` in `collage.ts`: among the selected image elements
  that have an asset, permute the pair `{ assetId, crop }` so the framing travels with the photo;
  frames, sizes and positions stay put. Deterministic PRNG seeded from the argument (tests pass a
  seed; the UI passes a time-based one). No asset is replaced, and it is one undo step.
- UI: Inspector action "Shuffle photos" when two or more image layers are selected (also works
  with a collage group selected via its image children). No-op with fewer than two filled frames.
- Tests: unit (permutation, determinism with a seed, no-op cases, document otherwise unchanged);
  e2e click.

---

## C. Tone controls and filter presets (Editable assets only)

**Current state.** `Adjustments { brightness, contrast, saturation }` (100 = unchanged) per
`ImageElement`, normalised in `validate.ts`, applied in `renderer.ts drawImageElement` through an
offscreen canvas with `ctx.filter = brightness(...) contrast(...) saturate(...)`. Ignored entirely
while the asset's integrity is `protected` (D4); the Inspector shows a locked hint.

**Extend `Adjustments` (additive, neutral defaults):**

- `grayscale: 0` (0..100)
- `sepia: 0` (0..100)
- `hue: 0` (-180..180 degrees)
- optional later: `temperature` / `tint` via a clipped `soft-light` colour layer in the same
  offscreen pass, only if the presets need warmth/coolness beyond sepia + hue.

All three map directly to `ctx.filter`, so editor, thumbnails and export stay on the one renderer
and the one filter string. `validate.ts` clamps each and defaults missing fields, so old projects
load unchanged.

**Named presets** in `src/model/filters.ts` - each sets a complete adjustment object so switching
is deterministic:

| Preset | Values |
|---|---|
| Original | 100 / 100 / 100 / 0 / 0 / 0 (reset) |
| Black & white | grayscale 100, contrast 110 |
| Film | sepia 35, contrast 105, saturation 90 |
| Warm | sepia 20, hue -8, brightness 104 |
| Cool | hue 12, saturation 95, brightness 98 |
| Matte | contrast 88, brightness 104, saturation 85 |
| Punchy | contrast 115, saturation 118 |

**Inspector** (`Adjustments` section of `Inspector.tsx`): preset chips plus sliders for the new
fields. Protected assets keep the locked hint and the existing route to change integrity in the
asset panel ("Editable - non-destructive adjustments"). Adjustments never touch the stored
original, and the Protected rule in the renderer is not relaxed.

**Tests.** Unit: validate round-trip and clamping, preset table within range, default adjustments
unchanged. E2E: an Editable image takes a preset and the export differs from the original pixels;
a Protected image still shows the locked state.

---

## D. Parametric mask shapes (hexagon / regular n-gon)

**Current state.** `MaskShape = "rect" | "ellipse" | "polygon"` (plus the lasso tool, which
simplifies to a polygon). One shape per mask, stored in normalised source coordinates
(`src/model/mask.ts`, D10). `maskOutlineLocal()` produces the local outline used for drawing,
hit-testing (`visibleThroughMask`), `fitFrameToMask` and validation.

**Add `"regular"`:** a regular n-gon inscribed in the bounding box of `points` (the same
two-opposite-corners convention as rect and ellipse). New optional fields on `ImageMask`:

- `sides: number` - 3..24, default 6 (hexagon = 6, diamond = 4 with rotation 45, octagon = 8)
- `rotation: number` - degrees, default 0 (0 = vertex at the top)

Inscribing in the bounding ellipse keeps the existing corner handles meaningful on any frame
aspect.

**Code touch points.**

- `types.ts`: extend `MaskShape` and `ImageMask`.
- `mask.ts`: `maskOutlineLocal` builds the n-gon vertices as a polygon outline (so
  `outlinePolygon`, `visibleThroughMask`, `fitFrameToMask` and `isUsableMask` keep working
  through the polygon path); `defaultBoxMask` accepts `"regular"` (centred at 70 % like rect and
  ellipse); `MASK_SHAPE_LABELS` gains "Polygon".
- `validate.ts` (`imageMask`): accept `"regular"`, clamp `sides`, normalise `rotation`.
- `store/actions.ts` (`startMaskTool`), `store/editor.ts` (`MaskTool`): allow the new tool.
- `Inspector.tsx` (`MaskSection`, `MASK_TOOLS`): a "Polygon" / "Hexagon" button that drops a
  default hexagon; when the active mask is `regular`, Sides and Rotation fields; the mask-edit
  handles resize the bounding box like rect/ellipse.
- Masks remain allowed on Protected assets (D10).

**Tests.** `mask.test.ts`: outline vertices for sides 6 rotation 0, hit-testing inside and
outside, fit-frame to a hexagon, validation clamps sides 2 -> 3 and 99 -> 24. E2E: place a hexagon
mask, change sides to 8, rotate, export, inspect the result.

---

## E. Frame style presets (after A)

Compositions of existing primitives - no renderer or schema change. `src/model/frameStyles.ts`
pure builders that wrap a selected image element (or are offered as a "Style" option in the
collage layout dialog):

- **Polaroid** - white card rect (shadow, corner radius) with a thicker bottom margin, a text
  caption placeholder under the photo, the photo frame on top.
- **Filmstrip** - dark card with rows of small rounded-rect sprocket holes above and below the
  photo, optional frame number text.
- **Mount** - thick white border and a subtle shadow.

The asset and its integrity stay untouched; every piece is an ordinary editable layer, and
"Remove style" is simply ungroup/delete. Tests: unit builders (bounds, names, assetId unchanged),
e2e apply + undo.

---

## F. Canvas presets 4:3 and 3:2

Add `{ label: "Landscape 4:3", width: 1440, height: 1080, group: "Banner" }` and
`{ label: "Photo 3:2", width: 1620, height: 1080, group: "Banner" }` to `SIZE_PRESETS` in
`src/model/defaults.ts` - matching ReelGrid's ratio list where it matters for stills.

---

## Decisions to record in `docs/DECISIONS.md` when built

- Schema v1 stays additive: new optional `Adjustments` fields, `ImageMask.shape: "regular"` with
  `sides` / `rotation`, slots created by collage layouts. Old documents validate unchanged, and
  packages round-trip.
- The integrity rule is unchanged: tone and filters apply only to assets marked Editable; masks
  and placement stay allowed on Protected assets.
- Collage frames are ordinary layers that use the existing slot mechanism, so no template engine
  or renderer change is needed.

## Already in Graphene (do not rebuild)

Canvas and ratio presets (16:9, 1:1, 4:5, 9:16, LinkedIn, A4), text anywhere, image borders
(stroke), solid / gradient / transparent backgrounds, crop and masks, layers and groups, undo,
high-resolution PNG / JPEG export, on-device storage with no account.

## Not applicable

Video, audio, speed, trim, music and per-cell sound balancing - that is Rhenium's side of the
plan (`accurova-rhenium/docs/plans/2026-12-15-collage-layouts.md`). Also out of scope: freeform
cell pulling (free placement is what the canvas already does), LUT files, AI background removal
(Phase 3), and automatic assignment of uploaded photos to frames ("Graphene never guesses which
photo is which").

## Validation for every item

`npm test`, `npm run typecheck`, `npm run build`, `npm run sample:prepare && npm run test:e2e`
(as CI runs them). No new dependencies.
