# DATABASE.Electronics-Emoji manual

## Purpose

This repository holds 81 schematic symbols. It gives a gallery, PNG pictures and a proposal to add the symbols to Unicode.

## Before you start

- You need Python 3 and a web browser.
- To render PNG files, you need `cairosvg`, `Pillow` and the Cairo library.

## Install and start

1. Open a terminal in the repository folder.
2. Run `python3 server.py`.
3. The server opens `http://127.0.0.1:8093/gallery.htm` in your browser.

To use a different port, set `APK_EMOJI_PORT`.

CAUTION: Do not open `gallery.htm` from a file. The page stays empty without a server.

## Operate

1. Scroll the gallery. Symbols are in four categories.
2. Read the name below each symbol.
3. To use a picture, take the file from `symbols/18X18/` or `symbols/72X72/`.
4. To read the Unicode proposal, open `/index.html`. Print it on letter paper.
5. To see search evidence for each symbol, open `/proof.htm`.

To add or change a symbol:

1. Edit the module in `symbols/`.
2. Add the module to `symbols/index.js`.
3. Raise `version` in `symbols/index.js`.
4. Run `python3 renderPNG.py`.
5. Run `python3 check.py`.

CAUTION: `renderPNG.py` deletes the old PNG files before it writes new ones.

## Screen

The gallery shows each symbol three times: at 60, 18 and 72 pixels. The picture shows the first size.

![Gallery of schematic symbols](../📸Shots/gallery.png)

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| Empty grid | The page came from `file://`. | Run `python3 server.py`. |
| Port is in use by another program | A different server holds 8093. | Set `APK_EMOJI_PORT` to a free port. |
| `Missing dependency 'cairosvg'` | The library is absent. | Run `pip install cairosvg Pillow`. |
| `check.py` reports a missing PNG | You did not render. | Run `python3 renderPNG.py`. |
| `check.py` says the twin test is skipped | `node` is not on the path. | Install Node.js or add it to the path. |

## Limits

- The server listens on `127.0.0.1` only.
- The symbols are not in Unicode. The proposal asks for that.
