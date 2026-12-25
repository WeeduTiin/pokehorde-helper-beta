# PokéHorde Helper (Public Beta)

Official Beta Releases repository for **PokéHorde Helper** — a strictly read-only, open-JS Chromium (MV3) companion extension for `https://pokehorde.com`.

- **Download & Showcase:** https://pokehorde-dps-relay.pokehordehelper.workers.dev/beta
- **Privacy Policy:** https://pokehorde-dps-relay.pokehordehelper.workers.dev/privacy
- **Latest Beta:** `v1.6.0-beta` (`pokehorde-dps-v1.6.0-beta.zip`, `172198` bytes)
- **SHA-256:** `d2a47686270dad582b60d5d8c51b87499983bd282338e4dc98edaee9ca5d34f1`

## Features
- **Expedition Boss DPS Meter**:
  - Real-time personal damage, DPS, and share on Expedition bosses.
  - Per-skill damage breakdown (`LMB / RMB / Q / E / Space`) across Pokémon swaps, calibrated from live game formulas.
  - Live **multiplayer party sync** (public boss rooms or private party/guild codes) plus offline **Solo** mode.
  - Boss type weakness pills, Pokémon sprites, **Mini HUD** mode, scalable overlay (`90% / 100% / 115%`), click-through Lock (`Alt+L`), Preview (`Alt+M`), and **Last Boss** report (`Alt+H`).
  - Exportable 2x **PNG report cards** and 1-line chat summaries.
  - Collapsible **Type Passives (Expedition)** reference for all 18 types (auto-synced with game patch detection).
- **Floating Expedition Radar** (click **Open Radar** in the extension popup or the draggable **Radar** pill in-game):
  - Cropped real `pokehorde.com` Expedition map with 22 clean circular biome icon pins and spotlight dimming on hover/search.
  - Real **Dead Zone** island (`Lv. 55–65`) + **NPC teleporter** marker with dashed route line and localized hover tooltip.
  - Built-in **Loot** tables panel (Wild R1–2/R3/R4, Alpha, Rare Elite, Zone Boss, Raid Boss) with exact **percentage** drop odds and SVG icons, plus loot chips on crown tooltips.
  - Live **5-hour generation rotation (`Gen 1–9`)** tracker & countdown timer.
  - Pokémon search (isolated from game hotkeys) showing whether it's in rotation now or when it returns.
  - Click map to expand / collapse full-window inside the Radar overlay.
  - Hover any biome or crown to preview active-generation Pokémon sprites & alpha/elite indicator.
  - **Favorites (★)** wishlist with green/amber rotation status dots.
- **Elite Spawn Alerts**:
  - Independent **On / Off** toggles for **Zone Boss** (purple crown, alerts 2 min before & on spawn) and **Rare Elite** (gold crown).
  - Clean SVG crown sprites, optional Web Audio alert sound, and `Zone · Biome` display (no raw coordinates).
  - Once-per-session notification when a favorited Pokémon is in the active rotation.
- **5 Languages**: `EN`, `RU`, `ES`, `PT`, `DE`.

## What's New in `v1.6.0-beta`
- **Unified Responsive Expedition UI (PC, Tablet, Mobile Landscape)**:
  - **Unified dock** (`Last Boss`, `Radar`, `α`) shown strictly inside Expeditions (hidden in town/lobby), with tactile 3D pills (`22px` height parity), gold active `Radar`/`Last Boss`, and red active `α` (neutral when off).
  - **Desktop Vertical (default) & Horizontal toggle**: `142px` rounded-square dock right under the coins bar (`[Radar N] [α]` / `[Last Boss]`), `318px` detailed boss panel below (or shifts left on tight laptop viewports), plus live `⇄ / ⇅` switcher and `Popup → Settings` selector (`Layout: Auto | Desktop | Mobile`, `PC Boss View: Vertical | Horizontal`).
  - **Compact Battle Capsule (`308×66 px`)**: fixed full-width multicolor HP bar with `5%` tick (zero jitter), clean `dmg · dps` (fixed `1.2k.0/s` formatting), share ring/percentage, inline `Radar` & `α`, and tap-to-expand.
  - **2-Column Expanded Boss View (`676px`)**: slim plain `Power Fruit` chance line (`✓` / no chance), 4-row scrollable party list with `Others` as normal last row (`YOU` pinned below when ranked outside top 3), inline per-Pokémon sprite chips when `≥2` Pokémon dealt damage, floating `PNG / Text` share popover (`Escape` closes), and hidden PC keycaps on touch layouts (`Mobile` / `Tablet`).
  - **Mobile Radar 3-Tab Sheet (`Map | Elites | ★`)**: tapping an elite/boss row or toast switches straight to `Map` and focuses it; header **Drop Rates** popover splits Wild drops by rarity (`C–U`, `Rare`, `Epic`) plus Alpha, Rare Elite, Zone Boss, and Raid Boss percentages.
  - **Smart Toast Positioning**: top-center outside Expedition and on Vertical Desktop; bottom-center inside Expedition (`12px` Mobile/Tablet, `112px` Horizontal Desktop above the native bar).
  - **Pointer-Events Dragging & First-Run Locale**: upgraded drag handling for touch devices and auto-detected initial `lang` (`RU/ES/PT/DE`, else `EN`).
- **140/140 Custom Form Sprite Sync (`> 1025`)**: synced all PokéHorde custom form IDs against PokeAPI (**99 exact form sprites**, including `70905` Enamorus Therian → `10249`, plus **41 base-species fallbacks**).
- **Alpha Arrow vs Shiny Arrow Polish**: softer red pulse (`aaPulseSoft`) for farm Alpha Arrow to stand apart from the bright gold-magenta Shiny Mega-DNA override.
- **10 Distinct Party Colors**: expanded `PLAYER_COLORS` from 5 to 10 distinct colors for larger raids.

## What's New in `v1.5.1-beta`
- **Radar Redesign**: Cropped Expedition map with zero wasted ocean, 22 minimal circular biome icon pins, and spotlight dimming on hover/search.
- **Dead Zone Island & Teleporter NPC**: Added the real Dead Zone island (`[3170, 3150]`, clamped localized label) and a portal pin at the SE Mountain shore (`[3340, 2620]`) with a dashed route line and localized hover tooltip.
- **Expedition Loot Tables UI**: Added compact **Loot** panel showing exact effective percentages (Wild R1–2/R3/R4, Alpha, Rare Elite, Zone Boss, Raid Boss) with colored SVG icons and crown tooltip loot chips.
- **Floating Radar Button**: Added a draggable **Radar** pill matching `Last Boss` that auto-shows in the world/expedition.
- **DPS Calibration & Telemetry v2**: Updated to official `EXP_HAB_CAL2` (`24-12-2026`), added 6 missing bosses (`643`, `644`, `1004`, `1007`, `1017`, `1024`), Expedition type multipliers (`1.6 / 0.6 / 2.4`), calibrated v2 overrides from 55 fights, and Telemetry v2 (`castWindows`, `lmbHist`, `basePower`/`appliedMult`).
- **Radar UX & QoL**: Live pulsing elite badge on the floating **Radar** pill (purple > gold priority), quick filter chips (`All / Active / Bosses / Rare`, persisted), **Next-Gen Preview** toggle (`Gen N` ↔ `👁 Gen N+1 →` with purple preview header), click any elite card to highlight it with a pulsing ring & auto-tooltip (plus Dead Zone route/NPC glow), instant local search autocomplete (`↑`/`↓`/`Enter`, mini-sprites & rotation status), layered `Escape` closing, `★ N` Favorites dropdown panel with rotation timers & quick jump/remove, 5-min pre-rotation toast *only* when a favorite is in the next generation, and unified **Reset** covering the Radar window & floating pill.
- **Power Fruit Threshold & Loot Update**: Added confirmed **Power Fruit** drop (`50%`, `≥5% HP`, `6+: ×2 · 8+: ×3`) to the Raid Boss card in **Loot** and a clean `5% HP` roll-threshold progress bar in the live/Last Boss DPS HUD.
- **Tabbed Popup (`DPS / Radar / Settings`)**: Reorganized the popup into 3 compact tabs with zero scrolling and remembered last active tab.
- **Quick Radar Access**: Added **`Alt+R`** hotkey to toggle the Radar (ignored while typing in inputs) and made elite/favorite toast notifications clickable to jump straight to the Radar and focus the elite on the map.
- **Unified Visual Theme & Readability**: Unified all 4 windows (`Popup`, `DPS HUD`, `Radar` + floating `Loot`/`Favorites` popovers, `Elite Toasts`) on the **3D Parchment** palette matching `pokehorde.com`, added a synced **Light / Dark** theme toggle in `Settings`, switched to crisp `Trebuchet MS / Segoe UI`, raised the minimum font size to `10.5px` everywhere, and upgraded all 22 biome hover/search highlights to smooth glowing silhouettes with full-area hit-testing matching the Dead Zone island.
- **Cleanup & Fixes**: Removed dead `fetchBiomeSprites` code and 6 unused `i18n` keys across all 5 languages, aligned `worker.js` to `1.5.0`, fixed `screenState` in `elite-toast.js`, and added a passive read-only feature-flag watcher in `page-hook.js`.
- **Alpha Arrow & Shiny Mega-DNA Alerts**: Added toggleable on-screen **Alpha Arrow** (`Alt+A`, Radar header & popup `Radar` tab, default **OFF**) pointing to the nearest un-killed den across all 25 dens (21 main + 4 Dead Zone at `[3170, 3150]`) with live distance & `LIVE` spawn-radius highlight (`≤30m`). Added passive `wo` bitmask tracking for shiny Mega-DNA ranks (`alfa`, `raro`, `jefe`, `mini`, `raid`) with shimmering **Shiny** toast alerts (species name, `Lv.`, `HP%`, distance, click-to-focus arrow) and updated **Loot** cards/tooltips to show `Shiny (last hit): +1 Mega DNA` on Alpha, Rare Elite, and Zone Boss.

## How to Install (30 seconds)
1. Download **`pokehorde-dps-v1.6.0-beta.zip`** from the [Releases](https://github.com/WeeduTiin/pokehorde-helper-beta/releases) page and unzip it into any folder.
2. Open `chrome://extensions` and enable **Developer mode** (top right).
3. Click **Load unpacked** and select the unzipped folder, then open `https://pokehorde.com`.

## Security & Transparency
- **100% unminified, readable JavaScript** inside `src/` (no obfuscation, no `eval`).
- **Strictly read-only** (`pokehorde.com/*` only — never injects packets, never reads passwords, cookies, or Firebase tokens).
- In the **Beta build**, anonymous *Skill Calibration Logs* start **ON** to calibrate DPS formulas faster; you can turn it **OFF in 1 click** inside the popup at any time.
