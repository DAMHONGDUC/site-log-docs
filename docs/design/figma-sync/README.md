# Figma sync — log and how to resume

<dl><dd>

- Log of moving the HTML design pages ([design pages](..)) into Figma as editable layers, and the tools that do it.
- Last run: 2026-12-03: 11 calls, then stopped by the Figma MCP limit (Starter plan, View seat) while building page 04. Earlier stops: 2026-11-17, 2026-11-21. Figma does not say when the count resets: try again next month, or upgrade to a Full seat.

</dd></dl>

## Contents

<dl><dd>

1. [Status](#a-status)
2. [Left to do](#b-left-to-do)
3. [How it works](#c-how-it-works)
4. [Resume](#d-resume)

</dd></dl>

## A. Status

<dl><dd>

- File 1: [Site Log iOS Design](https://www.figma.com/design/uJZcCP6lzw8QTSkcu8uqvV/Site-Log-iOS-Design) (`uJZcCP6lzw8QTSkcu8uqvV`), plan `team::1667582086334207196` (Starter: 3 pages per file).
- File 2: [Site Log Design 2 (Flows, System design)](https://www.figma.com/design/zu0NNl06WsGX87HMRLs9oh) (`zu0NNl06WsGX87HMRLs9oh`), same plan, created 2026-12-03.

| Page | File | Figma page id | Built | State |
|---|---|---|---|---|
| 01 Foundations | 1 | `0:1` | 2026-11-21 | Up to date |
| 02 iOS | 1 | `54:2` | 2026-12-03 | Up to date: 15 groups in page frame `78:4`; checked by screenshot (Team and roles) |
| 03 Android | 1 | `54:3` | 2026-12-03 | Up to date: 15 groups in page frame `78:7263`; not checked by screenshot |
| 04 Flows | 2 | `0:1` | 2026-12-03 | Partial: header and flows 1–36 (7 of 9 chunks) in page frame `04 Flows`; flows 37–46 waiting |
| 05 System design | 2 | `1:80` | — | Empty page; all 29 carriers waiting |

- Waiting on file 2's page `04 Flows` (small 8 × 8 frames, safe to leave): the builder carrier (`1:2`, has `args.wrap`), `figx-c-f2a-008…009` (flows 37–46) and `figx-c-f2b-001…029` (page 05), exported 2026-12-03. If the HTML changes before the next run, delete them and export again.
- File 1 has no carriers left.
- Page 04 exports one chunk per 6 flows (`div.flow-batch` wrapped around them before export, see §D), so 46 flows build in 4 calls; the batch frames are still named `flow-batch`: rename them `Flows 1–6` … `Flows 43–46` in the next call.
- Removed from the old Page 1 (approved): the old `mockups/index.html` import and a stray text node.
- Each group is a frame named after its heading, inside one page frame (`args.wrap`, e.g. `01 Foundations`) so the canvas shows one label; pages 01–03 were wrapped by hand on 2026-12-03 (frames `77:2`, `77:3`, `77:4`); each screen is a frame named by its id and title (e.g. `A1 Face ID lock`) with a `phone` frame inside.

</dd></dl>

## B. Left to do

<dl><dd>

| # | Task | Calls (est.) |
|---|---|---|
| 1 | `create_session` on file 2 | 1 |
| 2 | Page 04: build the last 2 chunks (`page: '0:1', src: '0:1', prefix: 'figx-c-f2a', wrap: '04 Flows'`, builder `1:2`), then rename the `flow-batch` frames | 1 |
| 3 | Page 05: build all 29 chunks (`page: '1:80', src: '0:1', prefix: 'figx-c-f2b', wrap: '05 System design'`, `max: 29`; split in two if it times out), then remove the builder carrier | 1–2 |
| 4 | Screenshot check of one group on 03, 04 and 05 | 3 |
| 5 | Put the file 2 page links in the iOS and Android plans' Design sections, replacing "Not imported yet" | — |

- About 7 calls. Do the builds first and the read-only checks last.
- Any later change to the HTML pages makes the Figma copy stale: re-export the changed pages and rebuild them with `clear: true`.

</dd></dl>

## C. How it works

<dl><dd>

```mermaid
flowchart LR
    Page["HTML page<br/>(browser, 1600 wide)"] -->|figx.js: serialise each group| Server["server.mjs<br/>writes carrier .svg files"]
    Server -->|up.sh: POST to upload_assets URLs| Figma["Figma page<br/>(carrier = SVG with a base64 text)"]
    Figma -->|use_figma: decode + builder.js| Layers["Frames, text, vectors"]
```

| File | Role |
|---|---|
| [figx.js](figx.js) | In the browser: turns `::before` / `::after` into real spans, inlines `<img src=*.svg>`, serialises each chunk (boxes, fills, borders, radii, shadows, blur, text runs with font and line height, SVG icons) and posts it to the server as a carrier SVG |
| [server.mjs](server.mjs) | Local endpoint on port 8766 that writes each posted carrier to a folder |
| [up.sh](up.sh) | Uploads carriers, in name order, to the upload URLs from `upload_assets`; each becomes a frame named `figx-c-…` on the target page |
| [builder.js](builder.js) | Runs inside Figma: reads the carriers (`args.src` page, `args.prefix` name), builds the layers on `args.page` at the HTML positions, deletes the carriers; `args.clear` first removes the page's old frames; `args.wrap` puts every group in one page frame of that name. Stored in the file as the carrier `figx-builder` (`54:4`) so each `use_figma` call stays small |

- Why carriers: the Figma MCP here has no HTML import tool and the plugin sandbox has no `fetch`; uploads are the only way to move large data into the file.
- Fonts in Figma: IBM Plex Sans / Mono (iOS pages), Inter / JetBrains Mono (Android); all available in the file.
- Text that shares its lines with inline siblings (`as an <b>Inspector</b> on …`) exports as one single-line run per rendered line, so Figma cannot re-wrap it over its siblings (fixed 2026-12-03; pages 01–03 and 04 flows 1–36 were built before the fix: overlaps on R1, T5, N2, the 01 text styles and spacing boards, and 04 flows 15, 19, 22, 29 until those are exported and built again; the waiting carriers, flows 37–46 and page 05, are not affected).
- Known limits: SVG `<mask>` / `<clipPath>` are not imported (rounded `<svg>` elements are now wrapped in a clipping frame by `figx.js`); glass blur becomes a Figma background blur; scaled content (the flow cards at 50 %) is exported at its drawn size; SVG `marker-end` arrowheads become plain triangles.

</dd></dl>

## D. Resume

<dl><dd>

1. Start the design server and the export server (the `out` folder is git-ignored):

```bash
python3 -m http.server 8765 --directory docs/design
```

```bash
node docs/design/figma-sync/server.mjs "$PWD/docs/design/figma-sync/out"
```

- Run both from a terminal: the app's preview launcher cannot start `node` inside `Documents` (`EPERM uv_cwd`).

2. In the browser, open the page at 1600 px wide, load `/figma-sync/figx.js`, then export (page 01 first runs `__FIGX.inlineImgs()`):

| Page | Call |
|---|---|
| 04 Flows | First wrap every 6 `#app .flow` in a `div.flow-batch` (layout does not move), then `await __FIGX.exportPage('f2a', 'header.page-head, #app .flow-batch', '.flow-step, .phone')`: 9 chunks. `figx.js` reads the 50 % card scale from `getBoundingClientRect` / `offsetWidth` and scales text with it |
| 05 System design | `await __FIGX.exportPage('sys', 'header.page-head, #app > section.cmp', '')` |

3. `upload_assets` with `count` = number of chunks and the target `currentPageId`, then `OUT=out ./up.sh <page-id> figx-c-<prefix> <uuid…>`.
4. One `use_figma` per page with the wrapper below (`args.max` = chunks to build in that call; 7–8 groups fit).
5. In each file, upload `builder.js` again (the stored `figx-builder` predates `args.wrap`), or in file 2 once as its own carrier first (any name, e.g. `figx-builder`) and use that node id in the wrapper.

<details>
<summary>use_figma wrapper</summary>

```js
const D = (b64) => { const A = 'ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/'; const m = {}; for (let i = 0; i < 64; i++) m[A[i]] = i; const by = []; let buf = 0, bits = 0; for (const ch of b64) { if (ch === '=') break; const v = m[ch]; if (v === undefined) continue; buf = ((buf << 6) | v) & 0xffffff; bits += 6; if (bits >= 8) { bits -= 8; by.push((buf >> bits) & 255); } } let s = '', i = 0; while (i < by.length) { const b = by[i++]; if (b < 128) s += String.fromCharCode(b); else if (b < 224) s += String.fromCharCode(((b & 31) << 6) | (by[i++] & 63)); else if (b < 240) s += String.fromCharCode(((b & 15) << 12) | ((by[i++] & 63) << 6) | (by[i++] & 63)); else { const cp = ((b & 7) << 18) | ((by[i++] & 63) << 12) | ((by[i++] & 63) << 6) | (by[i++] & 63); s += String.fromCodePoint(cp); } } return s; };
const B = await figma.getNodeByIdAsync('54:4'); // builder carrier
const src = D(B.findOne(n => n.type === 'TEXT').characters);
const AF = Object.getPrototypeOf(async function () {}).constructor;
return await new AF('figma', 'D', 'args', src)(figma, D, { page: '<page id>', max: 7, bg: 'E6E7EA', wrap: '<page name>' });
```

- To build the carrier for `builder.js`: base64 the file into `<svg xmlns="http://www.w3.org/2000/svg" width="8" height="8"><text x="0" y="6" font-size="6">BASE64</text></svg>`.

</details>

</dd></dl>
