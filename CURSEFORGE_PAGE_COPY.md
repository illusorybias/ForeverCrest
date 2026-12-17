# ForeverCrest — CurseForge Project Description & Launch Copy Kit

- **Addon:** **ForeverCrest** (`/fc`) — Standalone Module #7 of the **IllusoryBias** WoW: Forever Suite
- **Target Game:** **World of Warcraft: Forever (`1.60.1` / `Interface 16001`)** *(exclusively)*
- **CurseForge Project:** [`https://www.curseforge.com/wow/addons/forevercrest`](https://www.curseforge.com/wow/addons/forevercrest) (**Project ID: `1882728`**)
- **GitHub Repository:** `https://github.com/illusorybias/ForeverCrest`
- **License & Compliance:** **100% Free Forever (MIT)** • **Blizzard TOS-Compliant** • Zero paywalls/ads/donation popups • Zero custom in-game scripts • Zero runtime HTTP

> **Packaging Note:** Add `CURSEFORGE_PAGE_COPY.md` (and `branding/*`, `README.md`, `CHANGELOG.md`) to `ForeverCrest/.pkgmeta` `ignore:` so only runtime addon files ship inside CurseForge ZIP packages.

---

## 1. CurseForge Short Summary / Tagline (`<= 120` Characters)

> **Paste directly into the CurseForge Project Summary field.**
> **Verified Length:** `119` characters *(strictly `<= 120` chars)*.

```text
Spot the hidden Crest of Lordaeron in WoW: Forever (1.60.1): sound alert, pulsing minimap pin, 5-spot HUD & party sync.
```

---

## 2. Ready-to-Paste CurseForge Full Project Description

> **Paste directly into the CurseForge Project Description** for **ForeverCrest**.

```markdown
![WoW Forever 1.60.1](https://img.shields.io/badge/WoW%3A%20Forever-1.60.1%20%7C%20Interface%2016001-0A192F?style=for-the-badge&labelColor=F5A623)
![Blizzard TOS Compliant](https://img.shields.io/badge/Blizzard%20TOS-100%25%20Compliant-10B981?style=for-the-badge&labelColor=0A192F)
![Zero Idle CPU](https://img.shields.io/badge/Outside%20Dungeon-0.00ms%20Dormant-00AEFF?style=for-the-badge&labelColor=0A192F)
![Dual Visual Themes](https://img.shields.io/badge/Themes-Standard%20WoW%20%26%20Modern%20Dark-F5A623?style=for-the-badge&labelColor=0A192F)
![License MIT](https://img.shields.io/badge/License-100%25%20Free%20MIT-10B981?style=for-the-badge&labelColor=0A192F)

# ForeverCrest — Hidden Crest of Lordaeron Detector (Ruins of Lordaeron)

**ForeverCrest** is a lightweight, **100% free (MIT)**, Blizzard TOS-compliant dungeon detector built **exclusively for World of Warcraft: Forever (`1.60.1` / `Interface 16001`)** by **IllusoryBias**.

Running **Ruins of Lordaeron** and tired of wondering if your group walked straight past the hidden **Crest of Lordaeron** shield? **ForeverCrest** combines a **5-layer Blizzard TOS-safe detection engine**, a loud Master-channel sound alert, a pulsing shield minimap marker with hardware-safe **`Ping Minimap`** & **`Announce /p`** buttons, a collapsible **5-spot spawn checklist HUD**, instant **party sync**, and full Horde & Alliance turn-in NPC reminders—while staying **`0.00 ms` dormant** everywhere outside Ruins of Lordaeron.

---

## Key Features

- **5-Layer 100% Blizzard TOS-Safe Detection Engine:**
  1. **`SoftTargetInteract` Auto-Detect (`~15–20 yds`):** Automatically detects the hidden Crest the moment you walk within interaction range.
  2. **Long-Range Mouseover Sweep:** Triggers instantly whenever your cursor sweeps across the shield from across a room or courtyard.
  3. **Party Loot Watch (`268579` / `275521`):** Detects the instant any party member loots the Crest of Lordaeron so nobody gets left behind.
  4. **Instant Party Addon Relay:** Shares live finds immediately across groupmates running **ForeverCrest** or **WOWEngine** via native WoW addon-comm (zero runtime HTTP).
  5. **Vignette & AreaPOI Fallback:** Passive world/minimap fallback layer for extra coverage.
- **Loud Master-Channel Sound Alert:**
  - Fires a crisp, unmistakable alert on the **Master** sound channel so you hear it cleanly even during hectic dungeon pulls.
- **Pulsing Shield (`4504543`) Minimap Marker + 1-Click Party Controls:**
  - Lights up your minimap with a pulsing **Crest of Lordaeron** shield overlay (`4504543`) alongside hardware-click **`Ping Minimap`** and **`Announce /p`** buttons so you can rally your group in one click with zero automated chat spam.
- **Collapsible 5-Spot Ruins of Lordaeron Checklist HUD:**
  - Track all 5 known spawn locations cleanly as your party clears the dungeon:
    - **Entrance Tower**
    - **The Abandoned Tower**
    - **Spider Courtyard / King's Alley Tower**
    - **The Baron's Crypt**
    - **Bjork's Room**
- **Full Horde & Alliance Turn-In NPC Reminders:**
  - Clear faction-aware turn-in reminders once looted so you know exactly where to go:
    - **Horde:** **Oran Snakewrithe**
    - **Alliance:** **Lady Dena Kennedy**
- **`0.00 ms` Dormant Outside `Ruins of Lordaeron` + Party Helper Mode (`/fc helper`):**
  - Stays completely hidden and **`0.00 ms` dormant** outside Ruins of Lordaeron—zero screen clutter and zero idle CPU. Already got your Crest? Flip on optional **Party Helper Mode** (`/fc helper`) to keep helping friends and guildies spot it!
- **Built-In 4-Step Guide (`/fc guide`) & Live Preview (`/fc test`):**
  - Walk through every detection layer in `/fc guide`, and run **`/fc test`** anytime in town to preview the sound alert, pulsing shield marker, and HUD before zoning in.
- **Dual Visual Themes:**
  - Switch cleanly between **Standard WoW** and **Modern Dark** *(IllusoryBias Navy & Gold)* styling.
- **Standalone OR Bundled Inside `WOWEngine`:**
  - Run **ForeverCrest** 100% standalone or seamlessly integrated inside the [**WOWEngine**](https://www.curseforge.com/wow/addons/wowengine) modular suite with zero folder conflicts.

---

## Slash Commands

| Command | Action |
| :--- | :--- |
| `/fc` | Open the **ForeverCrest** Settings, Checklist & Live Status panel |
| `/fc toggle` | Toggle the collapsible **5-Spot Ruins of Lordaeron Checklist HUD** |
| `/fc helper` | Toggle **Party Helper Mode** (keep hunting to help groupmates even after completing your turn-in) |
| `/fc test` | Preview the Master-channel sound alert, pulsing minimap shield marker, and HUD |
| `/fc guide` | Open the built-in **4-Step Interactive Guide** |
| `/fc reset` | Reset HUD position, checked spots, and default settings |

---

## 100% Free & Blizzard TOS-Compliant

- **100% Free Forever (MIT):** No paywalls, no premium tiers, no in-addon ads, no donation popups.
- **Strictly Blizzard TOS-Compliant:** Pure passive event detection and hardware-gated player clicks—zero custom in-game scripts, zero automated movement/targeting/chat spam, and zero runtime HTTP calls.
- **Exclusively WoW: Forever (`1.60.1` / `Interface 16001`):** Purpose-built for Ruins of Lordaeron in WoW: Forever with zero multi-flavor bloat.

---

## Part of the 7-Addon IllusoryBias WoW: Forever Suite (100% Free & Zero-Conflict)

Run any module standalone or combine them seamlessly inside **WOWEngine**:
- **[WOWEngine](https://www.curseforge.com/wow/addons/wowengine)** (`CF 1834847`) — Flagship all-in-one WoW: Forever companion suite (Matrices, Smart Mail/Bag/Bank, Talent/Stat Caps, Merchant's Favor & 3D Vendor Alerts)
- **[Snuggies](https://www.curseforge.com/wow/addons/snuggies)** (`CF 1854001`) — Cozy Sleeping Bag XP buff & Campfire Host Hub
- **[ForeverWaves](https://www.curseforge.com/wow/addons/foreverwaves)** (`CF 1870035`) — Multi-Alt Wave Planner & Gantt Chart
- **[ForeverPort](https://www.curseforge.com/wow/addons/foreverport)** (`CF 1874018`) — Scroll of Liminal Passage Arcane Inn Network & Mage Portal Sellers
- **[ForeverBarker](https://www.curseforge.com/wow/addons/foreverbarker)** (`CF 1874152`) — Bank Barker, Enchanter, Lockpicking & Master Crafter Cooldown Marketplace
- **[ForeverSense](https://www.curseforge.com/wow/addons/foreversense)** (`CF 1881811`) — Universal Multi-Tracker Cycler & 1-Click Icon Strip (Mining, Herbs, Hunter, Dwarf Treasure, Paladin/Undead, Warlock & Druid)
- **[ForeverCrest](https://www.curseforge.com/wow/addons/forevercrest)** (`CF 1882728`, *this addon!*) — Hidden Crest of Lordaeron Detector for Ruins of Lordaeron
```

---

## 3. CurseForge Author UI Metadata Recommendations

| Setting | Recommended Value |
| :--- | :--- |
| **Project Name** | `ForeverCrest` |
| **Short Summary / Tagline** | Paste the `119`-character tagline from **Section 1** |
| **Primary Category** | `Dungeons & Raids` |
| **Additional Categories** | `Quests & Leveling`, `Map & Minimap` |
| **Game Version** | `World of Warcraft: Forever — 1.60.1` (`Interface 16001` exclusively) |
| **License** | `MIT` (100% Free Forever) |
| **Source / Issues** | `https://github.com/illusorybias/ForeverCrest` / `https://github.com/illusorybias/ForeverCrest/issues` |
| **Optional Suite Cross-Links (Author UI Relations)** | `WOWEngine` (`1834847`), `Snuggies` (`1854001`), `ForeverWaves` (`1870035`), `ForeverPort` (`1874018`), `ForeverBarker` (`1874152`), `ForeverSense` (`1881811`) |

---

## 4. Quick Launch Blurb (Discord / `r/wowforever`)

```markdown
🛡️ **ForeverCrest (`v1.0.0`) — Hidden Crest of Lordaeron Detector for Ruins of Lordaeron (WoW: Forever `1.60.1`)!**

Tired of finishing a **Ruins of Lordaeron** run and realizing your party walked right past the hidden **Crest of Lordaeron** shield?

**ForeverCrest** (`/fc`) by **IllusoryBias** is **100% free (MIT)** and **Blizzard TOS-compliant**:
• **5-Layer TOS-Safe Detection:** `SoftTargetInteract` (~15–20 yds), long-range Mouseover sweep, Party Loot watch (`268579`/`275521`), instant Party Addon Relay, and Vignette/AreaPOI fallback.
• **Can't-Miss Alert & Minimap Marker:** Loud Master-channel sound alert + pulsing shield (`4504543`) minimap marker + hardware-click **`Ping Minimap`** & **`Announce /p`** buttons.
• **Collapsible 5-Spot Checklist HUD:** Check off *Entrance Tower*, *The Abandoned Tower*, *Spider Courtyard / King's Alley Tower*, *The Baron's Crypt*, and *Bjork's Room*, plus Horde (**Oran Snakewrithe**) & Alliance (**Lady Dena Kennedy**) turn-in reminders!
• **`0.00 ms` Dormant Outside the Dungeon** + optional **Party Helper Mode** (`/fc helper`), `/fc test` preview, 4-Step Guide (`/fc guide`), and Dual Themes—runs standalone or bundled zero-conflict inside **WOWEngine**!

Grab it free on CurseForge (`Interface 16001` only) — try `/fc test` in town to see it in action!
```
