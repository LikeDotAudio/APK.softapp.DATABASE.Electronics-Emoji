# DATABASE.Electronics-Emoji contracts

## Symbol module format

`symbols/<file>.js`: `export default { name: "…", category: "…", svg: \`<svg …>…</svg>\` }`, with inline SVG text. The Python side reads it with regular expressions, so `name` and `category` must be double-quoted (`symbols_contract.py:28-30`, `:45-53`). `index.js` and `slug.js` are not symbols (`:17`).

| Rule | Kept at |
|---|---|
| Category is one of: Primitive Components, Logic Gates, Colour Variants, Logic Gates (Colour) | `symbols_contract.py:21-26` |
| `symbols/index.js` imports each module once and lists it | `check.py:42-53` |
| `export const version` is semver (now `1.0.0`); minor = added, major = renamed or removed | `symbols/index.js:6-10`, `check.py:54` |
| The default export is one ordered array | `symbols/index.js:95-106` |
| Slugs are unique; PNG folders hold exactly the slugs | `check.py:57-68` |

## Slug and PNG names

`slug(name, category)`: lower case, runs of non-alphanumerics become `-`, trimmed, plus `-color` when the category contains `colour` or `color`. Twins: `symbols/slug.js:8-12` (browser) and `symbols_contract.py:33-38` (Python); `check.py:70-86` compares them with `node`, if present. PNG files: `symbols/18X18/<slug>.png` and `symbols/72X72/<slug>.png`, RGBA, transparent background (`symbols_contract.py:18`, `renderPNG.py:57`). The 18 px renders have hard alpha edges (cutoff 80, `renderPNG.py:62-63`, `:103-107`).

## Command line

| Command | Result |
|---|---|
| `python3 check.py` | exit 0 = consistent, 1 = drift; `FAIL`/`OK` lines |
| `python3 renderPNG.py` | deletes and rewrites all PNG files; needs `cairosvg` and `Pillow` (`renderPNG.py:40-52`, `:71-75`) |
| `python3 server.py` | HTTP on `127.0.0.1:8093`, opens `gallery.htm`; exit 0 if the same tree already answers, 1 if another program holds the port (`server.py:31-39`, `:74-90`) |
| `npm test` | `node --test tests/*.test.mjs` |

## Environment

`APK_EMOJI_PORT` (default 8093), `server.py:31`. The page fix text also names it (`gallery.htm:133`).

## HTTP

The server is a static file server bound to `127.0.0.1`. A second start reads the first 4096 bytes of `/symbols/index.js` from the holder of the port and compares them with the local file (`server.py:38`, `:48-65`).

## Pages

| Page | Contract | Kept at |
|---|---|---|
| `gallery.htm` | 60, 18 and 72 px inline SVG, grouped by category; each SVG has `role="img"` and an `aria-label` | `gallery.htm:47-112` |
| `index.html` | the Unicode proposal; APKTable ids `emoji-frequency-sources`, `emoji-selection-factors`, `emoji-frequency-proof` | `index.html:322`, `:394`, `:599-627` |
| `proof.htm` | one row per symbol with links | `proof.htm:135-255` |

The per-symbol search wording is keyed by the exact module `name` in both `index.html:520-567` and `proof.htm:135-180` (two separate maps that differ in some entries). Both build Google Search, Video, Trends and Books Ngram links with `elephant` as the comparator (`index.html:569-573`).

## Manifest and app descriptions

`display.json`: id `ElectronicsEmoji`, `entry` and `app` = `gallery.htm`, `kind: web`, `class: artifact`, group `Pipeline` / `01 · Event`, no topic. Each of `gallery.htm`, `index.html` and `proof.htm` calls `APKSoftapp.describe` and `showProblem` with the codes `unsupported_browser` (opened as `file://`) and `fetch_failed` (`gallery.htm:118-136`, `index.html:632-653`, `proof.htm:260-278`).

## External standards

SVG, ES modules, the Unicode emoji proposal format. The proposal text states CC0 1.0 for the artwork and cites IEC 60617 / ANSI Y32.2 (`index.html:296-303`).

## Audit coverage

Read line by line: `.gitignore`, `check.py`, `display.json`, `package.json`, `server.py`, `renderPNG.py`, `symbols_contract.py`, `gallery.htm`, `proof.htm`, `index.html`, `tests/table.test.mjs`, `symbols/index.js`, `symbols/slug.js`, and two symbol modules as samples (`resistor.js`, `wire.js`). Sample of the PNG format: `symbols/18X18/wire.png`, `symbols/72X72/wire.png`.

Not read: the other 79 `symbols/*.js` modules and the other PNG renders (data of one format), `tests/apk-table-shim.cjs` (a test DOM stub, a variant of the one read in CAPTURE.midiCSVwriter), `vendor/`, `README.md` and other documentation pages.
