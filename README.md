# PlaceWright Catchment — Official Releases & Field Guide

**PlaceWright Catchment** is an on-device spatial catchment, continuous-angle Space Syntax (`NACH` & `NAIN`), Building-Level Urban Network Analysis (`Sevtsuk UNA`), and 6-Tier Probabilistic Network-Huff retail demand application for **macOS**, **iPadOS / iOS**, and **Android**.

## Download Latest Release (`v0.4.1`)

👉 **[Download macOS Universal Installer (`.dmg`, Apple Silicon & Intel — Signed & Notarized)](https://github.com/leandrop0x/placewright-catchment-downloads/releases/latest)**

### What's New in `v0.4.1` (Build 10)
- **6-Stage Disk-Streamed OpenStreetMap Pipeline:** Splits live OSM downloads into Street Network, Retail & Walkable POIs, Land-Use & Barangay Zones, and Tiled Building Footprints with an illustrated 6-step live progress view and off-main-thread spatial solver (prevents memory spikes on iPad & iPhone).
- **Configurable PlaceWright PDF Report Exporter:** Export multi-page A4 architectural PDF reports directly from any study with active scenario/variable toggles, live map viewport capture, and PlaceWright footermarks.
- **Building-Level Urban Network Analysis (`400m / 800m / 1,200m`):** Raw unfiltered Reach, 0–9 Land-Use Mix + Normalized Shannon Entropy, and Sevtsuk UNA Gravity ($\beta = 0.00217\text{ m}^{-1}$).

### Installation (macOS)
1. Download **`PlaceWright-Catchment-0.4.1+10.dmg`** from **[Releases](https://github.com/leandrop0x/placewright-catchment-downloads/releases/latest)**.
2. Open the `.dmg` and drag **PlaceWright Catchment** into **Applications**.
3. Launch **PlaceWright Catchment** (Apple Developer ID signed & notarized — opens directly with Gatekeeper).
