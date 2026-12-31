# Oreboot public website

A responsive, static homepage for [Oreboot](https://github.com/TechAdityaBRO/oreboot), inspired by the clarity and open-project navigation of public developer-platform homepages.

## Public access

The site is a static public landing page. Reading the overview, architecture, progress and documentation links does not require an Oreboot account or a sign-in. Links to GitHub may require a GitHub account for interactive actions such as opening issues or contributing, but public repository content can be browsed without signing in.

## Local preview

Open `index.html` in a browser, or run:

```sh
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Deployment

The site is static and designed for GitHub Pages. It requires no backend, build step, package manager, or secrets. The repository's `CNAME` file is retained.

## Content accuracy

The page distinguishes active Oreboot foundations, upstream source snapshots, work in progress, and planned capabilities. It specifically states that the imported LiberNT UEFI and x86 HAL sources are not integrated into Oreboot's build and do not establish hardware support. Release links point to the project's GitHub Releases page; no download artifact is fabricated.

## Files

- `index.html` — semantic homepage structure and project content
- `styles.css` — responsive visual system
- `script.js` — accessible mobile navigation and footer year
