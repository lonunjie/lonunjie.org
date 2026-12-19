# The SeedLife (lonunjie) mark

The mark is a thick ring cut open on the right so that it reads as a **C**. Every part of it carries meaning. The files are
`public/images/lonunjie-icon.svg` (black), `lonunjie-icon-ink.svg`, `public/img/mark.svg` and `public/img/favicon.svg`; they
all share the same drawn path.

## What it means

- **The circle** is the world and the universe: things left to gravitate settle into a sphere, and a sphere drawn flat is a
  circle. A circle has no corner and no front. It is the same in every direction, so it stands for belonging, fairness and
  equality, and for unity, in the way the Ubuntu logo uses a circle of people.
- **The ring radiates outward** from its centre. That is SeedLife's aim: to spread life.
- **The cut** is made at the tetrahedral bond angle, arccos(−1/3) ≈ 109.47°, the angle between the bonds of a carbon atom
  joined to four others (as in diamond or methane). The ring is turned so the opening faces right and the shape reads as
  a **C**, for carbon: the basis of life on Earth, all life as we still know it.
- **The proportions** of the ring are 5 : 3 : 2 (outer radius : inner radius : ring width). 2, 3 and 5 are consecutive
  Fibonacci numbers, the numbers that turn up in living growth (seed heads, pine cones, leaf spirals), and their ratios
  are the closest small-number steps toward the golden ratio φ ≈ 1.618.

## Measured geometry (checked 2026-12-19)

Measured from the path in `public/images/lonunjie-icon.svg` (1200 × 1200 canvas) by sampling every curve segment:

| Quantity | Measured | Ideal |
|---|---|---|
| Centre | (600, 600) | (600, 600) |
| Outer radius | 500.4 (spread 0.13) | 500 |
| Inner radius | 299.6 (spread 0.13) | 300 |
| Ring width | 200.8 | 200 |
| Outer : inner | 1.670 | 5/3 = 1.667 |
| Inner : width | 1.492 | 3/2 = 1.5 |
| Cut angle (lines fitted to both straight edges) | 109.50° | arccos(−1/3) = 109.47° |
| Where the cut edges meet | (600.6, 600.0), the centre | the centre |
| Direction the opening faces | 0.2° from horizontal, to the right | 0° |

So the cut matches the carbon bond angle to within 0.03°, and its two edges point straight at the centre.

The ring is **not** exactly golden. With a true golden ring the inner radius would be the outer radius divided by φ
(309.0 for an outer radius of 500, a ring width of 191.0), and outer : inner and inner : width would both be 1.618. The
drawn ring is 5 : 3 : 2 to within 0.3%, which is 3% wider than golden. Fibonacci 5 : 3 : 2 is the honest description;
"the golden ratio, as Fibonacci numbers approach it" is the fair way to tell it.

## Exact construction

To redraw the mark cleanly, on a 1200 × 1200 canvas: centre (600, 600), outer radius 500, inner radius 300, and remove a
wedge of 109.47° centred on the rightward horizontal (54.74° above and below it).

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 1200">
  <path d="M888.68 191.75A500 500 0 1 0 888.68 1008.25L773.21 844.95A300 300 0 1 1 773.21 355.05Z"/>
</svg>
```

The current files are a trace of an earlier drawing and match this construction to within about one unit in 1200, apart
from the slightly softened corners where the cut meets the ring.

## Other file

`public/assets/bimi/lonunjie.svg` is a different, older mark (a white L in a navy circle) kept at that path because the
BIMI DNS record points mail clients to it. It does not follow this geometry.
