# BuildManager: replace AlphaGear 2 and AlphaStyle

Status: **draft for approval** (2026-11-26). No code until this plan is approved.

## Context
BuildManager replaces two abandoned add-ons, written from scratch:

- **AlphaGear 2 v7.0.1** (mesota, Kyzeragon; originally AlphaLemming): profiles of builds, gear
  sets and skill bars, plus repair, weapon charge and inventory marks.
- **AlphaStyle v1.0.0** (mesota): appearance "styles" (outfit, title, collectibles, costume).
  Its `## APIVersion: 101032` is years out of date. It only loads because "allow outdated" is on.

Neither add-on has a licence, and their authors can't be reached. Their source is read only to
learn what the features do and how the saved data is laid out. No code, XML, textures or strings
are copied (see "Licence" below).

### What the saved data shows (read 2026-11-26)
- **Only @g0thiCiCecReaM has AlphaGear builds:** 7 characters with builds in 1–8 profiles each.
  That's 74 builds, 62 gear sets and 90 skill bars in total. Redharc has the most (8 profiles,
  44 used rows). @dawnpatrol_1 (Dudley Doolittle) and @aCti0N_jACks0N (Wimrick) have only
  AlphaGear's empty defaults, and one AlphaStyle style each.
- **Build fields never used:** the build icon (always 0), the lock (always 0) and AlphaGear's own
  per-build outfit (always "keep", because AlphaStyle sets the outfit). Only 1 build names its
  bars.
- **Integrations:** "Use CP Slots" and "Use AlphaStyle" are on for @g0thiCiCecReaM. But
  CPSlots, CSPS, DynamicCP, FCOIS and GQSB are **not installed**, so only AlphaStyle does
  anything today. 59 builds link a style. `CPSHostName` is blank on every build.
- **AlphaStyle:** 32 styles. Almost all set an outfit and a title. Mount on 30, pet 14, hat 9,
  skin 6, head marking 6, body marking 3, costume collectible 1, costume item 1.
- **Why AlphaGear's file is 4.2 MB:**
  - Every one of the 20 profiles × 16 rows is stored in full, even when empty. Each row holds 16
    gear slots as `{ id = 0, link = 0 }`.
  - The current profile is stored twice (top-level rows and `profiles[n].setdata`).
  - Every item stores its full link next to its unique ID, as often as it's used (787 item uses
    but only 381 distinct items).
  - The file is indented, one value per line.

### Decisions (user, 2026-11-26)
- **Builds:** profiles + build bar, and the build keybinds. Not bank moves, undress or
  copy/paste.
- **Gear widgets:** repair, weapon charge, swap message and inventory marks. All four.
- **Integrations:** CP per build and quickslots per build, both done with the game's own API, so
  no CPSlots or GQSB is needed. FCOIS, CSPS and DynamicCP are dropped.
- **Styles:** outfit + title, collectibles, and loading a style with a build. Not switching a
  style on its own.
- **New:** find replaced gear, missing-gear check, build export string, and bar-swap safety.
- **Server:** NA only.

## 1. Features: kept, dropped and new
✅ = you said you use this. ❓ = needs your answer (see "Open questions"; the default is shown).
✖ = you didn't pick it, so it's dropped.

### Builds (from AlphaGear)
| Feature | Status | |
|---|---|---|
| Profiles per character (AlphaGear: 20), each with up to 16 builds | Keep | ✅ |
| Gear set per build: 14 gear slots + 2 poison slots; the exact item by unique ID | Keep | ✅ |
| Front and back skill bars per build (5 skills + ultimate each), including scribed skills | Keep | ✅ |
| Several builds sharing one gear set or skill bar (AlphaGear's "connect"; 74 builds use 62 gear sets) | Keep | ✅ |
| Build bar: a row of build buttons on screen, plus the active build's name | Keep | ✅ |
| Changing build in combat waits until combat ends | Keep, reworked as "bar-swap safety" below | ✅ |
| Keybinds: build 1–16, next/previous/toggle build; profile 1–20, next/previous/toggle profile; show window | Keep | ✅ |
| Main window to edit builds (drag items and skills in, "save what I'm wearing", rename) | Keep. You can't make builds without it | ✅ |
| Empty slots in a build are left as they are | Keep: this is AlphaGear's "unlocked" behaviour, which every build uses | ✅ |
| Lock: unequip slots that are empty in the build | Drop: unused | ❓ Q1 |
| Build icons (21 AlphaGear textures) | Drop: unused, and the textures can't be copied | ❓ Q1 |
| Bar names | Drop: used once | ❓ Q1 |
| Copy/paste gear sets and bars; `/agimport` from another character | Drop | ✖ |
| Undress / unequip-all keybind | Drop | ✖ |
| Deposit and withdraw a build's gear at the bank | Drop. The missing-gear check still says what's in the bank | ✖ |
| Load the profile's last build when switching profile (AlphaGear option, off) | Drop | ❓ Q2 |
| Item level marker (AlphaGear option set to "Never") | Drop | ✖ |
| Close window on movement (on), lock UI elements (off), reset positions | Keep as settings | ✅ |
| German, French, Japanese, Russian and Chinese strings | Drop: `Strings/en.lua` only | ✖ |
| Gamepad UI | Drop: keyboard only | ✖ |
| LibRadialMenu entries, AutoCategory sort hook | Drop: not installed | ✖ |

### Gear widgets (from AlphaGear)
| Feature | Status | |
|---|---|---|
| Repair: armor condition icon with repair cost; condition % on the window's gear slots | Keep | ✅ |
| Auto-repair at merchants that repair | Keep | ✅ |
| Weapon charge and poison icons (off on @g0thiCiCecReaM, on for the other two) | Keep | ✅ |
| Auto-recharge weapons with soul gems | Keep | ✅ |
| Swap message: the build and bar name on screen after a weapon swap | Keep | ✅ |
| Inventory marks on items that belong to a build, and a "Part of build: …" tooltip line | Keep | ✅ |
| Item quality as border colour on the window's gear slots | Keep (it's how the slots are drawn) | ✅ |

### Integrations
| Feature | Status | |
|---|---|---|
| CP per build: the 12 slotted champion stars, saved and slotted with the game's own champion API (no CPSlots) | Keep, now built in | ✅ |
| Quickslots per build: the 8 quickslot-wheel slots (items, and collectibles such as mementos) | Keep, now built in (replaces GQSB) | ✅ |
| FCOIS gear marks | Drop | ✖ |
| CSPS / DynamicCP profiles | Drop | ✖ |

### Styles (from AlphaStyle)
| Feature | Status | |
|---|---|---|
| Outfit slot and title per style | Keep | ✅ |
| Collectibles: mount, pet, hat, skin, hair, facial hair/horns, major/minor adornments, head and body markings, polymorph, costume | Keep | ✅ |
| Costume item (an item worn in the costume slot) | Keep: 1 style uses it | ✅ |
| "Don't change title" per style | Keep (every style has it off) | ✅ |
| A build loads its style | Keep | ✅ |
| AlphaStyle's own window, `/alphastyle`, `/asstore`, `/asload`, its keybind | Drop. Styles are edited in BuildManager's window | ✖ |

### New
| Feature | |
|---|---|
| **Find replaced gear.** When a build's exact item is gone (reconstructed, transmuted to a new copy, deleted, sold), equip a matching item instead: same item ID, trait and enchant, at the best quality you have. Then offer to update the build to it | ✅ |
| **Missing-gear check.** The build's tooltip, and loading a build, list items that aren't worn or in the backpack, and say "in the bank" when it's there (the bank is read whenever it's open) | ✅ |
| **Build export string.** Copy a build as one text line (gear by item link fields, skills, CP, quickslots) to paste in chat or Discord. Paste one in to create a build. Gear from a string is matched like "find replaced gear" | ✅ |
| **Bar-swap safety.** In combat, the change is queued until combat ends, and the build bar shows it as queued; pressing it again cancels. While dead, at a crafting station, or in a menu where gear can't change, it's refused with the reason in chat. If anything fails part-way (a missing item, a full backpack), the build is marked "partly loaded" with what failed | ✅ (❓ Q3 on queue vs refuse) |
| **One-time import** of AlphaGear and AlphaStyle data (section 2) | ✅ |

## 2. Saved data
### Loading only when needed: not possible
ESO reads every enabled add-on's saved-variables file when the UI loads, at login and on
`/reloadui`. Add-ons can't load their data later. From the ESOUI notes, zone loading screens
don't re-read the file, but it's written back at logout and reload. Either way, what we control
is the size:

- Keep the file small (target below), and drop AlphaGear's 4.2 MB once it's removed.
- Build nothing at load time that isn't needed: the main window, its controls and the item
  caches are created the first time the window opens. At login, only the build bar, keybinds
  and widgets start.
- **Considered and rejected:** a separate data add-on you switch on only to edit builds. Turning
  it on or off needs a reload, and keybinds can't load builds while it's off.

### Layout
One file, `SavedVariables\BuildManager.lua`, with one global, `BuildManagerVars`. The server is
the profile level, as the ESOUI moderators require (`GetWorldName()`, so "NA Megaserver").

- **Account-wide** (`ZO_SavedVars:NewAccountWide(..., GetWorldName())`): settings, window
  positions and the import record.
- **Per character** (`ZO_SavedVars:NewCharacterIdSettings(..., GetWorldName())`): builds,
  styles and items. This is keyed by character ID, so renames are safe.

```
BuildManagerVars["NA Megaserver"]["@account"]
├─ ["$AccountWide"] = {
│    version  = 1,
│    settings = { ... },                -- only values that differ from the defaults are kept
│    pos      = { bar = {pt,x,y}, ... },
│    import   = { ag = { [charId] = "2026-11-26 ...", ... }, as = {...} },
│  }
└─ ["<characterId>"] = {
     version = 1, cur = 3,              -- current profile
     items   = { "4801018952908101370;160661:364:50:0:0:0:0:0:0:0:0:0:0:0:1:100:0:1:0:234", ... },
     bank    = "5,17,22",               -- item numbers seen in the bank at the last visit
     styles  = { { n = "DPS", o = 4, t = 5, c = "2:8218,3:261", k = 12 }, ... },
     profiles = {
       { n = "Tank - Trials", last = 3,
         gear   = { [1] = "1:5,2:6,5:7,6:8,...", ... },     -- equip slot : item number
         bars   = { [1] = "40103,40079,40060,22327,22262,22226", ... },
         builds = { [1] = { n = "Respite/Symphony", g = 1, b = {1,2}, s = 3,
                            cp = "...", q = "..." }, ... },
       },
       ...
     },
   }
```

- **Items** are stored once per character: unique ID, `;`, then the item link's fields without
  `|H0:item:`, `|h|h` and trailing zeros. Gear sets point to them by number, and the full link is
  rebuilt when it's needed. Items no build uses any more are removed when the window closes.
- **Gear sets and bars** are one short string each, not a table per slot. Empty slots, empty
  sets and empty builds aren't stored at all.
- **Skills** are ability IDs. Scribed skills get a `c` prefix and their crafted-ability ID.
- **Not stored, because it can be worked out again:** icons, names and qualities (from the link
  or ability ID), which builds use an item (rebuilt in memory for the inventory marks), and
  where an item is (looked up when loading).
- **Settings** only keep what you changed.
- **No string is over 1,999 bytes** (the saved-variables limit). The longest is a gear set:
  16 × ~6 bytes.
- **Size target:** under 100 KB for all of @g0thiCiCecReaM's builds and styles. Worked out from
  the real data: 381 items × ~80 bytes ≈ 30 KB, plus 62 gear sets, 90 bars, 74 builds and 32
  styles. Phase 1 measures the real file after import (test I7).

### Import from AlphaGear and AlphaStyle
- **When it can run:** an add-on can only read another add-on's saved data while that add-on is
  loaded. So the import runs while AlphaGear and AlphaStyle are still enabled (switch-over
  steps 1–2).
- **How it starts:** a button in BuildManager's settings, plus `/bm import`. It's offered once,
  in a dialog, the first time BuildManager loads with AlphaGear present.
- **What it does:** it reads the raw globals `AGX2_Account`, `AGX2_Character` and
  `AlphaStyle_Styles`, and imports **every character of the logged-in account at once**. Run it
  once on each of the three accounts.
- **Only on NA:** it refuses on any other server, because AlphaGear's data isn't split by server.

**Read-only, and safe to run more than once:**
- It only reads those tables and never writes to them. It doesn't hook or call AlphaGear or
  AlphaStyle.
- The old files are rewritten only by AlphaGear and AlphaStyle themselves, the same as on any
  login.
- Each imported profile and style records where it came from (`src = "ag:<character>:<profile>"`).
  Running it again adds only what isn't there yet. It never overwrites or deletes anything, and
  never makes duplicates.
- A "replace imported" option rebuilds profiles that still match their source and that you
  haven't edited since.
- Phase 0 backs up both files first anyway.

**Mapping:**

| AlphaGear / AlphaStyle | BuildManager |
|---|---|
| `AGX2_Character.Default["@acct"]["<name>"]` | That account's character with that name (`GetCharacterInfo`, name formatted with `zo_strformat`). Names that don't match a character (renamed or deleted) are listed in the report and skipped |
| The current profile: top-level rows `[1..16]` | That profile, since its live data is there. `profiles[cur].setdata` is a copy saved on reload and logout |
| `profiles[n].setdata[1..16]` for other profiles | One profile each, with its `name`. Profiles with no gear, skills or build name aren't imported |
| Row `Gear[1..16] = { id, link }` (id ≠ 0) | A gear set. `id` (a unique-ID string) and `link` become an item, de-duplicated by unique ID |
| Row `Skill[1..6]` (ability ID, or crafted-ability ID for scribed skills) | A bar. Scribed skills are recognised with `GetSkillAbilityIndicesFromCraftedAbilityId` |
| Row `Set`: `text[1]` name, `gear` gear row, `skill[1..2]` bar rows, `AlphaStyleId` | A build with name, `g`, `b` and `s`. A row with neither a name nor a reference isn't a build |
| `Set.skill[3]`, `icon`, `lock`, `outfit = -1`, `CPSHostName` | Not imported (unused, or always the default) |
| `AlphaStyle_Styles.Default["@acct"]["<name>"].Styles[id]` | A style. `OutfitId` → `o` (−1 = "no outfit"), `TitleId`/`IgnoreTitle` → `t`, `Collectibles[categoryType]` → `c` (non-zero only), `Costume` → `k` (an item) |
| `AGX2_Account` options and integrations | The matching settings: repair, charge (icon off on @g0thiCiCecReaM), swap message, inventory marks, build bar on, number of build buttons |
| AlphaGear's keybinds | Listed in the import report (`GetActionBindingInfo`), so you can bind the same keys to BuildManager. Keybinds can't be set by an add-on |

At the end, the report goes to chat and the import dialog: per character, the profiles, builds,
gear sets, bars, items and styles imported, plus anything skipped and why.

## 3. How it works (public API only)
Every name below was checked against `ESOUIDocumentation.txt` for API 101051, from the esoui
`live` branch (12.1.7, 2026-11-09). They'll be checked again against 101052 before release.

- **Gear:** `RequestEquipItem(bag, slot, BAG_WORN, equipSlot)` and `RequestUnequipItem`.
  - Items are found by `Id64ToString(GetItemUniqueId(bag, slot))` in the backpack.
  - Moves go one at a time, each waiting for its `EVENT_INVENTORY_SINGLE_SLOT_UPDATE`, so the
    server is never flooded.
  - Two-handers, off-hands and the two rings are ordered so nothing gets swapped onto the
    wrong slot.
- **Skills:** `SlotSkillAbilityInSlot(skillType, lineIndex, skillIndex, actionSlot)` slots on
  the **active** bar only.
  - Indices come from `GetSpecificSkillAbilityKeysByAbilityId` for normal skills, and
    `GetSkillAbilityIndicesFromCraftedAbilityId` for scribed ones.
  - The other bar is slotted after the next weapon swap (`EVENT_ACTIVE_WEAPON_PAIR_CHANGED`),
    as AlphaGear does.
  - **Spike in phase 2:** whether `AddHotbarSlotChangeToAllocationRequest` (with
    `HOTBAR_CATEGORY_BACKUP`) can set the inactive bar without a respec. If it can, no swap is
    needed.
- **CP:** `PrepareChampionPurchaseRequest(false)`, then
  `AddHotbarSlotToChampionPurchaseRequest(slot, championSkillId)` for 1–12, then
  `SendChampionPurchaseRequest()`.
  - Check `GetChampionPurchaseAvailability()` first, and report `EVENT_CHAMPION_PURCHASE_RESULT`.
  - Saved from `GetSlotBoundId(i, HOTBAR_CATEGORY_CHAMPION)`.
- **Quickslots:** `GetSlotBoundId` / `GetSlotType` with `HOTBAR_CATEGORY_QUICKSLOT_WHEEL`.
  - Slotting uses the protected `SelectSlotItem` and `SelectSlotSimpleAction`, through
    `CallSecureProtected`, out of combat only. That's the public way to call a protected
    function, and it's what the game's own UI does.
  - Items are stored by item ID, because quickslot stacks have no fixed unique ID.
- **Styles:**
  - Outfit: `EquipOutfit` / `UnequipOutfit(GAMEPLAY_ACTOR_CATEGORY_PLAYER)`.
  - Title: `SelectTitle`.
  - Collectibles: `UseCollectible(id, GAMEPLAY_ACTOR_CATEGORY_PLAYER)`, only when
    `GetActiveCollectibleByType` shows a different one, one at a time (collectibles have a
    short cooldown).
  - Costume item: equipped like gear.
- **Repair:** `CanStoreRepair()`, `GetRepairAllCost()` and `RepairAll()` on `EVENT_OPEN_STORE`.
  The condition comes from `GetItemCondition`.
- **Charge:** `GetChargeInfoForItem`, `IsItemChargeable`, `GetSoulGemItemInfo` and
  `ChargeItemWithSoulGem`, on the worn-bag inventory event filtered to `BAG_WORN`.
- **Combat and dead:** `EVENT_PLAYER_COMBAT_STATE`, `IsUnitInCombat("player")` and
  `IsUnitDeadOrReincarnating("player")`.
- **Inventory marks and tooltip:** `SecurePostHook` on the inventory lists' row
  `setupCallback`, and `ZO_PostHook(ItemTooltip, "SetBagItem")`. This is the same method
  WritCrafter's `UI/InventoryIcons.lua` and `UI/Tooltip.lua` use. There's no public API for
  inventory icons, so this is the one place that touches ZOS's UI objects. It only adds a
  texture and a tooltip line, and never replaces anything.
- **Not used:** ZOS's `ZO_OUTFIT_MANAGER` and other UI singletons (AlphaGear calls those),
  `SetupSlotHandlers`, and anything marked private. Hooks only add to ZOS code, never replace
  it.

## 4. Repository and deploy (same conventions as WritCrafter / EnhancedUI)
Repo `D:\Projects\Dawn-Patrol-Gaming\buildmanager` (branch `main`, remote
`Dawn-Patrol-Gaming/buildmanager`). The repo root is the add-on root.

```
BuildManager.txt        manifest (PC-only, keyboard: .txt, like WritCrafter)
Bindings.xml            keybinds
Strings/en.lua          every player-facing string
Core/Init.lua           the BuildManager global, constants (equip slots, hotbars)
Core/SavedVars.lua      layout, defaults, version, pruning
Core/Codec.lua          item / gear set / bar / export-string encoding
Core/Items.lua          finding items by unique ID, matching replaced gear, bank snapshot
Core/Queue.lua          one-at-a-time equip steps, combat queue, results
Builds/Gear.lua  Builds/Skills.lua  Builds/Champion.lua  Builds/Quickslots.lua  Builds/Style.lua
Builds/Loader.lua       loads a build: gear → skills → CP → quickslots → style
Builds/Profiles.lua
Import/AlphaGear.lua  Import/AlphaStyle.lua  Import/Report.lua
UI/Window.xml  UI/Window.lua      main window (created on first open)
UI/BuildBar.xml  UI/BuildBar.lua  build buttons + active build
UI/Widgets.lua                    repair / charge icons, swap message
UI/InventoryMarks.lua  UI/Tooltip.lua
UI/ExportDialog.xml  UI/ExportDialog.lua
Settings.lua            LibAddonMenu panel
Main.lua                init on EVENT_ADD_ON_LOADED
scripts/  docs/  README.md  .gitignore
```

- **Manifest:** the ZOS disclaimer header, `## Title: BuildManager`,
  `## Author: @g0thiCiCecReaM`, `## Version: 0.1.0`, `## AddOnVersion: 100`,
  `## APIVersion: 101051 101052`, `## DependsOn: LibAddonMenu-2.0>=43`,
  `## SavedVariables: BuildManagerVars`.
- **One global**, `BuildManager`, plus the `SI_BINDING_NAME_BUILDMANAGER_*` string IDs and the
  XML control names, all prefixed `BuildManager`.
- **Slash commands:** `/bm` (window), `/bm import`, `/bm export`, `/bm debug`. No chat output on
  load.
- **`scripts/`:** copy WritCrafter's `check.lua`, `check_lua.py` and `Deploy.ps1`, and set the
  allowed global to `BuildManager`.
  - WritCrafter's current `Deploy.ps1` no longer uses robocopy. It copies the manifest, every
    file the manifest loads, and `README.md` to `AddOns\BuildManager`, then removes anything else
    there. So `.git`, `docs`, `scripts` and `tests` never get there. I'll use that version as is.
  - **Also copy `check_origin.py`** (❓ Q5). It compares our Lua with AlphaGear's and AlphaStyle's
    and lists anything shared, which is the check the licence situation needs.
- `docs/PLAN.md` (this file), `docs/TESTING.md`, `docs/SAVEDVARS.md` (once phase 1 fixes the
  layout), `README.md` (player guide; AI disclosure first, then required libraries, then
  credits), and `.gitignore`.
- **No commits by Claude:** the user commits by hand.

### Licence
- Nothing from AlphaGear or AlphaStyle is copied: no code, XML, textures, string text, or
  icon/asset files.
- Their saved-data **format** is read so it can be imported. A data format isn't code.
- Icons come from the game's own `/esoui/art/...` textures.
- `check_origin.py` runs before each release. The README credits AlphaGear (AlphaLemming,
  mesota, Kyzeragon) and AlphaStyle (mesota) for the ideas and the import format.

## 5. Phases
Each phase is deployed with `scripts\Deploy.ps1` and tested with its section of
`docs/TESTING.md`. Then the matching AlphaGear/AlphaStyle feature is switched off. Both add-ons
stay installed until the last phase, so nothing is lost if a phase has to be redone.

### Phase 0: backups (no code)
1. Log out, then copy `SavedVariables\AlphaGear.lua` and `AlphaStyle.lua` to
   `Documents\Elder Scrolls Online\addon backup\SavedVariables_2026-11-26\`.
2. Note AlphaGear's keybinds (the import also lists them).

### Phase 1: scaffolding, saved data and import
- Manifest, scripts, `Core/`, `Strings/en.lua`, `Settings.lua`, `Main.lua`.
- `Core/Codec.lua` and `Core/SavedVars.lua` (the layout in section 2).
- `Import/*`.
- A read-only main window: profiles, builds, gear (icon, quality border, tooltip), bars and
  styles. Nothing loads or edits yet.

**Switch-over:** run the import on all three accounts while AlphaGear and AlphaStyle are still
on. Compare BuildManager's window with AlphaGear's for every character. Nothing is turned off
yet.

### Phase 2: loading builds
- `Core/Queue.lua`, `Builds/Gear.lua`, `Skills.lua`, `Loader.lua` and `Profiles.lua`.
- The build bar, keybinds, swap message, and bar-swap safety.
- The spike on slotting the inactive bar (section 3).

**Switch-over:**
- Bind BuildManager's keys to the keys AlphaGear used, and unbind AlphaGear's.
- In AlphaGear, turn off "Show build buttons", "Show equipped build" and "Show weapon swap
  message".
- Play for a few days loading builds only with BuildManager.

### Phase 3: editing builds
- Drag items and skills onto the window.
- "Save what I'm wearing" and "save my bars", per gear set or bar, or for the whole build.
- Clear a slot, rename, create and delete builds and profiles, and link a build to a gear set,
  bars and a style.
- Items no build uses any more are removed.

**Switch-over:** from now on, builds are only changed in BuildManager. AlphaGear's data stops
being current, which is fine because the import is already done.

### Phase 4: styles, CP and quickslots
- `Builds/Style.lua`, `Champion.lua` and `Quickslots.lua`, plus their editors in the window.
- A build loads its style, CP and quickslots after gear and skills.

**Switch-over:**
- In AlphaGear, turn off "Use AlphaStyle" and "Use CP Slots".
- **Disable AlphaStyle** in the add-on list (keep it installed until phase 6).

### Phase 5: gear widgets
- Repair icon and cost, auto-repair, charge and poison icons, auto-recharge, inventory marks and
  the "Part of build" tooltip line.

**Switch-over:** in AlphaGear, turn off the repair icon, repair cost, auto-repair, weapon icon,
auto-charge, item condition and "Mark build items". AlphaGear now does nothing but sit there.

### Phase 6: new features, then remove AlphaGear and AlphaStyle
- Find replaced gear, the missing-gear check (including the bank snapshot), and the export/import
  string.
- `check_origin.py` against both old add-ons, then `docs/SAVEDVARS.md` and the README.

**Switch-over (final):**
1. Log out. Move `AddOns\AlphaGear` and `AddOns\AlphaStyle` out to
   `Documents\Elder Scrolls Online\addon backup\`. ESO finds add-ons up to 3 folders deep under
   `AddOns`, so they have to be fully outside it.
2. Leave `SavedVariables\AlphaGear.lua` and `AlphaStyle.lua` where they are until you're sure.
   Without the add-ons they're no longer loaded, so they cost nothing. Delete them by hand later,
   since the phase 0 backup exists.
3. Log in on each account, `/reloadui`, and run the phase 6 "after removal" checks.

## 6. Open questions
1. **Lock, build icons, bar names:** none of them are used in your data. Drop all three? (Default:
   drop. Empty slots are left alone, as now.)
2. **Load the profile's last build when switching profile:** AlphaGear has it, and it's off for
   all three accounts. Drop it? (Default: drop.)
3. **Bar-swap safety in combat:** queue until combat ends, and show it as queued (default)? Or
   refuse and say why, so nothing changes later by surprise?
4. **Folder and add-on name:** you wrote `AddOns\buildmanager`. The add-on name is the folder
   name, and it's also the saved-variables file name. I'd use `BuildManager` (folder, manifest
   `BuildManager.txt`, `SavedVariables\BuildManager.lua`, global `BuildManager`) to match
   WritCrafter and EnhancedUI. The repo stays `buildmanager`. OK?
5. **`check_origin.py`:** copy it as a fourth script? (Default: yes.)
6. **ESOUI:** is this going to be uploaded to ESOUI, or only used on your three accounts? If
   it's uploaded, the release checklist (WritCrafter's `docs/RELEASING.md`) applies, and the
   import has to cope with other people's AlphaGear data. Bigger files, profiles we haven't
   seen, EU server.
7. **Number of builds and profiles:** keep AlphaGear's limits of 16 builds per profile and 20
   profiles per character? Redharc uses 8 profiles. Fewer limits mean smaller keybind lists.
8. **Other characters:** Does-Many-Thingz has 2 AlphaStyle styles but no AlphaGear builds.
   Import its styles, so they're there for future builds? (Default: yes, everything is
   imported.)
