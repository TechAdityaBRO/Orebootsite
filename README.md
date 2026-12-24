# Oreboot website

A lightweight, responsive, static project website for [Oreboot](https://github.com/TechAdityaBRO/Oreboot).

## Local preview

Open `index.html` in a browser, or serve this directory with any static file server:

```sh
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Deployment

The site is designed for GitHub Pages and requires no backend, build step, package manager, or secrets. The repository's `CNAME` file is retained.

## Content policy

The page distinguishes early implementation, work in progress, and planned capabilities. It does not claim that Oreboot is a production-ready OS, hardened system, or currently supports hardware/filesystems that have not been validated. The releases link points to the Oreboot GitHub Releases page; this site does not fabricate downloads.

## Files

- `index.html` — semantic page structure and project content
- `styles.css` — responsive visual system
- `script.js` — accessible mobile navigation and footer year
