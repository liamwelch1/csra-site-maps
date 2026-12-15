# CSRA Site Maps

Interactive commercial real estate site maps for the Augusta, North Augusta and Aiken markets, prepared by Jordan Trotter Commercial Real Estate.

| Map | Link | Access |
|---|---|---|
| Enterprise Rent-A-Car — Footprint & Gap Analysis | https://liamwelch1.github.io/csra-site-maps/enterprise/ | Password-protected |
| Wingstop — Store Performance & Gap Analysis | https://liamwelch1.github.io/csra-site-maps/wingstop/ | Password-protected |

## How the maps are built
- **Renderer:** MapLibre GL JS 6.22 (vendored in `lib/maplibre/`, no CDN or API key needed)
- **Default basemap:** Esri World Imagery (current satellite release) with Esri road and place-label overlays; Esri Streets and USGS Topo as alternates
- **Template:** `templates/maplibre-site-map.html` — sidebar of site cards, clickable legend, popups with address/notes/links
- **Protection:** client maps are encrypted with StatiCrypt; the page only decrypts with the password
