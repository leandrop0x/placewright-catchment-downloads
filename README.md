# PlaceWright Catchment — Official Releases & Field Guide

**PlaceWright Catchment** is an on-device spatial catchment, continuous-angle Space Syntax (`NACH` & `NAIN`), Building-Level Urban Network Analysis (`Sevtsuk UNA`), and 6-Tier Probabilistic Network-Huff retail demand application for **macOS**, **iPadOS / iOS**, and **Android**.

## Download Latest Release (`v0.4.2` · Build 12)

👉 **[Download macOS Universal Installer (`.dmg`, Apple Silicon & Intel — Signed & Notarized)](https://github.com/leandrop0x/placewright-catchment-downloads/releases/latest)**

### What's New in `v0.4.2` (Build 12)
- **Fixed Stage 4 → Stage 5 Isolate FFI Handoff:** Resolved a Dart `Isolate.run` closure-capture bug (`DynamicLibrary`) so all 6 stages transition seamlessly on iPadOS, iOS, Android, and macOS.
- **Accelerated 3.5–5.0 km OSM Pipeline & Spatial Solver:** Compact gzipped `out geom qt` / `out center qt` / `rel(bw)` Overpass acquisition, `O(1)` spatial grid indexing, CSR Brandes Space Syntax with Horvitz–Thompson stratified origin sampling, and bounded UI roof rendering (completing a 5.0 km / 156k-building study in ~7 seconds of solver time).
- **Configurable PlaceWright PDF Report Exporter:** Export multi-page A4 architectural PDF reports directly from any study with active scenario/variable toggles, live map viewport capture, and PlaceWright footermarks.

### Installation (macOS)
1. Download **`PlaceWright-Catchment-0.4.2+12.dmg`** from **[Releases](https://github.com/leandrop0x/placewright-catchment-downloads/releases/latest)**.
2. Open the `.dmg` and drag **PlaceWright Catchment** into **Applications**.
3. Launch **PlaceWright Catchment** (Apple Developer ID signed & notarized — opens directly with Gatekeeper).
