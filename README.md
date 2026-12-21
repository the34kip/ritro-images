# RitroHub images

Public image storage for RitroHub game covers and gallery images, served off the main server.

## Layout

- `listings/` — listing cover and gallery uploads (was `/data/uploads/listings/`)
- `mirrored/` — mirrored listing images (was `/data/uploads/mirrored/`)
- `gallery/` — site gallery uploads (was `/data/uploads/gallery/`)

## URLs

- jsDelivr: `https://cdn.jsdelivr.net/gh/the34kip/ritro-images@main/<path>`
- raw: `https://raw.githubusercontent.com/the34kip/ritro-images/main/<path>`

## Adding images

Use the `ingest` GitHub Action (workflow_dispatch) with a newline-separated list of paths under
`https://ritrohub.ir/data/uploads/`; it downloads them here and commits.
On the site, `python scripts/github_images.py --sync` rewrites local `/data/uploads/...`
listing paths to the jsDelivr URLs once the files are in this repo.
