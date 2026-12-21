# ForeverCrest — Crest of Lordaeron Detector (WoW: Forever 1.60.1)

[![WoW: Forever](https://img.shields.io/badge/WoW%3A%20Forever-1.60.1%20(16001)-00aeff)](https://github.com/illusorybias/ForeverCrest) [![CurseForge](https://img.shields.io/badge/CurseForge-1882728-F16436)](https://www.curseforge.com/wow/addons/forevercrest) [![Blizzard TOS](https://img.shields.io/badge/Blizzard%20TOS-100%25%20Compliant-10B981)](LICENSE) [![License: MIT](https://img.shields.io/badge/License-MIT-f5a623)](LICENSE)

**ForeverCrest** is a 100% free, MIT-licensed, Blizzard TOS-compliant detector, sound alert, pulsing Minimap shield marker, and party-synced 5-spot checklist HUD for the hidden **Crest of Lordaeron** inside the **Ruins of Lordaeron** dungeon (`instanceID 2999`) — built exclusively for **World of Warcraft: Forever (`1.60.1` / `Interface 16001`)** by **IllusoryBias**.

- **CurseForge:** [ForeverCrest (`CF 1882728`)](https://www.curseforge.com/wow/addons/forevercrest)
- **GitHub:** [illusorybias/ForeverCrest](https://github.com/illusorybias/ForeverCrest)

## Key Features

- **Strict Dungeon Gate (`0.00 ms` Dormant Everywhere Else):** Activates automatically ONLY inside **Ruins of Lordaeron** (`instanceID 2999`) — active by default even after completing `Crest of Lordaeron` (Alliance `95189` / Horde `95204`) so veterans can help party members, with automatic dungeon-scoped `SoftTargetInteract` CVar management (`autoSoftInteract`) and a 1-click **`Found Shield Here! (Mark & Ping)`** visual-spot fallback on the HUD!
- **5-Layer `100%` Blizzard TOS-Safe `16001` Detection:**
  1. **Soft-Interact Auto-Detect (`PLAYER_SOFT_INTERACT_CHANGED`):** Catches `"Crest of Lordaeron"` automatically within ~15–20 yds without even mousing over it (and auto-captures live `GameObject` ID from `UnitGUID("softinteract")`).
  2. **Long-Range Mouseover Sweep (`TooltipDataProcessor` / `GameTooltip`):** Sweeping your cursor across dark walls, towers, or crypts alerts immediately from long range.
  3. **Party Loot Watcher (`CHAT_MSG_LOOT`):** Detects item `268579` (Alliance) / `275521` (Horde) looted by any teammate so everyone knows to run to their blue party dot!
  4. **Instant Party Addon Relay (`FCREST`):** Syncs spotted subzone & 5-spot checkmarks live across every party member running `ForeverCrest` or `WOWEngine`.
  5. **Passive Vignette & AreaPOI Fallback:** Zero-cost future-proofing listeners.
- **Loud Sound Alert, Pulsing Minimap Shield (`4504543`) & 5-Spot Checklist HUD:** Plays a configurable Master-channel alert sound (`SOUNDKIT.RAID_WARNING`), places a glowing animated shield marker on the Minimap, provides hardware-click **`Ping Minimap`** & **`Announce /p`** buttons, and tracks all 5 verified random spawn spots (*Entrance Tower*, *The Abandoned Tower*, *Spider Courtyard / King's Alley*, *The Baron's Crypt*, *Bjork's Room*) + faction turn-in NPC reminders.
- **Safe `/fc test` Preview & 4-Step Interactive Guide (`/fc guide`):** Preview the full alert sound, pulsing Minimap shield, and 5-Spot HUD anywhere in Azeroth anytime, with Dual Themes (**IllusoryBias Navy & Gold** / **Standard WoW**) and seamless zero-conflict `WOWEngine` Suite integration.

## Slash Commands

- `/fc` or `/forevercrest` — Open ForeverCrest Settings & Quest Status
- `/fc toggle` — Show or Hide the 5-Spot Checklist HUD
- `/fc test` — Preview sound alert, pulsing Minimap shield & 5-Spot HUD anywhere
- `/fc status` (or `/fc diag`) — Print live dungeon/quest/CVar/unit diagnostic state
- `/fc helper` — Toggle Stay Active After Quest Completed (default ON)
- `/fc reset` — Reset HUD position & 5-spot checklist
- `/fc guide` — Open the 4-Step Interactive Quick-Start Guide
- `/fc theme` — Switch IllusoryBias Navy & Gold / Standard WoW theme

## License

MIT License — see [LICENSE](LICENSE).
