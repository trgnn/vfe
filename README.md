# View From Elsewhere

A gallery of virtual photography: screenshots taken in the 2D and 3D worlds of video games, curated into albums, series and collections.

Live at https://vfe.trgnn.com

## How it works

- `site/` is the whole site: static HTML, CSS and vanilla JS, no framework and no build step. One page (`index.html`) renders every view from query params (`?album=`, `?series=`, `?collection=`, `?mix=`), from the data in `site/data/vfe.json`.
- Images are not in the repo. They are served from `cdn.trgnn.com/vfe` (Cloudflare R2), switched by `VFE_MEDIA_BASE` in `site/js/config.js`.
- Each image comes in three versions: a thumbnail for the grid (AVIF), a full-screen image (AVIF) and a download (JPEG).

## The back-office

```bash
npm install
npm run admin    # http://localhost:4340/admin/ — and a preview of the site at /, with the local images
                 # (its footer links back to the back-office; the chevron at the top left of the admin goes to the site)
```

- **Albums, Series**: create one, fill in its name, era and credits, then drop the masters (PNG, TIFF or JPEG) on its page. They're added in the natural order of their names (`shot (2)` before `shot (10)`), then drag them into place. The star marks a featured image.
- **Collections**: groups of albums.
- **Starred**: the Explore menu's mixes (the first one is the home page) and pinned items.

The same actions from the command line:

```bash
npm run -s vfe -- list
npm run -s vfe -- import album metroExodus ~/Exports/metro    # create if needed, add a folder of masters
npm run -s publish                   # mirror the images to the cdn, then commit site/ and push: the push deploys
```

Publishing is that one command (the back-office has no Publish button); a bare `git push` would put pages online without their new images. Needs Node 22 or later. Publishing needs the cdn repo at `~/Projects/trgnn/trgnn/cdn`, whose `sync.sh` mirrors the media (rclone, and the 1Password CLI `op` for the Cloudflare token).

## Deploy

The site is a Cloudflare Worker serving static assets (`wrangler.jsonc`), deployed by Workers Builds on every push to `main`. Album media is excluded from the deploy (`site/.assetsignore`).

## Versions

`tools/tag-release.sh v2.2 "Short description"` bumps `VFE_VERSION` (shown in the footer), commits and tags. It never pushes: `git push --follow-tags`.
