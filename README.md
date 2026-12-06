# Night home page

A Chrome home page: a clock, four link tiles, and your own night photos turned into a glowing ASCII
tile scene (or shown as the plain photo, or anything in between). Petals, snow or rain fall through
it, fireflies and paper lanterns drift, and neon signs and windows flicker.

The three photos in `photos/` (`sample-street`, `sample-shrine`, `sample-river`) are **placeholders I
drew so the page works out of the box**. Replace them with your own.

## Put your photos in

1. Put each photo in the `photos/` folder. Landscape photos work best on a computer screen.
   Make them about 1920-2400 px wide as JPEGs: bigger files only slow the page down.
   Photos taken on a phone often carry the location where they were taken. Remove it before
   uploading (re-saving or exporting the photo usually does), especially for a public repo.
2. Open `index.html` in a text editor and edit the `PHOTOS` list near the top of the script:

```js
{ name: 'Shibuya', file: 'photos/shibuya.jpg', weather: 'rain',   fireflies: false, lanterns: true,  pos: [0.5, 0.5] },
{ name: 'Kyoto',   file: 'photos/kyoto.jpg',   weather: 'petals', fireflies: true,  lanterns: false, pos: [0.5, 0.7] },
```

- `name` is the label at the bottom.
- `weather` is `'petals'`, `'snow'`, `'rain'` or `'none'`.
- `fireflies` / `lanterns` turn those on or off for that scene.
- `pos` is which part of the photo stays in view when the screen is a different shape than the photo:
  `[0.5, 0.5]` is the middle, `[0.5, 1]` keeps the bottom, `[0, 0.5]` keeps the left.

## Controls

- **Bottom bar:** pick a scene, or switch between the photo and the ASCII version (also the **P** key).
  **S** goes to the next scene.
- **Gear (top right)**, remembered per scene in your browser:
  - **Look**: from plain photo to full ASCII, with every mix in between.
  - **Detail**: how many tiles across (chunky to fine).
  - **Dim**: darkens the scene so the clock stays readable.
  - **Flicker**: how much the neon and windows flicker.
  - **Weather amount** and a type picker (as in the photo, petals, snow, rain, none).
  - **Fireflies & lanterns** and **Speed**.
- **Links:** four tiles under the clock. Hover one and click "edit", or click "+" to add. Keys **1-4** open them.
  Icons are pulled from each site automatically. The default list is `LINKS` in `index.html`.

## Hosting (GitHub Pages)

Upload everything (`index.html`, `README.md` and the `photos` folder) to your repo, then
Settings -> Pages -> Deploy from a branch -> main / root. Use that address as your Chrome home page.
It has to be opened from a web address: if you open `index.html` as a local file, the browser
will not let the page read the photo's pixels, so it shows the plain photo with a note.
A GitHub Pages repo is public, so everyone can see the photos you put in it.

Tip: if a photo does not show, check the file name in the `PHOTOS` list matches the file exactly,
including capital letters.
