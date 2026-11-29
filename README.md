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
the 1200 × 630 preview with `rsvg-convert` (librsvg), run from this directory.
The source uses `kaizend-logomark.png` and Glacial Indifference, with Noto Sans
as a fallback when the website font is not installed locally:

```sh
rsvg-convert --output assets/images/kaizend-social-preview.png assets/images/kaizend-social-preview.svg
```

After deploying an updated image, refresh cached previews using LinkedIn Post
Inspector and Facebook Sharing Debugger.

## Original website

The pre-redesign website and project files are preserved in `archive/original/`.
View the original page at http://localhost:8000/archive/original/index.html.

The homepage immediately before the content revision is preserved at
`archive/before-content-revision/index.html`.
