# BuildManager in-game tests

Run `/reloadui` after every deploy (log out and back in when files were added or removed). A Lua
error popup at any point is a failure: copy its first few lines. Note anything unexpected along
with the exact chat output. Turn debug chat on with `/bm debug` before starting.

**Every deploy:** `luajit scripts\check.lua` and `python -I scripts\check_lua.py` pass (Deploy.ps1
runs both and refuses to deploy otherwise).

Characters used below: Redharc (8 profiles, the most data), Mistinis Ratukas (6 profiles),
Does-Many-Thingz (styles only), Dudley Doolittle (@dawnpatrol_1), Wimrick (@aCti0N_jACks0N).

## Phase 0: backups
| # | Do | Expect |
|---|---|---|
| B1 | Log out, copy `SavedVariables\AlphaGear.lua` and `AlphaStyle.lua` to `addon backup\SavedVariables_2026-11-26\` | Both copies exist, same size as the originals (4.2 MB / 37 KB) |

## Phase 1: saved data and import
| # | Do | Expect |
|---|---|---|
| I1 | Log in with AlphaGear and AlphaStyle on. BuildManager loads | No chat output on load. The import dialog is offered once |
| I2 | Run the import on @g0thiCiCecReaM | Report lists 7 characters with builds: Redharc 8 profiles, Mistinis Ratukas 6, Waterbone 3, Antaa Potkut 3, Kraazy Kitteh 2, Vääristellä 1, Does-Many-Thingz 0 (styles only). Styles: Redharc 13, Waterbone 4, Mistinis Ratukas 4, Vääristellä 3, the other three 2 each. Nothing skipped, or each skip has a reason |
| I3 | Open BuildManager's window and AlphaGear's on Redharc. Compare every profile | Same profile names, the same builds in the same slots with the same names. Each build has the same gear (item, trait, quality on hover) and the same skills on both bars, including scribed skills |
| I4 | Same check on Mistinis Ratukas and one character with 1–3 profiles | Same as I3 |
| I5 | Compare 3 styles on Redharc with AlphaStyle's window | Same name, outfit, title and collectibles. The style with a costume item shows it |
| I6 | Run the import again | Report: nothing new imported, nothing changed. No duplicate profiles or styles |
| I7 | `/reloadui`, log out, check `SavedVariables\BuildManager.lua` | Under 100 KB. Server level is `"NA Megaserver"`, characters are keyed by ID |
| I8 | Check `AlphaGear.lua` and `AlphaStyle.lua` in SavedVariables against the phase 0 backup (with AlphaGear not used in between) | Unchanged by BuildManager (any difference is AlphaGear's own save) |
| I9 | Run the import on @dawnpatrol_1 and @aCti0N_jACks0N | Each reports 0 builds and 1 style. Settings carried over (weapon charge icon on) |
| I10 | Import report | Lists AlphaGear's keybinds with their keys |
| I11 | Rename test: a character that isn't in AlphaGear's data | Not listed as skipped. A name in the data with no matching character is listed as skipped |

## Phase 2: loading builds
| # | Do | Expect |
|---|---|---|
| L1 | Load a build with a different gear set from the build bar | All gear changes, in order, with no item left in the wrong ring or weapon slot. Active build name updates |
| L2 | Load a build that uses a two-hander on one bar and 1h+shield on the other | Both bars' weapons right after a swap |
| L3 | Load a build whose skills differ on both bars | Active bar slotted at once. The other bar after the next weapon swap (or at once, if the spike works). Scribed skills slot |
| L4 | Load a build with empty gear slots | Those slots keep what's worn |
| L5 | Keybinds: build 1–16, next, previous, toggle; profile 1–20, next, previous, toggle | Each does what it says. Toggle with no previous build says so in chat |
| L6 | Load a build in combat | It isn't loaded. The bar shows it as queued, and it loads when combat ends. Pressing it again before then cancels |
| L7 | Load a build while dead, and at a crafting station | Refused, with the reason in chat |
| L8 | Load a build with one item in the bank | The rest loads. The build shows "partly loaded", with the missing item named |
| L9 | Swap bars | The swap message shows the build and bar names |
| L10 | Switch profile | The build bar shows that profile's builds. Nothing is equipped (unless Q2 keeps "load last build") |
| L11 | Move the build bar and the swap message, `/reloadui` | Positions kept |
| L12 | Load 10 builds quickly one after another | No server warning or kick. The last one wins |

## Phase 3: editing builds
| # | Do | Expect |
|---|---|---|
| E1 | Drag an item from the backpack onto a gear slot | Slot shows it. Items that don't fit that slot are refused |
| E2 | Drag a skill from the skills window onto a bar slot; drag one off | Slotted / cleared |
| E3 | "Save what I'm wearing" on a gear set, "save my bars" on a bar | Matches what's worn and slotted, including poisons and scribed skills |
| E4 | Create, rename and delete a build and a profile | Works. Deleting asks first |
| E5 | Two builds share a gear set; change it in one | Both builds show the change |
| E6 | Remove the last build that used an item, close the window, `/reloadui` | That item is gone from `items` in the saved file |

## Phase 4: styles, CP and quickslots
| # | Do | Expect |
|---|---|---|
| S1 | Load a build with a style | Outfit, title, mount, pet, hat, skin and markings change to the style's |
| S2 | A style with "no outfit" | Outfit removed |
| S3 | The style with a costume item | Costume equipped |
| S4 | A style whose collectibles are already active | Nothing toggled off by mistake |
| C1 | Save CP on a build, change your slotted stars, load the build | All 12 slots back as saved |
| C2 | Load a build with CP in combat | CP waits with the rest of the build (L6) |
| Q1 | Save quickslots on a build, change the wheel, load the build | All 8 slots back, items and mementos |
| Q2 | A saved quickslot item you no longer have | That slot is left alone and named in the result |
| X1 | AlphaStyle disabled, `/reloadui` | No errors. Builds still load their styles |

## Phase 5: gear widgets
| # | Do | Expect |
|---|---|---|
| W1 | Worn armor below 100 % | Repair icon shows the lowest condition and the repair cost |
| W2 | Open a merchant that repairs | Repaired. Chat says how many items and the cost. Not enough gold says so |
| W3 | Use a weapon until its charge drops, with soul gems in the backpack | Recharged automatically, with one chat line |
| W4 | Charge and poison icons | Show charge % and poison count for both bars. Hidden on @g0thiCiCecReaM by default (imported setting) |
| W5 | Backpack and bank | Build items have a mark. Their tooltip has "Part of build: …" with every build that uses them |
| W6 | Crafting station deconstruction list | Build items marked there too |

## Phase 6: new features
| # | Do | Expect |
|---|---|---|
| N1 | Reconstruct or transmute an item a build uses, then load the build | The matching copy is equipped. You're offered to update the build to it |
| N2 | An item a build uses is in the bank | The build's tooltip and the load result say "in the bank" |
| N3 | Export a build, paste the string into chat | One line, under the chat limit |
| N4 | Paste the string back in on another character | A new build is created. Gear is matched by item; missing gear is listed |
| N5 | Paste a broken string | Refused with a clear message, no error |

### After removal (final switch-over)
| # | Do | Expect |
|---|---|---|
| R1 | AlphaGear and AlphaStyle moved out of `AddOns`, log in on each account | Neither appears in the add-on list. No errors |
| R2 | Load builds, styles, CP and quickslots on Redharc | Same as phases 2 and 4 |
| R3 | Settings → BuildManager → Import | Says AlphaGear isn't loaded, so there's nothing to import |
| R4 | Login and `/reloadui` time | No slower than before. Note what you see |
