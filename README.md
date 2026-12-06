# i c o n i c_pics

> Photos beautiful enough to be album covers, iconic enough to never forget.

A dark, minimal gallery site that shows iconic photos as square "album cover" tiles — no captions, just the pictures. No build step, no database: one `index.html`, a `photos/` folder and a `photos.json` file.

## Screenshots

| Gallery | Viewer |
|---|---|
| ![Gallery](docs/galeri.png) | ![Viewer](docs/goruntuleyici.png) |

| Mobile |
|---|
| <img src="docs/mobil.png" width="320"> |

## Features

- Random order on every visit
- Square album-cover grid, numbered tiles (`no. 01`, `no. 02` …), no text under the photos
- Full-screen viewer: just the photo by default; an info panel appears only if you add a title/story/place/year
- Keyboard (← → Esc) and swipe navigation
- Tag filters
- **+ Add photos** / drag & drop for an instant in-browser preview
- Responsive (2 columns on phones)

## Adding photos

1. Put the image in `photos/` (e.g. `photos/bridge.jpg`). Square (1:1) crops look best.
2. Add an entry to `photos.json`:

```json
[
  {
    "file": "bridge.jpg",
    "title": "Bridge",
    "by": "muba14",
    "place": "Istanbul",
    "year": 2026,
    "tags": ["city", "night"],
    "story": "A short story behind this shot.",
    "focus": "50% 0%"
  }
]
```

Only `file` is required. `tags` create the filter buttons. `focus` moves the square crop (CSS `object-position`, e.g. `50% 0%` keeps the top). The other fields only appear in the full-screen viewer.

## Run locally

`photos.json` is loaded with `fetch`, so open the site through a small server instead of double-clicking the file:

```bash
python -m http.server 8000
# http://localhost:8000
```

## Deploy on GitHub Pages

**Settings → Pages → Build and deployment → Source: Deploy from a branch**, branch `main`, folder `/ (root)`. The site will be at `https://<username>.github.io/iconic_pics/`.

## GitHub Actions

`.github/workflows/check.yml` runs on every push. It checks that `photos.json` is valid and that every listed `file` exists in `photos/`, and names the entry if one is missing.

## Structure

```
iconic_pics/
├── index.html        # the site (HTML + CSS + JS in one file)
├── photos.json       # photo list
├── photos/           # images
├── docs/             # README screenshots
└── .github/workflows/check.yml
```
