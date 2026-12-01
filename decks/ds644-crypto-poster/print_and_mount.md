# Print & mount — A4 panels onto an A0 board

Printing mechanics only. The research content is in `poster_text.md` and the
slides themselves.

## What to print

`panels.pdf` — 11 pages, A4 **landscape** (297 × 210 mm), exported from
`panels.pptx`.

## Capacity (why 11 panels fit)

- By area, floor(A0 / A4) = **16**. A0 landscape is 1189 × 841 mm; A4 landscape
  is 297 × 210 mm.
- A clean grid is **4 columns × 4 rows** of A4-landscape = 1188 × 840 mm, i.e.
  the whole A0 with ~0.5 mm to spare per edge. That is a no-gap ideal, not a
  forgiving glue layout.
- Practical layout with trim + gutters: trim **5 mm off each edge** of every A4
  print → **287 × 200 mm** panel, then leave **10 mm gutters** between panels.

## Chosen layout: 11 panels in a 4 × 3 grid (one cell blank)

- Block size: 4 × 287 + 3 × 10 (gutters) = **1178 mm** wide;
  3 × 200 + 2 × 10 = **620 mm** high.
- Centered on A0 landscape → outer margins **5.5 mm horizontal, 110.5 mm
  vertical** (top and bottom).
- Place panels left→right, top→bottom in page order. The 12th cell
  (bottom-right) stays **blank** (or use it for a small QR/credit); do not stretch
  content to fill it.

```
A0 LANDSCAPE (1189 × 841 mm)  —  4 cols × 3 rows, 287×200 panels, 10 mm gutters
┌──────────────────────────────────────────────────────────┐  ← 110.5 mm top margin
│  [ 1 ]   [ 2 ]   [ 3 ]   [ 4 ]                             │
│  [ 5 ]   [ 6 ]   [ 7 ]   [ 8 ]                             │
│  [ 9 ]   [10 ]   [11 ]   [   ]  ← blank                    │
└──────────────────────────────────────────────────────────┘  ← 110.5 mm bottom margin
   ↑ 5.5 mm side margin
```

If you prefer no vertical margin, switch to the **4 × 4 / 16-panel** arrangement
(5.5 mm on every edge) and split the denser panels — but 11 sparse panels read
better from a distance.

## Steps

1. **Print `panels.pdf` at 100% / Actual size.** Do NOT select "Fit to page" or
   "Shrink oversized pages" — scaling breaks the grid math. Landscape, A4,
   one page per sheet, best quality.
2. **Trim 5 mm off each edge** of every sheet (287 × 200 mm finished). A guillotine
   cutter with a ruler guide is cleaner than scissors.
3. On the A0 board, mark the grid: 5.5 mm left margin, 110.5 mm top margin, then
   287 mm columns and 200 mm rows separated by 10 mm gutters.
4. Glue panels 1–11 in reading order; leave the last cell blank.

## Fonts / export checks (done)

- Slide size verified 297 × 210 mm; PDF pages verified 842 × 595 pt (A4
  landscape).
- Exported from PowerPoint; spot-checked for clipping and font substitution.
  Greek (β), subscripts and ≈/≤ render via PowerPoint's font fallback.
- Body text was enlarged for A0 viewing distance (headings ~33 pt, body
  18–26 pt, captions 14–18 pt on the A4 master).

## A0 fit preview

`a0_preview.png` is a scaled render of the full board for checking fit before
printing. It is NOT the print file — always print `panels.pdf` itself.
