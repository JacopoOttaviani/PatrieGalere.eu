# Changelog

All notable changes to this project are documented here, in reverse chronological order.

---

## 2026-12-05

### Changed
- **The JacopoOttaviani.com bar** — the dark header becomes the bar shared by Jacopo's projects (Bombe a Roma, Ecomostri, Rome, StradeMortali, Italia Fragile): the Moka and "JacopoOttaviani.com" link to the site (the Italian or English home, following the language switch), "›" and "PatrieGalere" say where you are, and the right end keeps this map's tagline with the data date, the death count and the Italiano / English switch. The bar's look lives in `bar.css` (copied unchanged in every project) with the Jost font in `fonts/` (SIL Open Font License); the page sets only its colours. The side panels and the legend start under the bar through one `--bar-h` value (62 px, 48 px at 900 px and below). The PatrieGalere logo leaves the header; the favicon is unchanged.

---

## 2026-11-27

### Changed
- **Basemap without labels** — the OpenFreeMap Positron basemap now hides every label layer (place names, road names and shields, POIs, water names), so only land, water, roads and borders sit under the markers, at every zoom level. Labels are hidden by layer type rather than by name, so any label layer added upstream stays hidden too. The no-WebGL fallback (OpenStreetMap raster tiles) is unchanged.

### Fixed
- **English page load error** — opening `/en/` threw `ReferenceError: chartsReady is not defined`: `setLang('en')` runs at the end of the main script, before the Overview script that declares `chartsReady`, so the language switch stopped halfway. The rest of it now runs too: the death counter is formatted in English (2,504) and popups are rebound with English content. The check is guarded in all three pages.

---

## 2026-09-08

### Fixed
- **Basemap** — CARTO stopped serving its Positron basemap anonymously and now stamps every tile with an "API KEY REQUIRED" watermark. Replaced with [OpenFreeMap](https://openfreemap.org/) Positron vector tiles (MapLibre GL via `maplibre-gl-leaflet`), which keep the same light-grey cartography with no API key, no account and no usage cap. Falls back to OpenStreetMap raster tiles where WebGL is unavailable.

---

## 2026-05-21

### Added
- **"Altre iniziative" panel** — new sidebar with links to related organisations and civic projects, bilingual (IT/EN), accessible via dedicated button in the bottom bar
- **"Buy me a coffee" button** — Ko-fi link in the bottom bar, bilingual (IT/EN), with tooltip on hover

---

## 2026-05-20

### Added
- **Favicon (SVG + PNG)** — site icon added in both vector and raster formats; linked in `index.html` ([`1af4c35`](../../commit/1af4c35), [`70be27b`](../../commit/70be27b))
- **English version** — full bilingual support added alongside the Italian interface ([`fc97a8b`](../../commit/fc97a8b))

### Fixed
- **Sidebar layout** — sidebars corrected and expanded with additional project information ([`4edccc8`](../../commit/4edccc8))
- **Filter spacing** — spacing inconsistencies between filter elements resolved ([`fc97a8b`](../../commit/fc97a8b))

### Initial release
- **First commit** — core application launched: interactive map (`index.html`), Italian regional geodata (`italy.geojson`), and prison deaths dataset (`morti.carcere.xls`) ([`8819137`](../../commit/8819137))
