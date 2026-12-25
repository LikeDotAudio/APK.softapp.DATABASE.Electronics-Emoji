# DATABASE.Electronics-Emoji contracts

## Symbol module format

`symbols/<file>.js`: `export default { name, category, svg }`, where `svg` is inline SVG text (`symbols_contract.py:45` `parse()`).

| Rule | Kept at |
|---|---|
| Category is one of: Primitive Components, Logic Gates, Colour Variants, Logic Gates (Colour) | `symbols_contract.py:21` |
| `symbols/index.js` imports and lists each module once | `check.py` |
| `export const version` is semver (now `1.0.0`); minor = added, major = renamed or removed | `symbols/index.js:6-10` |
| Default export is one ordered array | `symbols/index.js:95` |

## Slug and PNG names

`slug(name, category)`: lower case, runs of non-alphanumerics become `-`, trimmed, plus `-color` when the category contains colour or color. Twins: `symbols/slug.js:8` (browser) and `symbols_contract.py:33` (Python). PNG sizes: `18X18` and `72X72` (`symbols_contract.py:18`). Small renders have hard alpha edges (cutoff 80, `renderPNG.py:63`).

## Command line

| Command | Result |
|---|---|
| `python3 check.py` | exit 0 = consistent, 1 = drift |
| `python3 renderPNG.py` | writes all PNG files |
| `python3 server.py` | HTTP on `127.0.0.1:8093` (`server.py:31-32`); exit 0 if the same tree already answers, 1 if another program holds the port (`server.py:74`) |

## Environment

`APK_EMOJI_PORT` (default 8093), `server.py:31`.

## Manifest and app descriptions

`display.json`: id `ElectronicsEmoji`, `entry: gallery.htm`, no topic. Each of `gallery.htm`, `index.html` and `proof.htm` calls `APKSoftapp.describe` and names the problem codes `unsupported_browser` and `fetch_failed`.

## External standards

SVG, ES modules, Unicode (the proposal in `index.html`).
