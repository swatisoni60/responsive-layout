# One-page responsive site

A simple personal page that works on a phone and on a laptop. It uses plain HTML and CSS only.

## How to run it

1. Download or clone this repo.
2. Open `index.html` in a browser.

To check the layouts, open DevTools (F12), turn on device mode and try 375px (phone) and 1280px (laptop).

## What it has

- **Mobile layout (the default):** one column, image at the top, then About, Projects and Experience.
- **Desktop layout (800px and wider):** two columns. The intro and image stay on the left while the content scrolls on the right.
- **Real content:** about me, three projects and an internship.
- **Images that do not overflow:** `img { max-width: 100%; height: auto; }` in `style.css`.

## Decisions

- I wrote the mobile styles first and added one `@media (min-width: 800px)` block for the desktop layout. There are only two layouts, as the brief asks.
- I kept the design plain on purpose: one font pairing, one link colour, no cards or effects. The task is about layout, not decoration.
- `overflow-wrap: break-word` on `body` stops long words or links pushing the page wider than 375px.
- The image is a simple SVG drawing so the repo needs no photo files. It can be replaced with a real photo by changing the `src` in `index.html`.

## Check for horizontal scroll

At 375px width in DevTools, run this in the console. It should print `true`:

```js
document.documentElement.scrollWidth <= window.innerWidth
```

## Files

```
index.html
style.css
desk.svg
README.md
```
