# Feasibility Report: Adding OpenRailwayMap Data Layers to Organic Maps

**Date:** August 16, 2026  
**Scope:** Investigation of integrating OpenRailwayMap layers into Organic Maps  
**Repository:** github.com/nlefler/organicmaps

---

## Executive Summary

Adding OpenRailwayMap data to Organic Maps is **feasible and relatively straightforward**. The app already has well-established infrastructure for:

1. **Railway data** - Basic railway/train station POIs from OpenStreetMap
2. **Multiple visualization styles** - MapCSS styling system with support for different zoom levels
3. **Overlay/raster tiles** - XYZ raster tile provider for background imagery
4. **Public transport layers** - Experimental GTFS transit support with Subway layer rendering
5. **Layer toggle UI** - Settings and UI controls for enabling/disabling map features

**Timeline estimate:** 2-4 weeks for a production-ready implementation, depending on scope.

---

## Current State of Railway Features in Organic Maps

### 1. Railway Data from OpenStreetMap

Organic Maps already processes OpenStreetMap railway data during map generation:

**Classificator types** (from `data/mapcss-mapping.csv`):
- `railway|rail|main` - Main railway lines (~1M usages)
- `railway|rail|branch` - Branch railway lines (~500k usages)
- `railway|rail|service` - Service railway lines (~1M usages)
- `railway|station` - Train/railway stations
- `railway|halt` - Railway halts
- `railway|tram_stop` - Tram stops
- `railway|level_crossing` - Level crossings

**Search categories** (from `data/categories.txt`):
- `railway-station|railway-halt|building-train_station` - Searchable as "Train Station"
- `railway-tram_stop` - Searchable as "Tram"

### 2. Styling System (MapCSS)

Located in `data/styles/*/include/`, using MapCSS for declarative styling:
- **Subways.mapcss** - Subway/light rail/monorail rendering
- **Icons.mapcss** - POI icons and visibility rules
- **Basemap.mapcss** - Land features and backgrounds
- **Roads.mapcss** - Road network and bridges

Example subway styling (from Subways.mapcss):
```mapcss
node|z13-[railway=station][transport=subway]
{icon-image: subway-s.svg;}
node|z15-[railway=station][transport=subway]
{icon-image: subway-m.svg;}
```

### 3. Existing Public Transport Infrastructure

The app has experimental **GTFS (Google Transit Feed Specification) support** for detailed public transport:
- Full transit routing with transfers
- Schedule-aware routing
- Multiple transit types (bus, train, ferry, etc.)
- Separate transit section in `.mwm` map files
- "Subway layer" visualization

See `docs/EXPERIMENTAL_PUBLIC_TRANSPORT_SUPPORT.md` for details.

### 4. Raster Tile Provider System

**RasterTileProvider** (`libs/map/raster_tile_provider.hpp`) supports:
- Standard XYZ web-mercator tiles
- URL templates with {z}, {x}, {y} placeholders
- Disk-based LRU caching (configurable size)
- Coverage area constraints (lat/lon bounds)
- Configurable min/max zoom levels
- Real-time reconfiguration without restart

**Example URL format:**
```
https://host/{z}/{x}/{y}.png
```

---

## OpenRailwayMap Data Sources

### What OpenRailwayMap Provides

[OpenRailwayMap.org](https://www.openrailwaymap.org/) offers several specialized railway map layers:

1. **Railway lines layer** - Rendered railway network with different line types
   - URL: `https://tiles.openrailwaymap.org/standard/{z}/{x}/{y}.png`
   - Shows: Track density, gauge, electrification status (color-coded)
   - Coverage: Most of Europe, parts of Asia, some coverage elsewhere

2. **Signals layer** - Railway signals and switches
   - URL: `https://tiles.openrailwaymap.org/signals/{z}/{x}/{y}.png`
   - Shows: Signal locations, types, and orientations (for enthusiasts/professionals)
   - Lower adoption value for general users

3. **Maxspeed layer** - Speed restrictions on tracks
   - URL: `https://tiles.openrailwaymap.org/maxspeed/{z}/{x}/{y}.png`
   - Shows: Numerical speed limits (km/h) on different track segments
   - Professional/specialist interest

4. **API access** - Direct data access (Overpass API)
   - Can query specific features in GeoJSON format
   - More flexible but requires client-side rendering

### Licensing & Attribution

- **Data source:** OpenStreetMap (ODbL 1.0 license) - **compatible with Organic Maps**
- **Tiles:** OpenRailwayMap (ODbL)
- **Attribution required:** Must display attribution on maps using these tiles
- No API key required for tile access

---

## Implementation Approaches

### Approach 1: Raster Overlay (Simplest)

**Overlay OpenRailwayMap raster tiles on top of existing map**

**Advantages:**
- ✅ Minimal code changes (reuse existing RasterTileProvider)
- ✅ No map regeneration required
- ✅ Works with offline maps (if tiles pre-downloaded)
- ✅ Quick implementation (1-2 weeks)
- ✅ Already proven pattern (settings system supports background tiles)

**Disadvantages:**
- ❌ Visual blending may not be perfect
- ❌ Memory usage for cached tiles
- ❌ No intelligent zoom-level adaptation
- ❌ Can't interact with individual railway segments

**Implementation path:**
1. Add settings option for "Railway layer" toggle
2. Configure RasterTileProvider with OpenRailwayMap URLs
3. Wire UI toggle to enable/disable layer
4. Add attribution text
5. Test on multiple platforms

**Code locations:**
- Settings UI: `iphone/`, `android/`, `qt/`
- Settings backend: `libs/platform/settings.hpp`
- Raster integration: `libs/map/framework.cpp` (SetBackgroundTiles method)

---

### Approach 2: MapCSS Styling Layer (Recommended)

**Render railway data using enhanced MapCSS styling in existing map**

**Advantages:**
- ✅ Integrates naturally with existing OSM data
- ✅ No external tile downloads
- ✅ Works fully offline
- ✅ Consistent visual styling with rest of map
- ✅ Can display additional attributes (gauge, electrification, etc.)
- ✅ Better performance (no extra rendering layer)

**Disadvantages:**
- ⚠️ Requires map regeneration (takes hours for full world)
- ⚠️ Data may be less complete than OpenRailwayMap layer (OSM varies by region)
- ⚠️ Need OSM tag mapping for gauge/electrification info
- ⚠️ Implementation complexity (2-3 weeks)

**Implementation path:**
1. Add OSM tags to `mapcss-mapping.csv`:
   - `railway:gauge` (standard, narrow, broad)
   - `electrified` (yes/no)
   - `service` tags refinement
2. Enhance MapCSS styling in `data/styles/*/include/`:
   - Create `Railways.mapcss` with detailed styling
   - Add gauge-specific line widths/colors
   - Add electrification indicators
   - Zoom-level dependent labels
3. Add search category for "railway lines" in `categories.txt`
4. Run `tools/unix/generate_drules.sh`
5. Build test maps and validate
6. Add "show railway details" toggle to UI

**Code locations:**
- Type mapping: `data/mapcss-mapping.csv`
- Styling: `data/styles/*/include/Railways.mapcss` (new)
- Category search: `data/categories.txt`
- Build generator: `tools/unix/generate_drules.sh`

---

### Approach 3: Hybrid GTFS Integration (Most Complete)

**Incorporate railway data into GTFS transit system**

**Advantages:**
- ✅ Leverages existing transit infrastructure
- ✅ Can show railway schedules and timetables
- ✅ Supports routing with transfers
- ✅ Professional-grade accuracy
- ✅ Handles complex rail networks

**Disadvantages:**
- ❌ Complex implementation (3-4 weeks)
- ❌ Requires extensive GTFS data sourcing
- ❌ GTFS coverage for trains is spotty globally
- ❌ Significant map file size increase
- ❌ Experimental feature (not production-ready yet)

**Would require:**
1. Sourcing GTFS feeds with rail data (many countries/regions)
2. Running GTFS converter tool on all feeds
3. Configuring map generation pipeline
4. UI enhancements for rail-specific features

---

## Recommendation

**Start with Approach 1 (Raster Overlay)** for quick MVP:
- Immediate value with minimal complexity
- Separate concern from core mapping
- Can be enabled/disabled by users
- Foundation for future iterations

**Then migrate to Approach 2 (MapCSS)** for long-term:
- Better integration with offline capability
- More data completeness over time (as OSM improves)
- Better performance and visual consistency
- Users don't need external bandwidth for tiles

---

## Technical Details for Implementation

### Architecture Overview

```
┌─────────────────────────────────┐
│  Platform UI (iOS/Android/Qt)   │
│  Settings → Railway Layer Toggle │
└────────────┬────────────────────┘
             │
┌────────────▼────────────────────┐
│   Framework Layer               │
│   • SetBackgroundTiles()        │
│   • SetRailwayLayerEnabled()    │
└────────────┬────────────────────┘
             │
┌────────────▼────────────────────┐
│  RasterTileProvider / MapCSS    │
│  • Request/cache tiles          │
│  • Render overlay               │
└────────────┬────────────────────┘
             │
┌────────────▼────────────────────┐
│  Drape Engine (Rendering)       │
│  • Blend layers                 │
│  • Display to user              │
└─────────────────────────────────┘
```

### File Changes Summary

**For Approach 1 (Raster):**
- `libs/platform/settings.hpp` - Add railway layer preference
- `libs/map/framework.hpp/.cpp` - Configure RasterTileProvider for ORM
- `iphone/` - Add toggle to settings UI
- `android/` - Add toggle to settings UI  
- `qt/` - Add toggle to settings UI
- `libs/platform/localization` - Add strings for new setting

**For Approach 2 (MapCSS):**
- `data/mapcss-mapping.csv` - Add railway gauge/electrification mappings
- `data/styles/*/include/Railways.mapcss` - New file with detailed styling
- `data/categories.txt` - Add railway line search categories
- `tools/unix/generate_drules.sh` - Regenerate rules and symbols

---

## Challenges & Mitigation

| Challenge | Severity | Mitigation |
|-----------|----------|-----------|
| **Tile coverage gaps** (some regions may not have ORM tiles) | Medium | Implement graceful fallback to base map; show coverage indicator |
| **Attribution requirements** | Low | Add required attribution text; use ORM-provided attribution string |
| **Offline maps may lack detail** | Medium | Start with base OSM data; users can pre-cache tiles if using Approach 1 |
| **UI/UX complexity** | Low | Reuse existing toggle pattern from other layer controls |
| **Performance with cached tiles** | Low | LRU cache has size limit; test with multiple zoom levels |
| **Map file size increase** (Approach 2) | Medium | May need to split large regions; monitor impact on app size |

---

## Testing Plan

### Unit Tests
- RasterTileProvider URL formatting and caching
- Settings persistence for railway layer toggle
- MapCSS parsing for new railway rules (if Approach 2)

### Integration Tests
- Layer toggle enables/disables correctly
- Tiles download and render properly
- Attribution displays correctly
- Offline fallback works
- Multi-zoom rendering looks consistent

### Manual Testing (all platforms)
- iOS: iPhone + iPad, light/dark theme, multiple zoom levels
- Android: Phone + tablet, light/dark theme
- Qt: Desktop (Linux/macOS/Windows)
- Coverage areas: Europe (best coverage), Asia, Americas
- Edge cases: Boundary areas, no-coverage zones

---

## References

- **OpenRailwayMap:** https://www.openrailwaymap.org/
- **ORM Tile URLs:** https://www.openrailwaymap.org/about#tiles
- **Organic Maps Docs:**
  - [STRUCTURE.md](docs/STRUCTURE.md) - Codebase overview
  - [EXPERIMENTAL_PUBLIC_TRANSPORT_SUPPORT.md](docs/EXPERIMENTAL_PUBLIC_TRANSPORT_SUPPORT.md) - Transit system
  - [STYLES.md](docs/STYLES.md) - MapCSS styling guide
  - [CODE_STYLE_GUIDE.md](docs/CODE_STYLE_GUIDE.md) - Coding conventions
- **RasterTileProvider:** `libs/map/raster_tile_provider.hpp`
- **Settings System:** `libs/platform/settings.hpp`

---

## Next Steps

1. **Decide approach:** Meet team to choose between raster overlay or MapCSS integration
2. **Design UI:** Create mockups for railway layer toggle in settings
3. **Implement MVP:** Start with chosen approach
4. **Gather feedback:** Test with users, particularly railway enthusiasts
5. **Iterate:** Add more features based on feedback (gauge rendering, schedules, etc.)

