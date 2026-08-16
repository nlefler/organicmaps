# Implementation Plan: OpenRailwayMap Raster Overlay (Approach 1)

**Companion to:** [RAILWAY_MAP_FEASIBILITY.md](RAILWAY_MAP_FEASIBILITY.md)
**Scope:** Approach 1 only — ship OpenRailwayMap (ORM) raster tiles as a toggleable map layer.

---

## 1. Corrections to the feasibility report

The report's Approach 1 assumes ORM tiles can be served by reusing `RasterTileProvider` and
`Framework::SetBackgroundTiles()` with only a settings toggle on top. Reading the code, that is not
the case. Four concrete gaps:

**(a) The existing raster path renders *underneath* the whole vector map.**
`FrontendRenderer::RenderTileBackgroundLayer()` is called at `libs/drape_frontend/frontend_renderer.cpp:1467`,
immediately after the framebuffer clear and *before* `Render2dLayer()`. That is correct for satellite
imagery, which replaces the basemap. ORM tiles are transparent overlays that carry only railway
line-work — drawn at that point they are painted over by every road, area fill and label above them.
There is no way to make the current path show them; **an overlay render pass is required**, and it is
the bulk of the work in this plan.

**(b) There is exactly one provider and one mode.**
`Framework::m_rasterTileProvider` (`libs/map/framework.hpp:170`) is a single `unique_ptr`, and
`dp::BackgroundMode` (`libs/drape/drape_global.hpp:65`) has only `Default` and `Satellite`.
Reusing them makes ORM and satellite imagery mutually exclusive and makes the ORM layer hijack the
user's configured custom tile URL.

**(c) `SetTileBackgroundDataMessage` carries no mode.**
`AddTileBackgroundImageMessage` and `AssignTileBackgroundImageMessage` both carry a
`dp::BackgroundMode` (`libs/drape_frontend/message_subclasses.hpp:1461,1534`), but
`SetTileBackgroundDataMessage` (`:1492`) does not — so a second renderer instance cannot be routed to
without adding the field.

**(d) `SetTileBackgroundMode` has a side effect on the vector pipeline.**
`BackendRenderer` forwards it to `m_readManager->SetBackgroundMode()`
(`libs/drape_frontend/backend_renderer.cpp:726`), which is what makes `rule_drawer.cpp:295` draw area
fills at the user's opacity. The overlay toggle must **not** go through this message, or enabling the
railway layer would make the basemap translucent.

Two smaller notes:

- The report points at `libs/platform/settings.hpp` for the settings backend. The background-tiles
  keys are actually plain `settings::Get/Set` string keys declared in `libs/map/framework.cpp:93-98`;
  no header change is needed.
- The report is right that no API key is needed, but understates the licensing posture. The existing
  custom-tiles feature deliberately pushes attribution and terms onto the user
  (`data/strings/strings.txt:7126`: *"Custom tile sources are provided by you… You are responsible for
  attribution, license terms, API keys, quotas, and usage limits."*). Shipping a **built-in default
  endpoint** inverts that: Organic Maps becomes the party sending traffic to ORM's donated
  infrastructure. See §7.

Revised estimate: **3–4 weeks**, not 1–2 — the drape overlay pass is real work, and it is spread
across three platform UIs.

---

## 2. What already exists and is reusable

Verified against the tree; all of this is kept as-is.

| Piece | Location | Reuse |
|---|---|---|
| XYZ fetch + decode + disk LRU cache | `libs/map/raster_tile_provider.{hpp,cpp}` | Instantiated a second time, unchanged |
| Zoom clamping + coverage box + sub-rect of ancestor tile | `RasterTileProvider::Params`, `ToSourceTile()` | `m_minZoom`/`m_maxZoom`/lat-lon box are exactly what ORM needs |
| Tile→texture→quad renderer, blending already on, depth test off | `libs/drape_frontend/tile_background_renderer.{hpp,cpp}:40-46` | Instantiated a second time, unchanged |
| Per-mode texture pools | `libs/drape/texture_manager.hpp:220` (`array<…, BackgroundMode::Count>`) | Grows automatically when the enum grows |
| Message plumbing backend→frontend | `AddTileBackgroundImage` / `AssignTileBackgroundImage` | Already mode-aware |
| Layer toggle UI patterns | `Mode.java`, `LayersUtils.java`, `BottomMenuLayersCell.swift` | Add one entry each |
| URL well-formedness check | `Framework::IsWellFormedBackgroundTilesURL()` | Reused for the ORM URL if it stays user-overridable |

The key insight: `TileBackgroundRenderer` already early-returns when its mode is `Default`
(`tile_background_renderer.cpp:53,251`), keeps its own `m_images`/`m_tiles` maps, and has blending
enabled with depth testing off. A second instance is a genuinely cheap overlay renderer — we do not
need new shaders or new geometry code.

---

## 3. Design

Add a third `dp::BackgroundMode` value, `Overlay`, and a **second** `TileBackgroundRenderer` in
`FrontendRenderer` that renders it at a later point in the frame. The basemap layer
(`Default`/`Satellite`) is untouched and the two layers are independent — a user can run satellite
imagery *and* the railway overlay at once.

```
RenderScene()
  Clear + ApplyFramebuffer
  RenderTileBackgroundLayer()      <- existing, mode Default|Satellite   (unchanged)
  Render2dLayer()
  RenderTileOverlayLayer()         <- NEW, mode Default|Overlay
  RenderUserMarksLayer(UserLineLayer)
  … 3d / traffic / route / mwm borders …
  RenderOverlayLayer()             <- POI icons and labels stay on top
```

**Insertion point.** Directly after `Render2dLayer()` (`frontend_renderer.cpp:1470`). Railway
line-work then sits above roads and area fills but below buildings, traffic, the active route, user
marks and all labels. Putting it any later would bury the route under the overlay, which is worse:
the route must stay readable. This is the trade-off to review on screenshots in Phase 1 — moving the
call is a one-line change if buildings-over-railways reads badly.

**Why a second renderer and not a second mode on the existing one.** `TileBackgroundRenderer` holds
per-layer state (`m_tiles`, `m_images`, `m_awaitingTiles`, `m_unreferencedLRU`) keyed only by tile
key and uid. Making one instance serve two layers means keying all of it by mode as well; a second
instance gets the same isolation for free at the cost of one `drape_ptr`.

**Toggle path.** A new frontend-only message, so the vector pipeline is not disturbed (gap (d)):

```
Framework::SetRailwayLayerEnabled()
  -> DrapeEngine::SetTileOverlayEnabled(bool)
  -> SetTileOverlayEnabledMessage  (RenderThread, handled only by FrontendRenderer)
  -> m_tileOverlayRenderer->SetBackgroundMode(ctx, enabled ? Overlay : Default)
```

`BackendRenderer` needs no new message handler — it only sees `AddTileBackgroundImage` with
`mode == Overlay` and picks the right texture pool.

---

## 4. Work breakdown

### Phase 0 — Endpoint and policy (blocking, do first)

Nothing else should be merged until this is settled; it determines whether the layer ships with a
built-in URL or as a documented preset the user opts into. See §7.

- Confirm the current ORM tile URL template, sub-domain scheme, and `maxzoom` from
  <https://www.openrailwaymap.org/about> — the report's `https://tiles.openrailwaymap.org/standard/{z}/{x}/{y}.png`
  was **not verifiable from this environment** (network egress blocked) and ORM has historically used
  a `{s}.tiles.openrailwaymap.org` form with more styles than the three the report lists
  (`standard`, `maxspeed`, `signals`, plus `electrification` and `gauge`).
- Read ORM's tile usage policy and decide whether a shipped default is acceptable. If it is, contact
  the ORM operators before enabling it by default.
- Settle the exact attribution string with the ORM operators.

**Deliverable:** the constants for Phase 2, or a decision to ship the layer disabled with a
documented URL.

### Phase 1 — Drape overlay pass

| File | Change |
|---|---|
| `libs/drape/drape_global.hpp:65` | Add `Overlay` to `BackgroundMode` before `Count` |
| `libs/drape_frontend/message.hpp` | Add `SetTileOverlayEnabled` to the message type enum |
| `libs/drape_frontend/message_subclasses.hpp:1492` | Add `dp::BackgroundMode m_mode` + getter to `SetTileBackgroundDataMessage` (gap (c)) |
| `libs/drape_frontend/message_subclasses.hpp` | New `SetTileOverlayEnabledMessage` |
| `libs/drape_frontend/frontend_renderer.{hpp,cpp}` | New `drape_ptr<TileBackgroundRenderer> m_tileOverlayRenderer`; construct at `:150`; dispatch `AssignTileBackgroundImage` (`:1019`) and `SetTileBackgroundData` (`:1028`) on `msg->GetMode()`; handle the new message; new `RenderTileOverlayLayer()` called after `Render2dLayer()`; add to `OnUpdateViewport` (`:2385`), `ClearContextDependentResources` (`:1119`, `:2424`) and teardown (`:2583`) |
| `libs/drape_frontend/drape_engine.{hpp,cpp}:265` | New `SetTileOverlayEnabled(bool)`; thread `mode` through `SetTileBackgroundData()` |
| `libs/drape_frontend/backend_renderer.cpp:742` | `m_needMipMaps = (msg->GetMode() != dp::BackgroundMode::Default)` — line art benefits from mipmaps when an ancestor tile is downscaled |
| `libs/map/framework.cpp:2782` | Pass the mode into `SetTileBackgroundData` |

`ReadManager`, `rule_drawer` and the `SetTileBackgroundMode` message are deliberately **not** touched.

**Checkpoint:** hardcode an ORM URL in `CreateBackgroundTilesProvider`-style test code, force the
overlay on, and confirm on `dev_sandbox`/`desktop` that railway line-work draws over the basemap and
under labels, in both light and dark themes.

### Phase 2 — Framework API and settings

`libs/map/framework.{hpp,cpp}` — mirror the existing background-tiles block (`framework.hpp:716-738`):

- Second provider: `std::unique_ptr<RasterTileProvider> m_railwayTileProvider`, created by a new
  `CreateRailwayTilesProvider()` with `m_cacheSubdir = "railway_tiles"`, `m_maxZoom` from Phase 0,
  and a smaller default cache (ORM tiles are sparse line art — **20 MB** default vs. 50 MB for imagery).
- Settings keys next to `framework.cpp:93-98`: `RailwayLayerEnabled`, `RailwayTilesUrl`,
  `RailwayTilesCacheMB`. Persisting the URL keeps the layer usable if ORM changes hosts, without a
  new app release. No `areaOpacity` key — that is a satellite-mode concept and must stay out of the
  overlay path.
- API: `SetRailwayLayerEnabled(bool)`, `IsRailwayLayerEnabled()`, `GetRailwayTilesURL()`,
  `GetRailwayTilesCacheSize()`, `kRailwayTilesDefaultURL`, `kRailwayTilesAttribution`.
- `tileBackgroundReadFn` / `cancelTileBackgroundReadingFn` (`framework.cpp:1711-1720`): dispatch on
  `mode` — `Overlay` → `m_railwayTileProvider`, otherwise `m_rasterTileProvider`.
- Lazy creation on first enable and at startup when the setting is already on, exactly as
  `SetBackgroundTilesEnabled()` does at `:2831`.

### Phase 3 — Platform UI

Follow the Subway/Isolines layer-button pattern, **not** the Satellite pattern — Satellite is hidden
until a URL is configured in Settings (`LayersUtils.java:19`, `BottomMenuLayersCell.swift:96`) because
its source is user-supplied. The railway layer has a default source, so it is always offered.

- **Android:** new `RAILWAY` entry in `android/sdk/src/main/java/app/organicmaps/sdk/maplayer/Mode.java`;
  add to `LayersUtils.getAvailableLayers()`; JNI `nativeSetRailwayLayerEnabled` /
  `nativeIsRailwayLayerEnabled` in `android/sdk/src/main/cpp/app/organicmaps/sdk/Framework.cpp` (next
  to `:871-907`) and `android/sdk/src/main/java/app/organicmaps/sdk/Framework.java`; layer icon in
  `android/sdk/src/main/res/drawable*/`.
- **iOS:** `railwayButton` in `iphone/Maps/UI/BottomMenu/Menu/Cells/BottomMenuLayersCell.{swift,xib}`;
  `Settings` bridge methods in `iphone/Maps/Core/Settings/MWMSettings+MapTiles.mm` (or a sibling
  category); asset in `iphone/Maps/Resources/Images.xcassets/Layers`.
- **Qt:** checkbox in the existing tiles group box in `qt/preferences_dialog.cpp:205-250`, or a
  `View → Railway layer` menu item.
- **Strings:** `data/strings/strings.txt` — `button_layer_railway` (+ `comment`, `tags = android-app,apple-maps`,
  following `button_layer_satellite` at `:25722`) and the attribution string. Regenerate in a
  **separate commit** titled `[strings] Regenerated`, per `CLAUDE.md`.

### Phase 4 — Attribution

Required by ODbL and by ORM's terms. There is no existing on-map attribution surface for tile sources
— the custom-tiles feature avoids the problem by disclaiming responsibility. Recommendation:
show the ORM attribution in the About/Copyright screen (`[copyright]`, `strings.txt:8475`) whenever the
layer is enabled, rather than building a new on-map overlay widget. Confirm this is sufficient in
Phase 0; if ORM requires on-map attribution, that is additional UI work on all three platforms and
should be scoped separately.

### Phase 5 — Tests

There are currently **no** tests for the background-tiles feature (`libs/map/map_tests/` has none), so
this phase also backfills coverage for the code being extended.

New `libs/map/map_tests/raster_tile_provider_tests.cpp`, registered via `omim_add_test()` in
`libs/map/map_tests/CMakeLists.txt`:

- `RasterTileProvider::ToSourceTile` — z/x/y for a known tile key; sub-rect selection when the OM
  zoom exceeds `m_maxZoom`; rejection outside the coverage box and below `m_minZoom`.
- `SubstituteZXY` URL templating (needs exposing, or test through the provider).
- Disk LRU: eviction once `m_maxCacheBytes` is exceeded; `Reconfigure()` with a changed URL clears the
  cache.
- `Framework::IsWellFormedBackgroundTilesURL` — scheme, empty host, missing/percent-encoded placeholders.
- The default ORM URL from Phase 2 passes `IsWellFormedBackgroundTilesURL`.
- Railway settings round-trip: default off, enable/disable persists, cache size clamping.

Manual, per `CLAUDE.md`: all three platforms, light and dark themes, zoom sweep across the ORM
`maxzoom` boundary (ancestor-tile sub-rect path), a no-coverage region, airplane mode, and satellite
+ railway enabled together.

---

## 5. Commit sequence

Each commit must build and pass tests on its own.

1. `[drape] Add Overlay background mode and a second tile-background pass` — Phase 1
2. `[map] Add OpenRailwayMap raster overlay layer` — Phase 2 + Phase 5 core tests
3. `[android] Add railway layer toggle`
4. `[ios] Add railway layer toggle`
5. `[qt] Add railway layer toggle`
6. `[strings] Regenerated`

Commits 3–5 are independent and can be split into follow-up PRs if the core lands first behind a
default-off setting.

---

## 6. Non-goals

Explicitly out of scope, to keep the PR reviewable:

- Tapping a railway segment to inspect it (raster tiles carry no feature data — that is Approach 2).
- Pre-downloading ORM tiles for offline use. The disk LRU caches what the user has panned over and
  nothing more; "works offline if pre-downloaded" in the report is true only in that weak sense.
- The `maxspeed`, `signals`, `electrification` and `gauge` ORM styles. The plumbing supports them —
  the layer's URL is a setting — but shipping a style picker is a separate change.
- Any change to the satellite/custom-tiles feature's behaviour or settings.

---

## 7. Risks

| Risk | Severity | Notes |
|---|---|---|
| **ORM tile usage policy** | **High** | ORM runs on donated infrastructure. Shipping a default endpoint in an app with Organic Maps' install base could be a material traffic increase. This is a maintainer + ORM-operator conversation, not an engineering decision, and it gates Phase 0. Fallback: ship the layer with an empty default URL and document the ORM URL, matching how the satellite layer already behaves. |
| **Offline expectations** | Medium | The layer silently shows nothing without a network. An offline-first app growing an online-only layer needs a visible cue; at minimum the feature must not be presented as offline-capable in strings or store notes. |
| Render-order tuning | Medium | The `Render2dLayer` insertion point is a judgement call; validate on screenshots in Phase 1. |
| Attribution surface | Medium | If on-map attribution is required rather than an About-screen entry, Phase 4 grows into new UI on three platforms. |
| Texture pool pressure | Low | `Overlay` gets its own pool of up to `gpu::kTileBackgroundMaxCount` (64) textures. With satellite also on, that is two full pools; measure on a low-end Android device. |
| Coverage gaps | Low | ORM coverage is thin outside Europe. Tiles simply render empty; the coverage box in `Params` can suppress requests for regions known to be empty if 404 traffic becomes a problem. |

---

## 8. Open questions for the maintainers

1. Is a built-in ORM endpoint acceptable, or should the layer ship with an empty URL like the
   satellite layer? (Gates Phase 0.)
2. Should the railway layer button always be visible, or only once a URL is configured?
3. About-screen attribution, or on-map attribution?
4. Ship only `standard`, or plan for a style picker from the start?
