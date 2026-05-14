# Frequently Bayesian, brand kit

Logo files for frequentlybayesian.net and email signatures.

## What's in here

```
svg/
  wordmark.svg              primary wordmark, ink + rust on transparent
  wordmark-on-dark.svg      cream + rust, for dark backgrounds
  wordmark-mono.svg         single-color ink version (no rust)
  monogram.svg              primary monogram, ink circle with cream f and b
  monogram-on-light.svg     same as primary, named for clarity in usage
  monogram-outline.svg      transparent ring variant (ink stroke only)
  horizontal-lockup.svg     monogram + wordmark + "Corey Abramson · consulting" tagline

png/
  wordmark@1x.png           600 x 120
  wordmark@2x.png           1200 x 240   (use this in email signatures)
  wordmark@3x.png           1800 x 360
  wordmark-on-dark@2x.png   1200 x 240
  monogram@1x.png           200 x 200
  monogram@2x.png           400 x 400
  monogram@3x.png           600 x 600
  favicon-32.png            browser tabs
  favicon-64.png
  favicon-128.png
  favicon-512.png           PWA / app icon
```

## Where each file goes

Website header or hero: wordmark.svg

Site favicon: favicon-512.png as the source, then export 32 / 64 / 128 from it (or use the included sizes directly).

Email signature: horizontal-lockup.svg if your client supports SVG (most modern webmail does). Otherwise wordmark@2x.png embedded inline.

Social avatars (LinkedIn, X, GitHub): monogram@2x.png or monogram@3x.png.

Anywhere the background is dark: the -on-dark variants.

Print or single-color contexts (faxed contracts, embossing, watermarks): wordmark-mono.svg.

## Colors

```
Ink     #0e3a48     primary, body type, monogram fill
Rust    #c8553d     accent, the bell curve
Cream   #faf7f0     background, cream type on dark
```

In tailwind config or CSS variables:

```css
:root {
  --color-ink: #0e3a48;
  --color-rust: #c8553d;
  --color-cream: #faf7f0;
}
```

## Typography

The SVGs reference a font stack: Inter, Helvetica Neue, Segoe UI, system-ui, then fallbacks. If you want consistent rendering across machines, swap to one of these and embed the webfont:

- Inter (free, Google Fonts) is the safe modern default
- IBM Plex Sans (free) has a slightly technical feel that fits the analytics work
- General Sans (free for personal, paid commercial) is the most distinctive of the three
- Söhne (paid) if you want premium polish

To swap, edit each SVG and replace the `font-family` attribute. Or open in Figma / Illustrator and convert text to outlines so the file is fully self-contained and font-independent. Outlining is the safer move for the final brand assets.

The PNGs were rendered with DejaVu Sans Bold (the only medium-weight sans available in the build environment). They look good but the actual feel will sharpen once you re-render with your chosen typeface.

## Clear space

Keep a margin of half the cap-height around the wordmark on all sides. For the monogram, keep a margin equal to one quarter of the circle's diameter. Don't crowd the logo with other elements.

## Don't

- Don't recolor the bell curve to anything other than rust (or ink, in the mono version)
- Don't stretch or skew the wordmark
- Don't separate the bell curve from the wordmark
- Don't put the colored wordmark on a busy photographic background, use the on-dark or mono variant instead

## Regenerating

The generator script lives at `generate.py` in this kit. Edit colors, type, or geometry there and re-run. Requires Python 3 and Pillow.
