# kaizend-website

Static website for PythonPH Kaizend. The page uses `index.html`, `styles.css`,
`script.js`, the original `kaizend-logo.svg`, and supporting photographs in
`assets/images/`.

## Preview locally

Run from this directory:

```sh
python3 -m http.server 8000
```

Open http://localhost:8000.

## Social preview image

The homepage uses `assets/images/kaizend-social-preview.png` for social sharing.
Its editable source is `assets/images/kaizend-social-preview.svg`. To regenerate
the logo raster and the 1200 × 630 preview with `rsvg-convert` (librsvg) and the
Noto Sans font installed, run from this directory:

```sh
rsvg-convert --width 620 --output assets/images/kaizend-social-logo.png kaizend-logo.svg
rsvg-convert --output assets/images/kaizend-social-preview.png assets/images/kaizend-social-preview.svg
```

After deploying an updated image, refresh cached previews using LinkedIn Post
Inspector and Facebook Sharing Debugger.

## Original website

The pre-redesign website and project files are preserved in `archive/original/`.
View the original page at http://localhost:8000/archive/original/index.html.

The homepage immediately before the content revision is preserved at
`archive/before-content-revision/index.html`.
