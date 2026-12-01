# Print & mount — A4 panels onto an A0 board

Printing mechanics only. The research content is in `poster_text.md` and the
slides themselves.

## What to print

`panels.pdf` — 13 pages, A4 **landscape** (297 × 210 mm), exported from
`panels.pptx`.

## Capacity

- By area, floor(A0 / A4) = **16**. A0 landscape is 1189 × 841 mm; A4 landscape
  is 297 × 210 mm.
- Practical layout with trim + gutters: trim **5 mm off each edge** of every A4
  print → **287 × 200 mm** panel, then leave **10 mm gutters** between panels.

## Layout: 13 panels in a 4 × 4 grid (last 3 cells blank)

- Block size: 4 × 287 + 3 × 10 = **1178 mm** wide; 4 × 200 + 3 × 10 = **830 mm**
  high.
- Centered on A0 landscape → outer margins **5.5 mm on every edge**.
- Place panels left→right, top→bottom in page order. The bottom row holds panel
  13 then 3 **blank** cells; do not stretch content to fill them (or use one for
  a small QR/credit).

```
A0 LANDSCAPE (1189 × 841 mm)  —  4 cols × 4 rows, 287×200 panels, 10 mm gutters
┌─────────────────────────────────────────────────────────┐  ← 5.5 mm top margin
│  [ 1 ]   [ 2 ]   [ 3 ]   [ 4 ]                            │
│  [ 5 ]   [ 6 ]   [ 7 ]   [ 8 ]                            │
│  [ 9 ]   [10 ]   [11 ]   [12 ]                            │
│  [13 ]   [   ]   [   ]   [   ]  ← 3 blank cells           │
└─────────────────────────────────────────────────────────┘  ← 5.5 mm bottom margin
   ↑ 5.5 mm side margin
```

Reading order is one argument: 1 title → 2 question&answer → **3 data & setup**
→ 4 why OLS fails → 5 instrument → 6 first stage → 7 headline figure →
**8 Table 1** → 9/10/11 three stress tests (WLS, big-move probit/logit,
DiD) → 12 DiD numbers → 13 limitations.

## Steps

1. **Print `panels.pdf` at 100% / Actual size.** Do NOT select "Fit to page" —
   scaling breaks the grid math. Landscape, A4, one page per sheet, best quality.
2. **Trim 5 mm off each edge** of every sheet (287 × 200 mm finished).
3. On the A0 board, mark the grid: 5.5 mm margins all around, 287 mm columns and
   200 mm rows separated by 10 mm gutters.
4. Glue panels 1–13 in reading order; leave the final 3 cells blank.

## Fonts / export checks (done)

- Slide size verified 297 × 210 mm; PDF pages verified 842 × 595 pt (A4
  landscape).
- Exported from PowerPoint; spot-checked for clipping and font substitution.
  Greek (β), subscripts, ≈/≤/→ render via PowerPoint's font fallback.
- Body text enlarged for A0 viewing distance (headings ~34 pt, body 18–27 pt,
  table text 15 pt, captions 14 pt on the A4 master).

## A0 fit preview

`a0_preview.png` is a scaled render of the full 4×4 board for checking fit
before printing. It is NOT the print file — always print `panels.pdf` itself.
