# WME OneMap Overlay

A userscript that shows Singapore's **OneMap** basemap (from the Singapore Land Authority) as a comparison layer in the Waze Map Editor (WME). Use it to spot where Waze differs from Singapore's official map: a missing road, a name that doesn't match, an outdated junction.

> [!IMPORTANT]
> **For comparison only, until Waze approves OneMap as a source.**
> OneMap is published under the [Singapore Open Data Licence](https://www.onemap.gov.sg/legal/opendatalicence.html), which requires visible credit wherever its data is used. The Waze map doesn't credit OneMap, so copying roads, names or places from this layer isn't covered yet. Use it to *notice* differences, then confirm them with WME's own satellite imagery, Street View, a visit, or a source your community has approved.
> Approval has to come through Waze (other countries have had government sources cleared with credit added to [waze.com/legal/notices](https://www.waze.com/legal/notices)). This notice will change if that happens for OneMap.

It uses OneMap's **Default HD** style. The HD tiles are drawn at the normal on-screen size, so they look sharp on high-resolution screens without shrinking the labels.

This is not an official Waze or OneMap tool, and it comes as-is.

## Install

> **Install from Greasy Fork:** [https://greasyfork.org/en/scripts/606443-wme-onemap-overlay](https://greasyfork.org/en/scripts/606443-wme-onemap-overlay)

1. Install a userscript manager: [Tampermonkey](https://www.tampermonkey.net/) (Chrome, Edge, Firefox) or [Violentmonkey](https://violentmonkey.github.io/).
2. **Chrome only:** open `chrome://extensions`, click **Details** on Tampermonkey and turn on **Allow User Scripts**. If you don't see that toggle, turn on **Developer mode** at the top right instead. Without this, Chrome won't run the script and won't tell you why.
3. Open the [Greasy Fork page](https://greasyfork.org/en/scripts/606443-wme-onemap-overlay) and click **Install this script**. Updates arrive automatically on your userscript manager's normal check schedule.

You can also install straight from this repo by opening [`wme-onemap-overlay.user.js`](../../raw/main/wme-onemap-overlay.user.js), but you won't get automatic updates that way.

## Usage

1. Open [waze.com/editor](https://www.waze.com/editor) and go to Singapore.
2. Turn the layer on in either place (they stay in sync):
   - the **Layers** menu on the map: tick **OneMap (Default HD)**
   - the **Scripts** tab in the left sidebar: open **OneMap** and switch on **Show OneMap**
3. Zoom in to zoom 11 or closer. OneMap has no tiles further out.

## Features

- **One layer, no setup.** OneMap Default HD, ready to switch on.
- **Opacity slider.**
- **Sensible stacking.** The map sits above satellite imagery and below your roads and places. A switch moves it above them instead.
- **Lines-only colour.** OneMap tiles are solid maps, so a plain colour tint would turn the layer into one block of colour. Lines-only mode hides the map's background and recolours just the roads, outlines and labels, so differences from the Waze roads and the satellite photo stand out.
- **Shows at every zoom.** Zoom 11 to 19 uses OneMap's own tiles. Past zoom 19 it stretches the zoom-19 tiles, so the layer doesn't vanish when you zoom right in.
- **No wasted requests.** It doesn't ask for tiles outside Singapore or below zoom 11.
- **Works alongside other overlays.** It only moves its own layer, and only when that layer is out of place, so it can run together with WME OSM Overlay (or a similar overlay) without the two reshuffling the map every few seconds.
- **Remembers your settings** (show/hide, opacity, colour, stacking) in your browser's `localStorage`.
- **Attribution shown on the map** whenever the layer is on, as the OneMap licence requires.

## What it connects to

Map tiles from `www.onemap.gov.sg` are the only thing the script loads.

- It only uses the browser's normal image loading to fetch tiles. There are no `fetch` or XHR calls, no analytics and no remote code.
- It runs with `@grant none`. It has no `@connect`, `@require` or update URL, so the userscript manager gives it no extra powers and never fetches code for it.
- It doesn't read your edits, account or cookies, and it never changes the map. The only thing it stores is its own settings.

As with any map tile service, OneMap sees your IP address and which tiles your browser loads.

## Data and licence

Map data © [OneMap](https://www.onemap.gov.sg/), Singapore Land Authority, made available under the [Singapore Open Data Licence](https://www.onemap.gov.sg/legal/opendatalicence.html).

Showing the map in WME with that credit is fine. Copying from it into Waze is a different matter; see the notice at the top.

## Credits

This script is based on **[WME NLSC Overlay](https://github.com/lati0s/wme-nlsc-overlay)** by [lati0s](https://github.com/lati0s) and Waze Community Taiwan ([Greasy Fork](https://greasyfork.org/en/scripts/579472-wme-nlsc-overlay)). It does for Taiwan's NLSC maps what this one does for OneMap. The overall design follows theirs closely: the sidebar tab and controls, Layers menu sync, and how the overlay is placed between satellite imagery and the road layers. Several of those pieces were adapted from their code. Many thanks to them for working it out first and publishing it under MIT.

Portions adapted from WME NLSC Overlay, MIT License, Copyright (c) 2026 Waze Community Taiwan.

## License

[MIT](LICENSE)
