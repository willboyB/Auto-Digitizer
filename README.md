# BobbinWeave: Pics to PES

Turn a flat-colour drawing (PNG or JPG) into machine embroidery files, in the browser. Built for a **Brother SE725**, so it saves `.pes` (and `.dst`) files and respects the machine's limits. It runs on an iPad in Safari and needs no server: everything happens on your device.

## Use it

Open `index.html` through any web host (see below), pick an image or use the sample flower, then work down the numbered steps. Press **Save embroidery files** to download a zip with the `.pes` and `.dst`. On an iPad the zip lands in the Files app. Open it there, copy the `.pes` to a USB stick and plug that into the machine.

## Host it on GitHub Pages (works from an iPad)

1. Create a new repository on github.com. Free Pages needs a public repository.
2. Unzip this package, then upload everything in it: **Add file → Upload files**, and drag in the contents.
3. **Settings → Pages → Build and deployment → Deploy from a branch → `main` / `(root)` → Save.**
4. After a minute the page is at `https://YOUR-NAME.github.io/REPO-NAME/`.
5. In Safari open that address, then **Share → Add to Home Screen** for an icon. The icon comes from `apple-touch-icon.png`, which must sit next to `index.html` (as must `favicon.png`, the browser tab icon).

Netlify Drop, Cloudflare Pages or any static host also work: only `index.html` is needed to run the tool. Fonts load from Google Fonts when online and fall back to system fonts otherwise.

## What it does

- **Digitizing:** finds the colours and shapes, keeps thin dark lines as outlines, keeps petals and other touching shapes separate, and lets you click a shape to change how it is stitched.
- **Fabric:** a fabric type (Comfort Colors tee, Gildan sweatshirt, towel, dri-fit) sets pull compensation, density, satin and fill underlay and, for towels, a knockdown layer. All values are starting points to tune on a test patch, and each can be changed by hand.
- **Stitch types:** fill (layered), satin, satin line, running (1 to 5 passes, bean or whole-line), cross-hatch, auto. Satin and running borders on fills.
- **Sewing order:** big fills first and outlines last by default. Move threads up and down to change it. Click a shape and choose "Later" or "Last" to split it into its own thread of the same colour, so it can sit on top of other shapes.
- **Path planning:** orders shapes and sews some backwards to cut jumps, and hides travel stitches inside shapes.
- **Design check:** tiny and long stitches, long jumps, dense spots, hoop fit, stitch count.
- **Preview:** realistic thread view, original-image compare slider, sewing video at 1 to 10x speed that shows jumps and thread changes. It can record the video.
- **SE725 limits:** designs capped at 100 mm, 100,000 stitches, 100 x 100 mm hoop. Pick "Other" as the machine to lift the caps.
- **File output:** `.pes` (version 1 with a PEC stitch section, 61-colour Brother palette) and `.dst`.

## Known limits

- **Not yet tested on the real machine.** The `.pes` writer is checked against an independent decoder written from the format notes, so it can't catch a misreading of the format. Load a test file on the SE725 and check the preview, size and colours (backlog M5.4).
- No trim commands are written, so jumps must be snipped by hand.
- The `.pes` file has no drawing blocks, and the preview thumbnails inside it are blank.
- Everything is one HTML file. Splitting it up is on the backlog (M4).
- Not tested on a real iPad.

## Repository layout

| Path | What it is |
| --- | --- |
| `index.html` | The whole app. Open this. |
| `docs/BACKLOG.md` | Tickets and plans. Part A is this page, Part B is a possible desktop/server version built on Ink/Stitch. It lags behind the page, so read `docs/PROGRESS.md` too. |
| `docs/PROGRESS.md` | What has been built since the backlog was last updated, and which tickets it covers. |
| `tests/` | Node tests for the stitch engine and `pesread.py`, an independent `.pes` decoder. |
| `python/embroider.py` | Early command-line version. Older than the page: no check, video, `.pes` or machine limits. |
| `legacy/stitchcheck/` | An earlier Flask app that inspects a `.dst`. Not part of the page. |

## Tests

```
mkdir -p tests/out && cd tests/out
node ../stress.js 7 60                    # seed, number of random images
python3 ../pesread.py $(cat fzfiles.txt)  # decode the .pes files it wrote

pip install pillow && python3 ../make_rgba.py   # once, for the next three
node ../plantest.js                       # jumps with path planning on and off
node ../passtest.js                       # running-stitch passes
node ../ordtest.js                        # thread order
```

The tests load the engine straight out of `index.html` (the `<script id="core">` block), so there is nothing to build. GitHub Actions runs the stress test on every push.

## Editing

`index.html` has two scripts: `core` (pure functions: digitizing, stitch generation, file writers, no page access) and `page` (the interface). Keep new engine code in `core` so the tests can reach it.

## Licence and credits

No licence is set yet, which means all rights are reserved. Add one (MIT is common) before inviting others to reuse it. Stitch types follow the documented behaviour of [Ink/Stitch](https://inkstitch.org/docs/stitch-library/), written from scratch; no Ink/Stitch code is copied, because it is GPL-3.0. The file format notes come from the public EduTech Wiki pages for PES and PEC.
