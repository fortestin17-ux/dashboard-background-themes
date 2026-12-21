# Dashboard Background Themes

Five flat paper-cut SVG scenes and three photographs for use as dashboard or home-screen backgrounds, each with light/dark or time-of-day variants, still thumbnails and animated versions.

## Scenes

| Theme | id | Static files (`backgrounds/`) | Variants |
|---|---|---|---|
| Living coast | `coast` | `coast/coast-{dawn,day,dusk,night}.svg` | 4, chosen by local time (dawn 05-08, day 08-17, dusk 17-20, night otherwise) |
| Paper-cut hills | `paper` | `paper/paper-{light,dark}.svg` | light / dark |
| Coral reef | `reef` | `reef/reef-{light,dark}.svg` | light / dark |
| Limestone islands | `karst` | `karst/karst-{dawn,day,dusk,night}.svg` | 4, clock-driven |
| Koi pond | `koipond` | `koipond/koipond-{light,dark}.svg` | light / dark |

Photos (`backgrounds/photos/`, 1920x1080 WebP with 480x270 thumbnails in `thumbs/`): `photo-matterhorn-lake`, `photo-himalaya`, `photo-city-river`. Credits and licences are in `backgrounds/photos/CREDITS.md`.

## Files

```
backgrounds/manifest.json   every picker entry: id, label, files, thumbs, animated, licence
backgrounds/<theme>/        static SVGs
backgrounds/thumbs/         still previews (WebP)
backgrounds/photos/         photographs and their thumbnails
animated/final/             animated SVGs, same names as the static ones
```

## Using them

- Use as full-page backgrounds with `background-size: cover`; coast and karst anchor at `center bottom`. Put a label plate behind headings for legibility.
- Static SVGs contain no script and no external references.
- Animated SVGs are self-contained, loop on their own (30 s) with CSS keyframes and SMIL, stop under `prefers-reduced-motion`, and work as `<img>` or CSS `background-image`. Approximate sizes: koipond ~2.9 MB (0.75 MB gzip), reef ~1.5 MB, karst ~185 KB.
