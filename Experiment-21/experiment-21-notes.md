# Experiment 21: Responsive Testing and Optimization Notes

Compared `baseline/experiment-21-unoptimized.html` against `experiment-21.html` and `experiment-21.css`:
- Added `<meta name="viewport">` and replaced fixed `920px` width and floated `320px` images with responsive CSS Grid.
- Moved inline styles into external `experiment-21.css` for cleaner caching.
- Added `width`/`height` attributes, `fetchpriority="high"` on `assets/event_banner.png`, and `loading="lazy"` + `decoding="async"` on gallery images.
- Set `preload="metadata"` and `poster="assets/event_banner.png"` on `<video>` and `<audio>` elements.
- Tested mobile stacking (`360px`) and desktop layout (`1280px`) with zero horizontal scrolling.
