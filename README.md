# Oreboot website

A lightweight, responsive, static project website for [Oreboot](https://github.com/TechAdityaBRO/oreboot).

## Local preview

Open `index.html` in a browser, or serve this directory with any static file server:

```sh
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Deployment

The site is static and designed for GitHub Pages. It requires no backend, build step, package manager, or secrets. The repository's `CNAME` file is retained.

## Content policy

The site distinguishes implemented foundations, unintegrated upstream source imports, work in progress, and planned capabilities. It does not describe Oreboot as a production-ready OS, claim that the LiberNT bootloader is integrated, or imply that a bootable desktop image is currently available. Release links point to the Oreboot GitHub Releases page; the site does not fabricate downloads.

## Files

- `index.html` — semantic page structure and project content
- `styles.css` — responsive visual system
- `script.js` — accessible mobile navigation and footer year
