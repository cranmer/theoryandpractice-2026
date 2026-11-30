# Add Travel Map Post

Create a draft blog post with a travel map (arcs + 3D worldline) and photo gallery, generated from a folder of geotagged photos using the [travel-map](https://github.com/cranmer/travel-map) tool. Previous examples: `content/travel-map.md` (2025) and `content/travel-map-2026.md` (2026).

## Input
The user gives a folder of photos (typically one per destination, often iPhone HEIC files) and the year or title. Example: "make a travel map post for 2027 from ~/Downloads/2027 Kyle travel map".

## Conventions
- Year label: `<YEAR>` (e.g. 2027). Slug: `travel-map-<YEAR>`
- Post: `content/travel-map-<YEAR>.md`, with `Status: draft`
- Maps: `content/downloads/files/arcs_<YEAR>.html`, `content/downloads/files/worldline3d_<YEAR>.html`
- Config: `content/downloads/files/trip<YEAR>.yml` (kept so the maps can be regenerated)
- Photos: `content/images/travel-map-<YEAR>/IMG_XXXX.jpg`

## Instructions

### 1. Get the tool
Use an existing local clone of `cranmer/travel-map` if there is one (check `~/Documents/GitHub/travel-map`). Otherwise clone it into the scratchpad directory. Run `pixi install` in it. Run all tool commands with `pixi run ...` from the tool directory, and use absolute paths for inputs and outputs. Create output directories first, because the tool won't create them.

### 2. Extract locations
```bash
pixi run travel-map from-photos "<PHOTO_DIR>" -o <SCRATCH>/trip<YEAR>.yml
```
This reads the GPS location and date from each photo's EXIF data. The generated location names are placeholders like `Img 1234`.

### 3. Name the locations
- Find the place for each set of coordinates. Cross-check the dates against `content/presentations.yml`: most trips match a talk, which gives the venue name (e.g. "Fermilab", "IPAM, UCLA").
- Write the final YAML in the 2025 format: `title: ""`, `style: arcs`, `output: interactive`, `show_dates: true`, `date_format: '%b %d, %Y'`, `routes_from_home: true`, `trip_gap_days: 7`, then `locations` sorted by date. Home defaults to Madison.
- If two entries would share a name (e.g. two UCLA visits), make the names distinct.
- If the user adds photos later, run `from-photos` on just the new files (copy them into a temporary folder) and merge the results into the YAML in date order.

### 4. Generate the maps
```bash
pixi run travel-map generate trip<YEAR>.yml --style arcs -o .../arcs_<YEAR>.html
pixi run travel-map generate trip<YEAR>.yml --style worldline3d -o .../worldline3d_<YEAR>.html
```
Copy both files and the YAML to `content/downloads/files/`.

**Basemap check:** CARTO basemaps now require an API key, and without one they show "API KEY REQUIRED" tiles. Run `grep cartocdn` on the arcs output. If it matches, the tool predates the Esri fix (cranmer/travel-map PR #1). Use an up-to-date tool, or change the arcs style to use Esri's `Canvas/World_Light_Gray_Base` tiles. Issue #2 tracks adding a CARTO key option.

### 5. Convert the photos
**Don't use `sips`** for HEIC files. It handles EXIF rotation unreliably, and photos come out sideways. Use Pillow with pillow-heif (both are in the tool's pixi environment). It applies rotation correctly. Resize to an 800px maximum at JPEG quality 75 (about 100 KB per photo, which keeps the repo small) and save without EXIF, which also removes GPS data:

```bash
pixi run python -I -c "
import glob, os
import pillow_heif; pillow_heif.register_heif_opener()
from PIL import Image, ImageOps
out = '<REPO>/content/images/travel-map-<YEAR>/'
os.makedirs(out, exist_ok=True)
for f in sorted(glob.glob('<PHOTO_DIR>/*')):
    if os.path.splitext(f)[1].lower() not in ('.heic', '.jpg', '.jpeg', '.png'): continue
    im = ImageOps.exif_transpose(Image.open(f)).convert('RGB'); im.thumbnail((800, 800))
    im.save(out + os.path.splitext(os.path.basename(f))[0] + '.jpg', 'JPEG', quality=75)
"
```
Skip `.MP4`/`.MOV` files (Live Photo clips). Then make a contact sheet of thumbnails and **look at it** to confirm every photo is upright and to write captions.

### 6. Write the post
Use the `add-post` format. Metadata: `Title: Travel Map <YEAR>`, today's date, `Slug: travel-map-<YEAR>`, `Category: Blog`, `Tags: website, travel`, `Authors: Kyle Cranmer`, a `Summary`, and `Status: draft`. Body:
- A short intro that links to `{filename}travel-map.md` and the tool ([GitHub](https://github.com/cranmer/travel-map), [Gallery](https://theoryandpractice.org/travel-map/))
- `## The result` with `<iframe src="/downloads/files/arcs_<YEAR>.html" width="100%" height="500px" style="border: none;" allowfullscreen></iframe>`
- `## The worldline view`, with the same iframe for `worldline3d_<YEAR>.html`
- `## The photos`: a CSS grid gallery in date order (copy the `<style>` block and `<figure>` pattern from `content/travel-map-2026.md`). Each caption reads "Mon D – Place (event)".

### 7. Review
Run the `devserver` skill. The draft is at `http://localhost:8000/drafts/travel-map-<YEAR>.html`. Tell the user which captions or place names were guesses, so they can check them. Don't commit unless asked.
