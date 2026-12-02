# Print & mount — single A0 poster from 16 A4 tiles

The **primary** deliverable is the continuous A0 poster `poster.pdf`. To hand-print
and assemble it, print `poster_a4_tiles.pdf` (16 A4-landscape sheets), trim, and
butt-join. (The 13-panel `panels.pdf` is kept only as an archive.)

## What prints

`poster_a4_tiles.pdf` — **16 pages**, A4 landscape. Each page carries one
**287 × 200 mm** slice of the poster, centred on the A4 with a **5 mm white
margin** on every edge (inside typical printer no-print borders). Each slice is
**clipped**, so nothing bleeds past its edge into a neighbour.

## Assemble (4 × 4 grid)

- The 16 slices form a **1148 × 800 mm** image = the poster's content block,
  which sits centred on A0 (1189 × 841 mm) with ~20.5 mm A0 margins.
- Print order is **row-major from the top-left**: page 1 = top-left, page 4 =
  top-right, page 5 = second row left, … page 16 = bottom-right.

```
 A0 (landscape)         4 columns × 4 rows of 287×200 mm slices
 ┌───────────────────────────────────────────────┐  ~20.5 mm A0 margin
 │  1   2   3   4                                  │
 │  5   6   7   8                                  │
 │  9  10  11  12                                  │
 │ 13  14  15  16                                  │
 └───────────────────────────────────────────────┘
```

## Steps

1. **Print `poster_a4_tiles.pdf` at 100% / Actual size** (landscape, A4, one
   page per sheet, color). Do NOT "fit to page" — that rescales the slices.
2. **Trim the 5 mm white margin off all four edges** of each sheet, down to the
   printed content edge (a guillotine/ruler is cleanest). The trim line is the
   edge of the colored content.
3. **Butt-join** the trimmed sheets edge-to-edge in the 4×4 order (no gutters —
   the content is continuous across seams). Tape on the back.
4. Mount the assembled 1148 × 800 mm sheet centred on the A0 board.

## Checks (done)

- Poster is one A0 page (1189 × 841 mm); 16 tiles each exactly A4 (297 × 210 mm).
- Each slice is clipped to 287 × 200 mm — verified no cross-tile bleed.
- Trimmed slices reconstruct the poster seamlessly (no gaps, no overlap).
- Body ~22 pt, headings ~27 pt, captions ~16 pt — readable at poster distance.
