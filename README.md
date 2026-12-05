# Gilbreath Triangle

An interactive, zoomable view of the **Gilbreath triangle** for up to the first **1,000,000 primes**. The whole thing is a single self-contained HTML file with no dependencies and no build step.

The top row holds the primes. Each row below it holds the absolute differences of neighbouring entries in the row above:

```
2   3   5   7   11  13  17  19  23  29 …
  1   2   2   4   2   4   2   4   6  …
    1   0   2   2   2   2   2   2  …
      1   2   0   0   0   0   0  …
        1   2   0   0   0   0  …
```

**Gilbreath's conjecture** says the first entry of every row after the primes is `1`. It has been checked far beyond a million primes but never proven.

## Running it

Open `gilbreath.html` in any modern browser. To view it from other devices on your network, serve the folder:

```sh
python3 -m http.server 8765 --bind 0.0.0.0
```

Then visit `http://<your-ip>:8765/gilbreath.html`.

## Controls

| Action | How |
| --- | --- |
| Pan | Scroll, drag, or arrow keys |
| Zoom | Ctrl/⌘ + scroll, pinch, double-click (Shift + double-click zooms out), `+` / `−` |
| Top-left corner | **Top** button or `0` |
| Whole triangle | **Fit all** button or `F` |
| Readable numbers | **Numbers** button |
| Largest prime gap | **Biggest gap** / **2nd biggest gap** buttons |
| Inspect a cell | Hover it to see its row, position and value |

The **Primes** menu switches between 10,000, 100,000 and 1,000,000 primes. The **Layout** menu switches between a centred triangle and a left-aligned staircase.

Squares are coloured by value: 0 is dark, the leading 1s are gold, 2 is teal, and larger values go through blue, violet and pink to warm colours. The prime row is slate. Numbers fade in once a square is roughly 13–20 px wide and disappear when you zoom out. Long primes appear only once their square is big enough to fit them.

## How it handles a million primes

A million primes give a triangle of about 500 billion cells, which is far too many to store. The viewer relies on two observations:

1. **Large values die out quickly.** Values above 2 only survive the first *K* rows: 97 rows for 100,000 primes and 147 rows for 1,000,000. Below that, every entry is `1` (the first column) or `0`/`2`.
2. **On `{0, 2}`, the absolute difference is XOR.** If each deep row is stored as a bitset with `bit = value / 2`, the next row is `b[i] XOR b[i+1]`. Stepping down `2^m` rows at once is a single pass, `b[i] XOR b[i + 2^m]`, because binomial coefficients mod 2 vanish for every other offset (Lucas's theorem).

So the data is stored in three tiers:

- **Rows 1 … K−1** are stored as bytes while they're dense with large values. Once fewer than 1 in 8 entries is outside `{0, 2}`, a row is stored as a bitset plus a short sorted list of the exceptions.
- **Rows ≥ K** are bitsets rebuilt on demand from checkpoints saved every 64 rows, or every 2,048 rows for a million primes. Each row is built in a few XOR passes from the nearest checkpoint, or in one pass from a recently computed row 2^m above it. Rows are cached up to 64 MB.
- **When zoomed out**, deep rows snap to a power-of-two grid so each sampled row is one pass from the previous one.

Rendering samples one cell per CSS pixel into an `ImageData` buffer, then draws the numbers on top at full device resolution.

For a million primes, building the data takes about 1.3 s and uses roughly 150–185 MB of memory.

## Correctness checks

During development the viewer's values were compared with a straightforward row-by-row computation:

- Every cell matched for triangles of 3,000 and 4,000 primes.
- Windows of cells matched at rows 50, 300, 5,000 and 123,457 of the million-prime triangle.
- Every sampled first-column entry was `1`.
- The biggest-gap buttons matched a full sort of the gaps. The largest gaps found are 72 (10,000 primes), 114 (100,000) and 154 (1,000,000).
