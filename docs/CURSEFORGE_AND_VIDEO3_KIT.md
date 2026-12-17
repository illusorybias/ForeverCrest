# ForeverCrest (`v1.0.0`) — CurseForge Launch Copy & Video #3 (`62.00s`) Production Kit

- **Addon:** **ForeverCrest** (`/fc`) — Standalone Module **7 of 7** of the **IllusoryBias** WoW: Forever Suite *(also built into `WOWEngine v1.65.0+` CF `#1834847`)*
- **Target Game:** **World of Warcraft: Forever (`1.60.1` / `Interface 16001`)** — strictly **Ruins of Lordaeron (`instanceID 2999`)** (`0.00 ms` dormant everywhere else!)
- **GitHub:** `https://github.com/illusorybias/ForeverCrest` • **CurseForge:** `https://www.curseforge.com/wow/addons/forevercrest` (**Project ID: `#1882728`**)
- **License & Compliance:** **100% Free Forever (MIT)** • **Blizzard TOS-Compliant** • Zero custom in-game scripts • Zero runtime HTTP • `.pkgmeta` ignores `docs/*` and `promo/*`

---

## DELIVERABLE 1 — CurseForge Listing Copy (`ForeverCrest v1.0.0`)

### A. CurseForge Short Summary (`<= 200` Characters)
> **Verified Length:** `195` characters *(strictly `<= 200` chars)*.

```text
Never miss the hidden Crest of Lordaeron in Ruins of Lordaeron (WoW: Forever 1.60.1): 5-layer TOS-safe detector, loud alert, pulsing minimap shield pin, 5-spot HUD & party sync — 0.00 ms dormant!
```

### B. Full CurseForge Description (Copy-Paste Markdown)

```markdown
![WoW Forever 1.60.1](https://img.shields.io/badge/WoW%3A%20Forever-1.60.1%20%7C%20Interface%2016001-0A192F?style=for-the-badge&labelColor=F5A623)
![Ruins of Lordaeron](https://img.shields.io/badge/Instance%202999-Ruins%20of%20Lordaeron-00AEFF?style=for-the-badge&labelColor=0A192F)
![Blizzard TOS Compliant](https://img.shields.io/badge/Blizzard%20TOS-100%25%20Compliant-10B981?style=for-the-badge&labelColor=0A192F)
![Zero Idle CPU](https://img.shields.io/badge/Outside%20Dungeon-0.00ms%20Dormant-F5A623?style=for-the-badge&labelColor=0A192F)
![License MIT](https://img.shields.io/badge/License-100%25%20Free%20MIT-10B981?style=for-the-badge&labelColor=0A192F)

# ForeverCrest — Hidden Crest of Lordaeron Detector (Ruins of Lordaeron)

**ForeverCrest** is a lightweight, **100% free (MIT)**, Blizzard TOS-compliant dungeon detector built **exclusively for World of Warcraft: Forever (`1.60.1` / `Interface 16001`)** by **IllusoryBias**.

Running **Ruins of Lordaeron (`instanceID 2999`)** and tired of finishing the dungeon wondering if your group walked straight past the hidden **Crest of Lordaeron** shield? **ForeverCrest** pairs a **5-layer Blizzard TOS-safe detection engine** with a loud **Master-channel audio alert**, a **pulsing Shield (`4504543`) Minimap pin**, instant **Party Addon Relay**, a **collapsible 5-spot spawn checklist HUD**, and exact **Alliance & Horde turn-in NPC reminders**—while staying **`0.00 ms` dormant** everywhere outside `instanceID 2999`.

---

## Key Features

- **5-Layer 100% Blizzard TOS-Safe Detection Engine:**
  1. **`SoftTargetInteract` Auto-Detect (`~15–20 yds`):** Catches the hidden Crest automatically as soon as you pass within interaction range.
  2. **Long-Range Mouseover Sweep:** Alerts instantly whenever your cursor sweeps across the Crest from across a room or courtyard.
  3. **Party Loot Watch (`268579` / `275521`):** Detects immediately when any party member loots the Alliance (`268579`) or Horde (`275521`) Crest of Lordaeron.
  4. **Instant Party Addon Relay:** Relays live spots immediately to groupmates running **ForeverCrest** or **WOWEngine** over WoW's native addon-comm channels (zero runtime HTTP).
  5. **Vignette / AreaPOI Fallback:** Extra passive detection layer for complete coverage.
- **Loud Master-Channel Audio Alert & Pulsing Shield Minimap Pin:**
  - Fires an unmistakable sound alert on the **Master** channel that cuts cleanly through combat audio, drops a pulsing **Crest of Lordaeron (`4504543`)** shield overlay right on your Minimap, and displays hardware-click **`Ping Minimap`** & **`Announce /p`** buttons (zero automated spam).
- **Collapsible 5-Spot Ruins of Lordaeron Checklist HUD:**
  - Track all 5 verified spawn locations cleanly as your party clears the dungeon:
    1. **Entrance Tower** — Top floor / stairs of the tower near dungeon entrance
    2. **The Abandoned Tower** — Top of tower / rooftop path past The Abandoned
    3. **Spider Courtyard / King's Alley** — Near Witherfang, behind banshee door / upper tower
    4. **The Baron's Crypt** — Small crypt outside The Baron
    5. **Bjork's Room** — Back wall / under stairs inside Bjork's patrol room
- **Built-In Alliance & Horde Turn-In NPC Reminders:**
  - **Alliance (`itemID 268579` / `questID 95189`):** **Lady Dena Kennedy** — Stormwind Keep Royal Gallery (`68.0, 28.9`)
  - **Horde (`itemID 275521` / `questID 95204`):** **Oran Snakewrithe** — Undercity (`73.4, 32.8`)
- **`0.00 ms` Dormant Outside `instanceID 2999` + Optional Party Helper Mode (`/fc helper`):**
  - Strictly dormant and hidden everywhere outside **Ruins of Lordaeron**—zero screen clutter, zero idle CPU. Already turned yours in? Enable **Party Helper Mode** (`/fc helper`) to keep alerting friends and guildies!
- **Live Preview (`/fc test`), 4-Step Guide (`/fc guide`) & Dual Themes:**
  - Test the Master-channel sound, pulsing shield minimap pin, and HUD in town with **`/fc test`**, review all 5 layers in **`/fc guide`**, and toggle **Standard WoW** vs. **Modern Dark (IllusoryBias Navy & Gold)** themes anytime.
- **100% Free MIT • Standalone OR Built Into `WOWEngine`:**
  - Run **ForeverCrest** completely standalone or seamlessly inside the [**WOWEngine**](https://www.curseforge.com/wow/addons/wowengine) (`CF #1834847`) 7-in-1 WoW: Forever suite with zero folder conflicts!

---

## Slash Commands

| Command | Action |
| :--- | :--- |
| `/fc` | Open the **ForeverCrest** Settings, Checklist & Live Status panel |
| `/fc toggle` | Toggle the collapsible 5-Spot Ruins of Lordaeron Checklist HUD |
| `/fc helper` | Toggle **Party Helper Mode** (keep hunting for guildies after your own turn-in) |
| `/fc test` | Preview the Master-channel alert, pulsing shield minimap pin, and HUD in town |
| `/fc guide` | Open the built-in **4-Step Interactive Guide** |
| `/fc reset` | Reset HUD position, checked spots, and default settings |

---

## Part of the 7-Addon IllusoryBias WoW: Forever Suite (100% Free MIT)

- **[WOWEngine](https://www.curseforge.com/wow/addons/wowengine)** (`CF #1834847`) — Master 7-in-1 WoW: Forever Suite
- **[ForeverPort](https://www.curseforge.com/wow/addons/foreverport)** (`CF #1874018`) — "The Uber of Azeroth" Arcane Inn Network & Mage Portals
- **[ForeverSense](https://www.curseforge.com/wow/addons/foreversense)** (`CF #1881811`) — Universal Multi-Tracker Cycler + 1-Click Icon Strip
- **[ForeverBarker](https://www.curseforge.com/wow/addons/foreverbarker)** (`CF #1874152`) — City Crafter, Enchanter, Lockpicking & Cooldown Marketplace
- **[ForeverWaves](https://www.curseforge.com/wow/addons/foreverwaves)** (`CF #1870035`) — Multi-Alt Wave Planner & Gantt Chart
- **[Snuggies](https://www.curseforge.com/wow/addons/snuggies)** (`CF #1854001`) — Cozy Sleeping Bag & Campfire Host Hub
- **[ForeverCrest](https://www.curseforge.com/wow/addons/forevercrest)** (`CF #1882728`, *this addon!*) — Hidden Crest of Lordaeron Detector (`instanceID 2999`)
```

---

## DELIVERABLE 2 — Video #3 (`ForeverCrest` — `62.00s` Exact) Script & 6 Realistic Painterly WoW Scenes

- **Format:** `1080×1920` Vertical (`9:16`), `30fps`, **`62.00s` exact**, **`152` spoken words** (`147.1 WPM`) across **6 contiguous scenes** (`0–8s`, `8–18s`, `18–29s`, `29–41s`, `41–53s`, `53–62s`)
- **Art Mandate:** **100% Realistic Painterly Warcraft Characters & Crumbling Ruins of Lordaeron Dungeon Environments** in EVERY scene — TikTok/Reels/Shorts Safe-Zoned captions (`<= 5` words per chunk, clear of bottom 22% & right 15%)!

### A. 6-Scene Beat-by-Beat Script & Realistic Painterly WoW Briefs (`152` Spoken Words)

| Scene | Time | Dur | Exact Voiceover (`VO`) | On-Screen Captions (`<= 5 words`) | Realistic Painterly WoW Scene & SFX Direction |
| :---: | :---: | :---: | :--- | :--- | :--- |
| **1** | `0:00–0:08` | `8s` | *"Running Ruins of Lordaeron on WoW: Forever? Half your party walks right past the hidden Crest of Lordaeron without noticing!"* | `RUNNING RUINS OF LORDAERON?` → `ON WOW: FOREVER...` → `HALF YOUR PARTY WALKS PAST` → `THE CREST OF LORDAERON!` | **Painterly Scene 1:** Torchlit crumbling **Ruins of Lordaeron** stone courtyard bathed in eerie blue mist and warm brazier glow; tattered royal blue-and-gold Lordaeron banners hang overhead as armored Horde & Alliance heroes sprint past a shadowed alcove where a gilded **Crest of Lordaeron** shield glints silently behind rubble. **SFX:** Distant dungeon echo + tense low horn swell. |
| **2** | `0:08–0:18` | `10s` | *"ForeverCrest fixes that. Sweep anywhere near the hidden shield and it fires a loud Master-channel alert plus a pulsing Shield pin on your minimap!"* | `MEET FOREVERCREST!` → `LOUD MASTER SOUND ALERT` → `PULSING SHIELD MINIMAP PIN` → `ZERO MISSED SPAWNS!` | **Painterly Scene 2:** Armored Paladin & Rogue climbing the spiraling mossy stones of **Entrance Tower**; amber torchlight catches the hidden gilded crest mounted on a ruined archway while an authentic minimap overlay pops with the pulsing **Shield (`4504543`)** pin + golden radial alert waves! **SFX:** Crisp Master-channel chime/horn alert + radar ping. |
| **3** | `0:18–0:29` | `11s` | *"Five Blizzard TOS-safe detection layers—Soft-Target Interact, Mouseover sweep, Party Loot Watch, Vignette fallback, and instant Party Addon Relay—so one teammate spotting it alerts your entire group!"* | `5 TOS-SAFE LAYERS` → `SOFT-TARGET & MOUSEOVER` → `PARTY LOOT WATCH` → `INSTANT PARTY RELAY` → `ALERTS YOUR WHOLE GROUP!` | **Painterly Scene 3:** Moonlit **Spider Courtyard / King's Alley** draped in silver cobwebs and shattered gothic arches; a glowing cyan-and-gold relay wave ripples from one scout across all 5 party silhouettes while crisp hardware-click **`Ping Minimap`** & **`Announce /p`** UI buttons light up! **SFX:** 5 quick ascending layer ticks + party relay chime. |
| **4** | `0:29–0:41` | `12s` | *"Check off all five spawn spots on a sleek HUD—Entrance Tower, Abandoned Tower, Spider Courtyard, Baron's Crypt, and Bjork's Room—with Alliance and Horde turn-in reminders built right in!"* | `5-SPOT SPAWN CHECKLIST` → `ENTRANCE & ABANDONED TOWER` → `SPIDER COURTYARD • CRYPT` → `BJORK'S ROOM` → `ALLIANCE & HORDE TURN-INS!` | **Painterly Scene 4:** Shadowed gothic **Baron's Crypt** & torchlit **Bjork's Room** stone hall behind an authentic **ForeverCrest** Navy & Gold collapsible 5-spot HUD ticking off bright emerald checkmarks, flanked by crisp turn-in banners for **Lady Dena Kennedy (Stormwind)** and **Oran Snakewrithe (Undercity)**! **SFX:** Crisp parchment checklist ticks + warm gold chord. |
| **5** | `0:41–0:53` | `12s` | *"It stays zero-millisecond dormant everywhere outside Ruins of Lordaeron—with optional Party Helper mode for guildies, a live preview command, four-step guide, and Standard WoW or Modern Dark themes!"* | `0.00ms DORMANT OUTSIDE` → `PARTY HELPER MODE` → `LIVE /FC TEST PREVIEW` → `4-STEP /FC GUIDE` → `STANDARD & DARK THEMES` | **Painterly Scene 5:** Cinematic view looking out through the towering broken stone archway of **Ruins of Lordaeron** onto misty painterly Tirisfal hills; emerald **`0.00 ms DORMANT`** seal appears cleanly, followed by a sleek live split-wipe of `/fc test` & `/fc guide` toggling **Standard WoW** stone borders <-> **Modern Dark (IllusoryBias Navy & Gold)**! **SFX:** Soft wind exhale + sleek theme-swap snap. |
| **6** | `0:53–1:02` | `9s` | *"Run ForeverCrest standalone or built right into WOWEngine—one hundred percent free and Blizzard TOS-safe. Search ForeverCrest on CurseForge right now!"* | `STANDALONE OR WOWENGINE` → `100% FREE • TOS-SAFE` → `SEARCH "FOREVERCREST"` → `DOWNLOAD ON CURSEFORGE!` | **Painterly Scene 6:** Dramatic close-up of the gleaming gilded **Crest of Lordaeron** relic shield resting on moss-covered Lordaeron stonework bathed in golden dawn light; official **`IllusoryBias`** emblem + animated CurseForge search bar typing **`ForeverCrest`** (`CF #1882728`) + **`Also Inside WOWEngine #1834847`**! **SFX:** Heroic shield ring + bright gold bell ding. |

---

### B. Machine-Readable 6-Scene JSON Timing Payload (For Jimmy's Render Pipeline)

```json
{
  "project": "ForeverCrest_v1_0_0_TikTok_62s",
  "video_number": 3,
  "addon": "ForeverCrest v1.0.0",
  "instance_id": 2999,
  "curseforge_id": "1882728",
  "curseforge_url": "https://www.curseforge.com/wow/addons/forevercrest",
  "suite_fallback_url": "https://www.curseforge.com/wow/addons/wowengine",
  "target_game": "World of Warcraft: Forever (1.60.1 / Interface 16001)",
  "resolution": "1080x1920",
  "fps": 30,
  "target_duration_sec": 62.0,
  "visual_style_mandate": "100% realistic painterly World of Warcraft characters and authentic Ruins of Lordaeron dungeon environments in all 6 scenes — TikTok safe-zoned",
  "brand_palette": {
    "navy_bg": "#0A192F",
    "gold_accent": "#F5A623",
    "arcane_cyan": "#00AEFF",
    "emerald_verified": "#10B981",
    "lordaeron_blue": "#2563EB"
  },
  "scenes": [
    {
      "id": 1,
      "title": "Scroll-Stop Dungeon Hook",
      "start_sec": 0.0,
      "end_sec": 8.0,
      "vo": "Running Ruins of Lordaeron on WoW: Forever? Half your party walks right past the hidden Crest of Lordaeron without noticing!",
      "captions": [
        "RUNNING RUINS OF LORDAERON?",
        "ON WOW: FOREVER...",
        "HALF YOUR PARTY WALKS PAST",
        "THE CREST OF LORDAERON!"
      ],
      "painterly_scene": "Torchlit crumbling Ruins of Lordaeron courtyard in blue mist & iron braziers with tattered blue-and-gold banners; armored heroes sprint past a shadowed stone alcove where the gilded Crest of Lordaeron shield glints in rubble",
      "sfx": ["dungeon_echo_ambience", "tense_horn_swell"]
    },
    {
      "id": 2,
      "title": "Master-Channel Alert & Pulsing Shield Pin",
      "start_sec": 8.0,
      "end_sec": 18.0,
      "vo": "ForeverCrest fixes that. Sweep anywhere near the hidden shield and it fires a loud Master-channel alert plus a pulsing Shield pin on your minimap!",
      "captions": [
        "MEET FOREVERCREST!",
        "LOUD MASTER SOUND ALERT",
        "PULSING SHIELD MINIMAP PIN",
        "ZERO MISSED SPAWNS!"
      ],
      "painterly_scene": "Armored Paladin & Rogue ascending mossy stone steps of Entrance Tower as torchlight glints on the hidden gilded shield; crisp minimap pops with pulsing Shield (4504543) pin + golden soundwave rings",
      "sfx": ["master_channel_horn_chime", "minimap_radar_ping"]
    },
    {
      "id": 3,
      "title": "5-Layer Detection & Party Addon Relay",
      "start_sec": 18.0,
      "end_sec": 29.0,
      "vo": "Five Blizzard TOS-safe detection layers—Soft-Target Interact, Mouseover sweep, Party Loot Watch, Vignette fallback, and instant Party Addon Relay—so one teammate spotting it alerts your entire group!",
      "captions": [
        "5 TOS-SAFE LAYERS",
        "SOFT-TARGET & MOUSEOVER",
        "PARTY LOOT WATCH",
        "INSTANT PARTY RELAY",
        "ALERTS YOUR WHOLE GROUP!"
      ],
      "painterly_scene": "Moonlit Spider Courtyard / King's Alley draped in silver cobwebs and shattered arches; cyan-gold relay pulse ripples across 5 party members while Ping Minimap & Announce /p UI buttons glow",
      "sfx": ["layer_ticks_5x", "party_relay_chime"]
    },
    {
      "id": 4,
      "title": "5-Spot Checklist HUD & Faction Turn-Ins",
      "start_sec": 29.0,
      "end_sec": 41.0,
      "vo": "Check off all five spawn spots on a sleek HUD—Entrance Tower, Abandoned Tower, Spider Courtyard, Baron's Crypt, and Bjork's Room—with Alliance and Horde turn-in reminders built right in!",
      "captions": [
        "5-SPOT SPAWN CHECKLIST",
        "ENTRANCE & ABANDONED TOWER",
        "SPIDER COURTYARD • CRYPT",
        "BJORK'S ROOM",
        "ALLIANCE & HORDE TURN-INS!"
      ],
      "painterly_scene": "Gothic torchlit Baron's Crypt & Bjork's Room stone hall behind an authentic Navy & Gold ForeverCrest 5-spot checklist HUD ticking green checkmarks + Lady Dena Kennedy (Stormwind) & Oran Snakewrithe (Undercity) badges",
      "sfx": ["checklist_ticks", "warm_gold_chord"]
    },
    {
      "id": 5,
      "title": "0.00ms Dormant, Helper Mode & Dual Themes",
      "start_sec": 41.0,
      "end_sec": 53.0,
      "vo": "It stays zero-millisecond dormant everywhere outside Ruins of Lordaeron—with optional Party Helper mode for guildies, a live preview command, four-step guide, and Standard WoW or Modern Dark themes!",
      "captions": [
        "0.00ms DORMANT OUTSIDE",
        "PARTY HELPER MODE",
        "LIVE /FC TEST PREVIEW",
        "4-STEP /FC GUIDE",
        "STANDARD & DARK THEMES"
      ],
      "painterly_scene": "View stepping out through the broken stone archway of Ruins of Lordaeron into misty painterly Tirisfal hills; emerald 0.00 ms DORMANT seal + smooth split-wipe of /fc test & /fc guide between Standard WoW and Modern Dark themes",
      "sfx": ["wind_exhale_soft", "theme_swap_snap"]
    },
    {
      "id": 6,
      "title": "Strong CurseForge CTA",
      "start_sec": 53.0,
      "end_sec": 62.0,
      "vo": "Run ForeverCrest standalone or built right into WOWEngine—one hundred percent free and Blizzard TOS-safe. Search ForeverCrest on CurseForge right now!",
      "captions": [
        "STANDALONE OR WOWENGINE",
        "100% FREE • TOS-SAFE",
        "SEARCH \"FOREVERCREST\"",
        "DOWNLOAD ON CURSEFORGE!"
      ],
      "painterly_scene": "Dramatic painterly close-up of the gleaming gilded Crest of Lordaeron shield resting on ancient mossy stonework in golden dawn light; official IllusoryBias emblem + animated CurseForge search bar typing ForeverCrest + Also Inside WOWEngine #1834847",
      "sfx": ["shield_ring_heroic", "gold_bell_ding"]
    }
  ]
}
```

---

## DELIVERABLE 3 — Multi-Platform Captions (`CF #1882728` LIVE!)

### A. TikTok (`@illusorybiaswow`) & Facebook Reels (`Illusory Bias Gaming`)
**Caption:**
```text
Running Ruins of Lordaeron on WoW: Forever? Stop walking right past the hidden Crest of Lordaeron! 🛡️✨

ForeverCrest fires a loud Master-channel sound alert, drops a pulsing Shield pin on your Minimap, syncs finds across your whole party, and tracks all 5 spawn spots + Alliance/Horde turn-in NPCs — while staying 0.00ms dormant everywhere else!

100% FREE (MIT) & Blizzard TOS-compliant! Standalone OR built right into WOWEngine. 👇

#WoWForever #WorldOfWarcraft #WorldOfWarcraftForever #ForeverCrest #WOWEngine #CurseForge #WoWAddons #MMORPG
```
**Pinned First Comment (TikTok & FB Reels):**
```text
Search "ForeverCrest" (CF #1882728) or "WOWEngine" (CF #1834847) in the CurseForge App — 100% FREE for WoW: Forever (1.60.1)!
👉 Standalone ForeverCrest: https://www.curseforge.com/wow/addons/forevercrest
👉 All-in-One WOWEngine: https://www.curseforge.com/wow/addons/wowengine
Which of the 5 Ruins of Lordaeron spots did your Crest spawn in?! 🛡️🔥
```

### B. X (`@IllusoryBias`) Video Tweet & Reply Thread
**Main Tweet (`268` raw / `270` X-weighted `<= 280`):**
```text
Running Ruins of Lordaeron on WoW: Forever? Stop walking right past the hidden Crest of Lordaeron! 🛡️✨

ForeverCrest adds a 5-layer TOS-safe detector, loud alert, pulsing Shield minimap pin, 5-spot HUD & party sync — 100% FREE! 👇

#WoWForever #ForeverCrest #CurseForge
```
**Reply Tweet (`<= 280`):**
```text
Grab ForeverCrest FREE on CurseForge (CF #1882728 — standalone or built into WOWEngine for WoW: Forever 1.60.1):
https://www.curseforge.com/wow/addons/forevercrest

All-in-One WOWEngine:
https://www.curseforge.com/wow/addons/wowengine
```

### C. YouTube Shorts (`@illusorybias8065`) Title, Description & Pinned Comment
**Title (`92` / `100` chars):**
```text
Stop Walking Past the Hidden Crest of Lordaeron! Free WoW: Forever Addon #Shorts #WoWForever
```
**Description:**
```text
Running Ruins of Lordaeron (instance 2999) in World of Warcraft: Forever (1.60.1)? Never walk past the hidden Crest of Lordaeron shield again!

ForeverCrest by IllusoryBias is 100% FREE (MIT) and Blizzard TOS-compliant:
• 5-Layer Detection (SoftTargetInteract, Mouseover, Party Loot Watch, Instant Party Addon Relay & Vignette fallback)
• Loud Master-channel audio alert + pulsing Shield (4504543) Minimap pin + Ping Minimap & Announce /p buttons
• Collapsible 5-spot spawn checklist HUD + Alliance (Lady Dena Kennedy) & Horde (Oran Snakewrithe) turn-in reminders
• 0.00ms dormant outside Ruins of Lordaeron + Party Helper Mode, /fc test, 4-step /fc guide & Dual Themes

Download ForeverCrest FREE on CurseForge (CF #1882728):
https://www.curseforge.com/wow/addons/forevercrest

Or grab the All-in-One WOWEngine Suite (CF #1834847):
https://www.curseforge.com/wow/addons/wowengine

#Shorts #WoWForever #WorldOfWarcraft #WorldOfWarcraftForever #ForeverCrest #WOWEngine #CurseForge #WoWAddons #MMORPG
```
**Pinned First Comment:**
```text
Grab ForeverCrest FREE on CurseForge (CF #1882728) — works standalone OR built right into WOWEngine (CF #1834847) for WoW: Forever (1.60.1)!
Standalone: https://www.curseforge.com/wow/addons/forevercrest
All-in-One WOWEngine: https://www.curseforge.com/wow/addons/wowengine
Which Ruins of Lordaeron spot did your Crest spawn in?! 🛡️🔥
```
