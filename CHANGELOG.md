# Changelog

All notable changes to **ForeverCrest** for **World of Warcraft: Forever (`1.60.1` / `Interface 16001`)** are documented here.

## 1.0.0 (2026-12-17 — Initial Full Release: Crest of Lordaeron 5-Layer Detector & Minimap Shield — FU-109)

- **Strict Dungeon-Gated 5-Layer Detection Engine (`ForeverCrestCore.lua`):**
  - Strictly dormant (`0.00 ms` CPU, zero active dungeon listeners) everywhere outside **Ruins of Lordaeron** (`instanceID 2999`); activates automatically inside `2999` for characters who haven't completed Alliance `95189` (`itemID 268579`, Lady Dena Kennedy, Stormwind Keep `68.0, 28.9`) or Horde `95204` (`itemID 275521`, Oran Snakewrithe, Undercity `73.4, 32.8`), plus opt-in **Party Helper Mode** (`/fc helper`).
  - **5 Legal `16001` (`issecretvalue`-safe) Detection Layers:** (1) `PLAYER_SOFT_INTERACT_CHANGED` auto-detect without mouseover + live `GameObject` ID auto-capture + `SoftTargetInteract` CVar tip, (2) Long-range `TooltipDataProcessor` / `GameTooltip` mouseover sweep, (3) `CHAT_MSG_LOOT` party loot watcher for `268579`/`275521`, (4) `FCREST` party addon relay syncing subzone alerts & 5-spot checkmarks across the party, and (5) passive `VIGNETTE`/`AREA_POI` fallback listeners.
- **Audio Alert, Pulsing Minimap Shield Pin, 5-Spot HUD & 4-Step Guide (`ForeverCrestUI.lua`):**
  - Added configurable Master-channel alert sound (`SOUNDKIT.RAID_WARNING` `8959` + 3 presets), draggable `HIGH`-strata Alert Banner with hardware-click **`Ping Minimap`** (`Minimap:PingLocation(0, 0)`) and **`Announce /p`** buttons, zero-`OnUpdate` animated pulsing Shield (`4504543`) Minimap pin, collapsible 5-Spot Ruins of Lordaeron Checklist HUD, safe `/fc test` preview mode, Dual Themes, 4-Step Interactive Walkthrough (`ForeverCrestGuideFrame`, `/fc guide`, `ForeverCrest:ShowGuide(step)`), 3-tier `IllusoryBiasHub.lua` governance, and `_G.WOWEngineModules["ForeverCrest"]` single-instance bridge.
