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

Unlike AlphaGear, BuildManager is organised around the game's own **Armory builds**, which
section 1 describes.

### What the saved data shows (read 2026-11-26)
- **Only @g0thiCiCecReaM has AlphaGear builds:** 7 characters with builds in 1–8 profiles each.
  That's 74 builds, 62 gear sets and 90 skill bars in total. Redharc has the most (8 profiles).
  @dawnpatrol_1 (Dudley Doolittle) and @aCti0N_jACks0N (Wimrick) have only AlphaGear's empty
  defaults, and one AlphaStyle style each.
- **AlphaGear fields never used:** the build icon (always 0), the lock (always 0) and AlphaGear's
  own per-build outfit (always "keep", because AlphaStyle sets the outfit). Only 1 build names
  its bars.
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
- **Builds:** profiles + build bar, and the build keybinds. Not undress or copy/paste.
- **Gear widgets:** repair, weapon charge, swap message and inventory marks. All four.
- **Integrations:** CP per build and quickslots per build, both done with the game's own API, so
  no CPSlots or GQSB is needed. FCOIS, CSPS and DynamicCP are dropped.
- **Styles:** outfit + title, collectibles, and loading a style with a gear set. Not switching a
  style on its own.
- **New:** find replaced gear, missing-gear check, build export string, and bar-swap safety.
- **Server:** NA only.
- **Armory builds** are the top level (section 1):
  - Profiles hang under an Armory build, or under "Any build".
  - Gear sets hang under profiles.
  - A profile has a name only. A gear set has a name and a description.
- **When an Armory build is restored:** a setting chooses between loading its default profile
  and gear set, or only switching to its profiles. A second setting opens (or doesn't open)
  BuildManager's window.
- **Imported AlphaGear profiles stay unlinked** until you link them by hand.
- **"Any build" profiles** only show when the loaded Armory build has every skill and CP star
  their gear sets use.
- **No gear checks against the Armory build:** people carry several armour sets in their
  inventory, so what you're wearing says nothing about which Armory build is loaded.
- **Bank and house storage:** deposit gear that doesn't belong to the loaded Armory build, and
  withdraw all the gear of a profile's gear sets. Both are offered when the bank or a storage
  container is open.

## 1. The model: Armory build → profile → gear set
```
Armory build (the game's: name and icon from the Armory, e.g. "Tank")
├─ default profile: "Trial tanking"
├─ Profile "Dungeon tanking"   (name, max 100 characters; default gear set: "Pinnacle")
│  ├─ Gear set "Pinnacle"      (name, max 100; description, max 255)
│  └─ Gear set "Vateshran"
└─ Profile "Trial tanking"
   └─ ...
"Any build"
└─ Profile "Crafting", "Fashion", ... (shown only when their skills and CP are available)
Not linked
└─ Profiles you haven't linked yet (every imported AlphaGear profile starts here)
```

### Armory builds
- The game's Armory builds for this character, read live: `GetNumUnlockedArmoryBuilds()`,
  `GetArmoryBuildName(i)`, and the icon from `GetArmoryBuildIconIndex(i)` (game texture
  `EsoUI/Art/Armory/BuildIcons/buildIcon_<n>.dds`).
- BuildManager stores only the build's **index**. Renaming the build or changing its icon in the
  Armory changes what BuildManager shows. It doesn't break the link.
- **Which Armory build is loaded:** the game has no function for this. BuildManager remembers
  the last successful restore (`EVENT_ARMORY_BUILD_RESTORE_RESPONSE` with
  `ARMORY_BUILD_RESTORE_RESULT_SUCCESS` and the build's index) per character.
  - Until it has seen one, the loaded Armory build is "Unknown", and you pick it in the window.
  - There's no guessing from what you're wearing.
- BuildManager never restores an Armory build itself. You do that at an Armory station, as now.

### Profiles
- A **name** (max 100 characters).
- **Linked to:** one Armory build, "Any build", or not linked.
- A **default gear set**.
- Each Armory build has a **default profile**. You set it in the window.
- **Available profiles** (on the build bar and for the profile keybinds):
  - every profile linked to the loaded Armory build, plus
  - every "Any build" profile whose gear sets only use skills and CP stars the loaded Armory
    build has (see "Any build" below).
- Not-linked profiles are only in the window. You can still load their gear sets from there.

### Gear sets
A gear set has a **name** (max 100 characters) and a **description** (max 255 characters). Each
of these parts is optional; a part you leave unset leaves the game's state as it is:

- **Gear:** 14 gear slots + 2 poisons, each the exact item by unique ID.
- **Skills:** the front bar and the back bar (5 skills + ultimate each), including scribed
  skills.
- **CP:** the 12 slotted champion stars.
- **Quickslots:** the 8 quickslot-wheel slots.
- **Cosmetics:** one of the character's styles (outfit, title, collectibles, costume).
  - Styles are a list per character that gear sets point to, so 59 imported builds sharing 13
    styles stay that way.
  - Editing a style changes it for every gear set that uses it.

Gear sets don't share gear or bars with each other. AlphaGear's "connect" let several builds
use the same gear row; on import each gear set gets its own copy. Items are stored once per
character, so the copies cost almost nothing.

### "Any build"
An "Any build" profile is shown only if every gear set in it uses only skills and CP stars the
loaded Armory build has:

- **Skill:** `GetSpecificSkillAbilityKeysByAbilityId` gives the skill and the morph. The skill
  must be purchased (`IsSkillAbilityPurchased`), on that morph
  (`GetProgressionSkillCurrentMorphSlot`), and its skill line active (`GetSkillLineDynamicInfo`).
- **Scribed skill:** `IsCraftedAbilityUnlocked` and its skill purchased.
- **CP star:** `WouldChampionSkillNodeBeUnlocked(id, GetNumPointsSpentOnChampionSkill(id))` and
  slottable (`CanChampionSkillTypeBeSlotted(GetChampionSkillType(id))`).
- **Not checked:** gear, quickslots and cosmetics.
- **When it's checked:** after a restore, and again on `EVENT_SKILLS_FULL_UPDATE`,
  `EVENT_SKILL_POINTS_CHANGED` and `EVENT_CHAMPION_PURCHASE_RESULT`, so it stays right when you
  respec by hand.
- In the window, a hidden "Any build" profile is shown greyed, with what it's missing ("needs
  Pierce Armor").

### When an Armory build is restored
Two settings:

- **On restore** (default "Load its default profile and gear set"):
  - Load: switch to the Armory build's default profile, then load that profile's default gear
    set.
  - "Switch to its profiles only": the build bar shows the default profile's gear sets, and
    nothing is loaded.
  - With no default profile set, the first linked profile is used. With no linked profile,
    nothing is loaded, and the build bar shows the "Any build" profiles.
- **Open BuildManager after a restore** (default off).

The restore itself has already set gear, skills, CP and outfit from the Armory. The default gear
set is then applied on top, waiting for the Armory's cooldown and changes to finish.

### Bank and house storage
When the bank (`BAG_BANK`, plus `BAG_SUBSCRIBER_BANK` with ESO Plus) or a house storage
container (`IsHouseBankBag`) opens, a small BuildManager panel appears next to it:

- **Deposit gear not for <Armory build>:** moves backpack items that are in some gear set but
  not in any profile available for the loaded Armory build.
  - Items in no gear set are left alone.
  - So are worn items, stolen items (they can't be deposited), and anything a profile for the
    loaded Armory build also uses.
  - Disabled while the Armory build is "Unknown".
- **Withdraw profile [▼]:** moves every item of every gear set in the chosen profile (default:
  the current one) from this bank or container to the backpack.
- **Settings:**
  - Deposit automatically when the bank opens (default off).
  - Deposit automatically when house storage opens (default off).
  - Show the panel at house storage (default on).
- **How items move:**
  - One at a time with `RequestMoveItem` through `CallSecureProtected`, each waiting for its
    inventory update.
  - It stops when the backpack or bank is full and says how many items were left. The bank fills
    `BAG_BANK` first, then `BAG_SUBSCRIBER_BANK`.
  - The result goes to chat: "Deposited 23 items, 2 left (bank full)".
- What's in each bank and container is remembered, for the missing-gear check.

## 2. Features: kept, dropped and new
✅ = you said you use this. ❓ = needs your answer (see "Open questions"; the default is shown).
✖ = you didn't pick it, so it's dropped.

### Builds (from AlphaGear, reshaped by section 1)
| Feature | Status | |
|---|---|---|
| Profiles of gear sets (AlphaGear's profiles of builds) | Keep, now linked to Armory builds | ✅ |
| Gear, front and back bar per gear set, including scribed skills | Keep | ✅ |
| Build bar: a row of gear-set buttons on screen, plus the loaded Armory build, profile and gear set. Hover shows the description | Keep | ✅ |
| Changing gear set in combat waits until combat ends | Keep, reworked as "bar-swap safety" below | ✅ |
| Keybinds: gear set 1–16 of the current profile, next/previous/toggle gear set; profile 1–20 of the available profiles, next/previous/toggle profile; show window | Keep | ✅ |
| Main window to edit everything (drag items and skills in, "save what I'm wearing", names, links, defaults) | Keep. You can't make gear sets without it | ✅ |
| Empty slots in a gear set are left as they are | Keep: this is AlphaGear's "unlocked" behaviour, which every build uses | ✅ |
| Several builds sharing one gear row (AlphaGear's "connect") | Replaced: each gear set owns its gear and bars | ✅ (your model) |
| Deposit and withdraw gear at the bank | Keep, reworked as the bank and house storage panel (section 1) | ✅ |
| Lock: unequip slots that are empty in the gear set | Drop: unused | ❓ Q1 |
| Build icons (21 AlphaGear textures) | Drop: unused, and the textures can't be copied. The Armory build's icon is shown instead | ❓ Q1 |
| Bar names | Drop: used once | ❓ Q1 |
| Load the profile's last build when switching profile | Replaced by each profile's default gear set | ✅ |
| Copy/paste gear sets and bars; `/agimport` from another character | Drop | ✖ |
| Undress / unequip-all keybind | Drop | ✖ |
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
| Swap message: the gear set and bar on screen after a weapon swap | Keep | ✅ |
| Inventory marks on items in a gear set, and a "Part of: <profile> / <gear set>" tooltip line | Keep | ✅ |
| Item quality as border colour on the window's gear slots | Keep (it's how the slots are drawn) | ✅ |

### Integrations
| Feature | Status | |
|---|---|---|
| CP per gear set: the 12 slotted champion stars, with the game's own champion API (no CPSlots) | Keep, now built in | ✅ |
| Quickslots per gear set: the 8 quickslot-wheel slots (items, and collectibles such as mementos) | Keep, now built in (replaces GQSB) | ✅ |
| FCOIS gear marks | Drop | ✖ |
| CSPS / DynamicCP profiles | Drop | ✖ |

### Cosmetics (from AlphaStyle)
| Feature | Status | |
|---|---|---|
| Outfit slot and title per style | Keep | ✅ |
| Collectibles: mount, pet, hat, skin, hair, facial hair/horns, major/minor adornments, head and body markings, polymorph, costume | Keep | ✅ |
| Costume item (an item worn in the costume slot) | Keep: 1 style uses it | ✅ |
| "Don't change title" per style | Keep (every style has it off) | ✅ |
| A gear set loads its style | Keep | ✅ |
| AlphaStyle's own window, `/alphastyle`, `/asstore`, `/asload`, its keybind | Drop. Styles are edited in BuildManager's window | ✖ |

### New
| Feature | |
|---|---|
| **Armory build links** (section 1): profiles under Armory builds or "Any build", defaults, and what happens on restore | ✅ |
| **Bank and house storage panel** (section 1): deposit gear not for the loaded Armory build; withdraw a profile's gear | ✅ |
| **Find replaced gear.** When a gear set's exact item is gone (reconstructed, transmuted to a new copy, deleted, sold), equip a matching item instead: same item ID, trait and enchant, at the best quality you have. Then offer to update the gear set to it | ✅ |
| **Missing-gear check.** The gear set's tooltip, and loading it, list items that aren't worn or in the backpack. When BuildManager last saw an item in the bank or a storage container, it says where | ✅ |
| **Export string.** Copy a gear set as one text line (gear by item link fields, skills, CP, quickslots) to paste in chat or Discord. Paste one in to create a gear set. Gear from a string is matched like "find replaced gear" | ✅ |
| **Bar-swap safety.** In combat, the change is queued until combat ends, and the build bar shows it as queued; pressing it again cancels. While dead, at a crafting station, or in a menu where gear can't change, it's refused with the reason in chat. If anything fails part-way (a missing item, a full backpack), the gear set is marked "partly loaded" with what failed | ✅ (❓ Q2 on queue vs refuse) |
| **One-time import** of AlphaGear and AlphaStyle data (section 3) | ✅ |

## 3. Saved data
### Loading only when needed: not possible
ESO reads every enabled add-on's saved-variables file when the UI loads, at login and on
`/reloadui`. Add-ons can't load their data later. From the ESOUI notes, zone loading screens
don't re-read the file, but it's written back at logout and reload. Either way, what we control
is the size:

- Keep the file small (target below), and drop AlphaGear's 4.2 MB once it's removed.
- Build nothing at load time that isn't needed: the main window, its controls and the item
  caches are created the first time the window opens. At login, only the build bar, keybinds,
  widgets and the restore and bank listeners start.
- **Considered and rejected:** a separate data add-on you switch on only to edit gear sets.
  Turning it on or off needs a reload, and keybinds can't load gear sets while it's off.

### Layout
One file, `SavedVariables\BuildManager.lua`, with one global, `BuildManagerVars`. The server is
the profile level, as the ESOUI moderators require (`GetWorldName()`, so "NA Megaserver").

- **Account-wide** (`ZO_SavedVars:NewAccountWide(..., GetWorldName())`): settings, window
  positions and the import record.
- **Per character** (`ZO_SavedVars:NewCharacterIdSettings(..., GetWorldName())`): Armory links,
  profiles, gear sets, styles and items. This is keyed by character ID, so renames are safe.

```
BuildManagerVars["NA Megaserver"]["@account"]
├─ ["$AccountWide"] = {
│    version  = 1,
│    settings = { ... },                -- only values that differ from the defaults are kept
│    pos      = { bar = {pt,x,y}, ... },
│    import   = { ag = { [charId] = "2026-11-26 ...", ... }, as = {...} },
│  }
└─ ["<characterId>"] = {
     version = 1,
     ab   = 2,                          -- last restored Armory build index (nil = Unknown)
     cur  = 3,                          -- current profile
     abDef = { [2] = 3, [5] = 1 },      -- Armory build index → default profile
     items = { "4801018952908101370;160661:364:50:0:0:0:0:0:0:0:0:0:0:0:1:100:0:1:0:234", ... },
     seen  = { [2] = "5,17,22", [27] = "40" },  -- bag ID → item numbers last seen there
     styles = { { n = "DPS", o = 4, t = 5, c = "2:8218,3:261", k = 12 }, ... },
     profiles = {
       { n = "Trial tanking", ab = 2,   -- Armory build index, 0 = Any build, nil = not linked
         def = 1,                       -- default gear set
         src = "ag:Redharc:3",          -- only on imported profiles
         sets = {
           { n = "Respite/Symphony", d = "Off-tank for ...",
             g  = "1:5,2:6,5:7,6:8,...",                 -- equip slot : item number
             f  = "40103,40079,40060,22327,22262,22226", -- front bar
             b  = "...",                                  -- back bar
             cp = "...", q = "...", s = 3 },             -- CP, quickslots, style number
         },
       },
     },
   }
```

- **Items** are stored once per character: unique ID, `;`, then the item link's fields without
  `|H0:item:`, `|h|h` and trailing zeros. Gear sets point to them by number, and the full link is
  rebuilt when it's needed. Items no gear set uses any more are removed when the window closes.
- **Gear, bars, CP and quickslots** are one short string each, not a table per slot. Empty slots,
  unset parts and empty descriptions aren't stored at all.
- **Skills** are ability IDs. Scribed skills get a `c` prefix and their crafted-ability ID.
- **Names and descriptions** are capped when typed (`SetMaxInputChars(100)` / `(255)`), so the
  biggest gear set is well under the 1,999-byte limit per saved string.
- **Not stored, because it can be worked out again:**
  - Armory build names and icons, read live.
  - Icons, item names and qualities, from the link or ability ID.
  - Which gear sets use an item, rebuilt in memory for the marks and the deposit.
  - Whether an "Any build" profile is available, checked live.
- **Settings** only keep what you changed.
- **Size target:** under 100 KB for all of @g0thiCiCecReaM's data. Worked out from the real
  data: 381 items × ~80 bytes ≈ 30 KB, plus 74 gear sets × ~150 bytes ≈ 11 KB, plus 32 styles.
  Phase 1 measures the real file after import (test I7).

### Import from AlphaGear and AlphaStyle
- **When it can run:** an add-on can only read another add-on's saved data while that add-on is
  loaded. So the import runs while AlphaGear and AlphaStyle are still enabled.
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
- Each imported profile and style records where it came from (`src`). Running it again adds
  only what isn't there yet. It never overwrites or deletes anything, and never makes
  duplicates.
- Phase 0 backs up both files first anyway.
- **Imported profiles are always "Not linked".** You link each one to an Armory build, or to
  "Any build", in the window. The import report reminds you.

**Mapping:**

| AlphaGear / AlphaStyle | BuildManager |
|---|---|
| `AGX2_Character.Default["@acct"]["<name>"]` | That account's character with that name (`GetCharacterInfo`, name formatted with `zo_strformat`). Names that don't match a character (renamed or deleted) are listed in the report and skipped |
| The current profile: top-level rows `[1..16]` | That profile, since its live data is there. `profiles[cur].setdata` is a copy saved on reload and logout |
| `profiles[n].setdata[1..16]` for other profiles | One profile each: `name` (cut to 100 characters), not linked. Profiles with no gear, skills or build name aren't imported |
| A row whose `Set` has a name (`text[1]`) or points to a gear row or bar row | A gear set: name = `text[1]`, or "Gear set N"; no description |
| …its `Set.gear` → that row's `Gear[1..16] = { id, link }` | The gear set's gear. `id` (a unique-ID string) and `link` become an item, de-duplicated by unique ID |
| …its `Set.skill[1]` / `[2]` → those rows' `Skill[1..6]` | Front bar / back bar. Scribed skills are recognised with `GetSkillAbilityIndicesFromCraftedAbilityId` |
| …its `AlphaStyleId` | The gear set's style (that character's imported style) |
| The profile's `lastset` | The profile's default gear set (otherwise the first) |
| `Set.skill[3]`, `icon`, `lock`, `outfit = -1`, `CPSHostName`, bar names | Not imported (unused, or always the default) |
| `AlphaStyle_Styles.Default["@acct"]["<name>"].Styles[id]` | A style. `OutfitId` → `o` (−1 = "no outfit"), `TitleId`/`IgnoreTitle` → `t`, `Collectibles[categoryType]` → `c` (non-zero only), `Costume` → `k` (an item) |
| `AGX2_Account` options and integrations | The matching settings: repair, charge (icon off on @g0thiCiCecReaM), swap message, inventory marks, build bar on, number of buttons |
| AlphaGear's keybinds | Listed in the import report (`GetActionBindingInfo`), so you can bind the same keys to BuildManager. Keybinds can't be set by an add-on |

At the end, the report goes to chat and the import dialog: per character, the profiles, gear
sets, items and styles imported, plus anything skipped and why.

## 4. How it works (public API only)
Every name below was checked against `ESOUIDocumentation.txt` for API 101051, from the esoui
`live` branch (12.1.7, 2026-11-09). They'll be checked again against 101052 before release. The
Armory and "Any build" calls are in section 1.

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
- **Cosmetics:**
  - Outfit: `EquipOutfit` / `UnequipOutfit(GAMEPLAY_ACTOR_CATEGORY_PLAYER)`.
  - Title: `SelectTitle`.
  - Collectibles: `UseCollectible(id, GAMEPLAY_ACTOR_CATEGORY_PLAYER)`, only when
    `GetActiveCollectibleByType` shows a different one, one at a time (collectibles have a
    short cooldown).
  - Costume item: equipped like gear.
- **Bank and storage:**
  - Events: `EVENT_OPEN_BANK(bankBag)` / `EVENT_CLOSE_BANK`, with `IsHouseBankBag(bankBag)`.
  - Moves: `RequestMoveItem` (protected, through `CallSecureProtected`).
  - Space: `GetNumBagFreeSlots`, `FindFirstEmptySlotInBag`.
  - Stolen items: `IsItemStolen`.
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
- **Not used:**
  - `RestoreArmoryBuild`: needs the Armory station, and that's yours to do.
  - ZOS's `ZO_OUTFIT_MANAGER`, `ZO_ARMORY_MANAGER` and other UI singletons.
  - `SetupSlotHandlers`, and anything marked private.
  - Hooks only add to ZOS code, never replace it.

## 5. Repository and deploy (same conventions as WritCrafter / EnhancedUI)
Repo `D:\Projects\Dawn-Patrol-Gaming\buildmanager` (branch `main`, remote
`Dawn-Patrol-Gaming/buildmanager`). The repo root is the add-on root.

```
BuildManager.txt        manifest (PC-only, keyboard: .txt, like WritCrafter)
Bindings.xml            keybinds
Strings/en.lua          every player-facing string
Core/Init.lua           the BuildManager global, constants (equip slots, hotbars, limits)
Core/SavedVars.lua      layout, defaults, version, pruning
Core/Codec.lua          item / gear / bar / CP / quickslot / export-string encoding
Core/Items.lua          finding items by unique ID, matching replaced gear, where items were seen
Core/Queue.lua          one-at-a-time equip and move steps, combat queue, results
Armory/Armory.lua       Armory builds, restore tracking, defaults, which profiles are available
Armory/Availability.lua skill and CP checks for "Any build" profiles
Sets/Gear.lua  Sets/Skills.lua  Sets/Champion.lua  Sets/Quickslots.lua  Sets/Cosmetics.lua
Sets/Loader.lua         loads a gear set: gear → skills → CP → quickslots → cosmetics
Sets/Profiles.lua
Storage/Bank.lua        bank / house storage deposit and withdraw
Import/AlphaGear.lua  Import/AlphaStyle.lua  Import/Report.lua
UI/Window.xml  UI/Window.lua      main window (created on first open)
UI/BuildBar.xml  UI/BuildBar.lua  gear-set buttons, loaded Armory build / profile / gear set
UI/BankPanel.xml  UI/BankPanel.lua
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
  - **Also copy `check_origin.py`** (❓ Q4). It compares our Lua with AlphaGear's and AlphaStyle's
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

## 6. Phases
Each phase is deployed with `scripts\Deploy.ps1` and tested with its section of
`docs/TESTING.md`. Then the matching AlphaGear/AlphaStyle feature is switched off. Both add-ons
stay installed until the last phase, so nothing is lost if a phase has to be redone.

### Phase 0: backups (no code)
1. Log out, then copy `SavedVariables\AlphaGear.lua` and `AlphaStyle.lua` to
   `Documents\Elder Scrolls Online\addon backup\SavedVariables_2026-11-26\`.
2. Note AlphaGear's keybinds (the import also lists them).

### Phase 1: scaffolding, saved data, import, Armory links
- Manifest, scripts, `Core/`, `Strings/en.lua`, `Settings.lua`, `Main.lua`.
- `Core/Codec.lua` and `Core/SavedVars.lua` (the layout in section 3).
- `Import/*`.
- `Armory/Armory.lua`: list Armory builds, track restores.
- The main window, with editing limited to organising:
  - Armory builds down the side, with their linked profiles, then "Any build" and "Not linked".
  - Link a profile, set the defaults, rename profiles and gear sets, write descriptions.
  - Gear (icon, quality border, tooltip), bars and cosmetics are shown but not editable yet.
  - Nothing loads yet.

**Switch-over:**
- Run the import on all three accounts while AlphaGear and AlphaStyle are still on.
- Compare BuildManager's window with AlphaGear's for every character.
- Link the imported profiles to your Armory builds, and set the defaults.
- Nothing is turned off yet.

### Phase 2: loading gear sets, restore behaviour
- `Core/Queue.lua`, `Sets/Gear.lua`, `Skills.lua`, `Loader.lua` and `Profiles.lua`.
- `Armory/Availability.lua`, and the two on-restore settings.
- The build bar, keybinds, swap message, and bar-swap safety.
- The spike on slotting the inactive bar (section 4).

**Switch-over:**
- Bind BuildManager's keys to the keys AlphaGear used, and unbind AlphaGear's.
- In AlphaGear, turn off "Show build buttons", "Show equipped build" and "Show weapon swap
  message".
- Play for a few days loading gear sets only with BuildManager, restoring Armory builds as
  usual.

### Phase 3: editing gear sets
- Drag items and skills onto the window.
- "Save what I'm wearing" and "save my bars", per part or for the whole gear set.
- Clear a slot, and create and delete gear sets and profiles.
- Items no gear set uses any more are removed.

**Switch-over:** from now on, gear sets are only changed in BuildManager. AlphaGear's data stops
being current, which is fine because the import is already done.

### Phase 4: cosmetics, CP and quickslots
- `Sets/Cosmetics.lua`, `Champion.lua` and `Quickslots.lua`, plus their editors and the style
  list in the window.
- A gear set loads its CP, quickslots and cosmetics after gear and skills.
- "Any build" availability now covers CP too.

**Switch-over:**
- In AlphaGear, turn off "Use AlphaStyle" and "Use CP Slots".
- **Disable AlphaStyle** in the add-on list (keep it installed until phase 7).

### Phase 5: gear widgets
- Repair icon and cost, auto-repair, charge and poison icons, auto-recharge, inventory marks and
  the "Part of" tooltip line.

**Switch-over:** in AlphaGear, turn off the repair icon, repair cost, auto-repair, weapon icon,
auto-charge, item condition and "Mark build items". AlphaGear now does nothing but sit there.

### Phase 6: bank and house storage
- `Storage/Bank.lua` and `UI/BankPanel.*`.
- Remembering which items are in each bank and container.

**Switch-over:** nothing to turn off. AlphaGear's bank buttons were never used.

### Phase 7: new features, then remove AlphaGear and AlphaStyle
- Find replaced gear, the missing-gear check, and the export/import string.
- `check_origin.py` against both old add-ons, then `docs/SAVEDVARS.md` and the README.

**Switch-over (final):**
1. Log out. Move `AddOns\AlphaGear` and `AddOns\AlphaStyle` out to
   `Documents\Elder Scrolls Online\addon backup\`. ESO finds add-ons up to 3 folders deep under
   `AddOns`, so they have to be fully outside it.
2. Leave `SavedVariables\AlphaGear.lua` and `AlphaStyle.lua` where they are until you're sure.
   Without the add-ons they're no longer loaded, so they cost nothing. Delete them by hand later,
   since the phase 0 backup exists.
3. Log in on each account, `/reloadui`, and run the phase 7 "after removal" checks.

## 7. Open questions
1. **Lock, build icons, bar names:** none of them are used in your data. Drop all three?
   (Default: drop. Empty slots are left alone, as now. The Armory build's icon stands in for
   build icons.)
2. **Bar-swap safety in combat:** queue until combat ends, and show it as queued (default)? Or
   refuse and say why, so nothing changes later by surprise?
3. **Folder and add-on name:** you wrote `AddOns\buildmanager`. The add-on name is the folder
   name, and it's also the saved-variables file name. I'd use `BuildManager` (folder, manifest
   `BuildManager.txt`, `SavedVariables\BuildManager.lua`, global `BuildManager`) to match
   WritCrafter and EnhancedUI. The repo stays `buildmanager`. OK?
4. **`check_origin.py`:** copy it as a fourth script? (Default: yes.)
5. **ESOUI:** is this going to be uploaded to ESOUI, or only used on your three accounts? If
   it's uploaded, the release checklist (WritCrafter's `docs/RELEASING.md`) applies, and the
   import has to cope with other people's AlphaGear data. Bigger files, profiles we haven't
   seen, EU server.
6. **Limits:** 16 gear sets per profile (matching the gear-set keybinds), and no limit on the
   number of profiles, with keybinds for the first 20 available? (Default: yes.)
7. **"Any build" check:** you said a profile is hidden when the loaded Armory build lacks its
   skills or CP. If just one of its gear sets needs a missing skill, should the whole profile
   hide (default, as you described it), or should the profile stay and only that gear set be
   greyed out?
8. **Linked profiles with missing skills:** if a profile linked to an Armory build has a gear
   set using a skill that Armory build doesn't have (e.g. after you change the Armory build),
   should that gear set be greyed out with a warning (default), or hidden?
9. **Deposit scope:** "Deposit gear not for <Armory build>" only touches items that are in some
   gear set. Should gear used only by "Not linked" profiles be deposited too (default yes, it
   isn't for the loaded Armory build), or left in the backpack?
10. **Other characters:** Does-Many-Thingz has 2 AlphaStyle styles but no AlphaGear builds.
    Import its styles, so they're there for future gear sets? (Default: yes, everything is
    imported.)
