# aitch

Live at **[0xaitch.github.io/aitch](https://0xaitch.github.io/aitch/)**

## Stack

- **Plain HTML, CSS and JavaScript** in a single `index.html`. No framework, no build step and no dependencies.
- **CSS** is inline. It uses custom properties for theming, CSS grid and flexbox for layout, and keyframe animations for the background.
- **JavaScript** is vanilla and inline. It uses `IntersectionObserver` for scroll reveals and `requestAnimationFrame` for the cursor spotlight. It respects `prefers-reduced-motion`.
- **Fonts:** Inter and JetBrains Mono from Google Fonts.
- **Hosting:** GitHub Pages, served straight from `main`. Every push to `main` goes live in a minute or two.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole site |
| `favicon-32.png` | Browser tab icon |
| `icon-192.png` | Android / bookmark icon, also used in the top bar |
| `apple-touch-icon.png` | iOS home screen icon |

## Run locally

Open `index.html` in a browser. To serve it the way Pages does:

```
python -m http.server
```

Then go to http://localhost:8000.
