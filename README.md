# Vectorly — Open SVG Library

A static HTML/CSS/JavaScript icon discovery and editing interface.

## Run
Open `index.html` in a modern browser. Search requires an internet connection because the app queries the public Iconify API and loads SVG files on demand. No API key is required.

## Included
- Search across the public Iconify icon catalogue (hundreds of thousands of open-source icons across 200+ collections).
- Paginated results and lazy-loaded previews.
- Browser-local favorites.
- SVG color, size and rotation controls.
- SVG and PNG downloads; copy SVG markup.
- Responsive layout and dark mode.

## Dataset / embedding note
This ZIP does not contain 500,000 SVG files. Bundling that many source assets would create a very large distribution and requires preserving each collection's license and attribution files. Instead, this app searches the upstream catalogue and fetches only the SVGs a visitor opens. This keeps the project lightweight while making a very large catalogue discoverable. It is not an offline 500,000-icon archive.

## Licensing
Iconify aggregates independent icon collections. Licenses vary by collection and may include MIT, Apache-2.0, ISC, CC-BY and others. Check the original collection's license and attribution requirements before reuse. Documentation: https://iconify.design/docs/icons/icon-data.html and https://iconify.design/docs/api/.

## Deployment
Upload this folder to a static host such as GitHub Pages, Netlify or Cloudflare Pages. For offline or fully self-hosted use, download specific icon sets and include their original license files.
