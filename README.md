# yoru-home

A Chrome home page: a rainy Japanese night street as a living ASCII scene, with a clock and four editable links.

## Files
- `index.html` - the whole page (no dependencies)
- `photos/night-street.jpg` - the 2400x1350 background

## Use it
It must be served from a web address (the ASCII layer reads the image's pixels, which browsers block on `file://`). GitHub Pages works:

1. Upload these files to your repo (Add file -> Upload files, keep the `photos` folder).
2. Settings -> Pages -> Deploy from branch -> main / root.
3. Set `https://<you>.github.io/<repo>/` as Chrome's home page / startup page.

If opened from `file://`, the page shows the plain photo instead.

## Controls
- `ascii` / `photo` button (bottom) or `P`: switch between ASCII tiles and the real photo
- Gear (top right): look, detail, dim, flicker, weather amount and type, fireflies/lanterns, speed
- Links: click a slot to open, `+` to add; keys `1`-`4`; Esc closes panels

## Change the photo
Replace `photos/night-street.jpg` (keep the name, or edit `PHOTOS` in `index.html`). Best is a true 16:9 image. Starting slider values go in the `tune` field of `PHOTOS`.

## About the wide image
Your original is portrait, so the wide frame was made by keeping it sharp in the center and extending the sides with mirrored, progressively blurred, darkened copies. It is a reconstruction, not new scenery. For a better result, outpaint the photo to 16:9 with an image generator and drop it in as `night-street.jpg`.

## Privacy
Everything in a public Pages repo is public. Strip location metadata from photos first.
