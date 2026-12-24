# BuildManager in-game tests

Run `/reloadui` after every deploy (log out and back in when files were added or removed). A Lua
error popup at any point is a failure: copy its first few lines. Note anything unexpected along
with the exact chat output. Turn debug chat on with `/bm debug` before starting.

**Every deploy:** `luajit scripts\check.lua` and `python -I scripts\check_lua.py` pass (Deploy.ps1
runs both and refuses to deploy otherwise).

Characters used below: Redharc (8 AlphaGear profiles, 9 Armory builds), Mistinis Ratukas
(6 profiles), Does-Many-Thingz (styles only), Dudley Doolittle (@dawnpatrol_1), Wimrick
(@aCti0N_jACks0N).

## Phase 0: backups
| # | Do | Expect |
|---|---|---|
| B1 | Log out, copy `SavedVariables\AlphaGear.lua` and `AlphaStyle.lua` to `addon backup\SavedVariables_2026-11-26\` | Both copies exist, same size as the originals (4.2 MB / 37 KB) |

## Phase 1: saved data, import, Armory links
| # | Do | Expect |
|---|---|---|
| I1 | Log in with AlphaGear and AlphaStyle on. BuildManager loads | No chat output on load. The import dialog is offered once |
| I2 | Run the import on @g0thiCiCecReaM | Report lists 7 characters: Redharc 8 profiles, Mistinis Ratukas 6, Waterbone 3, Antaa Potkut 3, Kraazy Kitteh 2, Vääristellä 1, Does-Many-Thingz 0 (styles only). Styles: Redharc 13, Waterbone 4, Mistinis Ratukas 4, Vääristellä 3, the other three 2 each. Nothing skipped, or each skip has a reason. A reminder that every profile is "Not linked" |
| I3 | Open BuildManager's window and AlphaGear's on Redharc. Compare every profile | Every profile is under "Not linked". Same names, the same gear sets (AlphaGear's builds) in the same order and with the same names. Each has the same gear (item, trait, quality on hover) and the same skills on both bars, including scribed skills. The default gear set is the one AlphaGear last loaded in that profile |
| I4 | Same check on Mistinis Ratukas and one character with 1–3 profiles | Same as I3 |
| I5 | Compare 3 styles on Redharc with AlphaStyle's window | Same name, outfit, title and collectibles. The style with a costume item shows it |
| I6 | Two AlphaGear builds that shared one gear row | Both gear sets show that gear. Changing one later (phase 3) doesn't change the other |
| I7 | `/reloadui`, log out, check `SavedVariables\BuildManager.lua` | Under 100 KB. Server level is `"NA Megaserver"`, characters are keyed by ID |
| I8 | Run the import again | Report: nothing new imported, nothing changed. No duplicate profiles or styles. Links and defaults you set are kept |
| I9 | Check `AlphaGear.lua` and `AlphaStyle.lua` in SavedVariables against the phase 0 backup (with AlphaGear not used in between) | Unchanged by BuildManager (any difference is AlphaGear's own save) |
| I10 | Run the import on @dawnpatrol_1 and @aCti0N_jACks0N | Each reports 0 profiles and 1 style. Settings carried over (weapon charge icon on) |
| I11 | Import report | Lists AlphaGear's keybinds with their keys |
| I12 | A character name in AlphaGear's data with no matching character | Listed as skipped, with the name |
| A1 | Window on Redharc | All 9 Armory builds listed with the Armory's names and icons, plus "Any build" and "Not linked" |
| A2 | Rename an Armory build and change its icon at the Armory, open the window | New name and icon. Its linked profiles are still there |
| A3 | Link a profile to an Armory build, another to "Any build", set an Armory build's default profile and a profile's default gear set, `/reloadui` | All kept |
| A4 | Type a 101st character in a profile or gear-set name, a 256th in a description | Not accepted |
| A5 | Before any restore on a character | The build bar and window show the Armory build as "Unknown". Picking one in the window sets it |
| A6 | Restore an Armory build at the station | The window and build bar show that Armory build as loaded, and keep it after `/reloadui` |

## Phase 2: loading gear sets, restore behaviour
| # | Do | Expect |
|---|---|---|
| L1 | Load a gear set with different gear from the build bar | All gear changes, in order, with no item left in the wrong ring or weapon slot. The loaded gear set's name updates |
| L2 | Load a gear set that uses a two-hander on one bar and 1h+shield on the other | Both bars' weapons right after a swap |
| L3 | Load a gear set whose skills differ on both bars | Active bar slotted at once. The other bar after the next weapon swap (or at once, if the spike works). Scribed skills slot |
| L4 | Load a gear set with empty gear slots, or no bars set | Those slots and bars keep what's there |
| L5 | Keybinds: gear set 1–16, next, previous, toggle; profile 1–20, next, previous, toggle | Each does what it says, within the available profiles. Toggle with nothing to toggle to says so in chat |
| L6 | Load a gear set in combat | It isn't loaded. The bar shows it as queued, and it loads when combat ends. Pressing it again before then cancels |
| L7 | Load a gear set while dead, and at a crafting station | Refused, with the reason in chat |
| L8 | Load a gear set with one item in the bank | The rest loads. The gear set shows "partly loaded", with the missing item named |
| L9 | Swap bars | The swap message shows the gear set and bar names |
| L10 | Hover a gear set on the build bar | Its name and description |
| L11 | Move the build bar and the swap message, `/reloadui` | Positions kept |
| L12 | Load 10 gear sets quickly one after another | No server warning or kick. The last one wins |
| R1 | On restore = "Load its default profile and gear set". Restore an Armory build with a default profile | Switches to that profile and loads its default gear set, after the Armory's own changes |
| R2 | On restore = "Switch to its profiles only". Restore an Armory build | The build bar shows the default profile's gear sets. Nothing is loaded |
| R3 | Restore an Armory build with linked profiles but no default set | The first linked profile is used |
| R4 | Restore an Armory build with no linked profiles | Nothing loads. The build bar shows the "Any build" profiles that are available |
| R5 | "Open BuildManager after a restore" on, then off | The window opens after a restore / doesn't |
| R6 | Restore fails (in combat, on cooldown) | BuildManager does nothing. The loaded Armory build doesn't change |
| Y1 | An "Any build" profile whose skills the loaded Armory build has | Shown in the available profiles |
| Y2 | Restore an Armory build without one of that profile's skills (e.g. a tank skill on a DPS build) | The profile isn't available. In the window it's greyed, with the missing skill named |
| Y3 | Same, a skill on the wrong morph | Hidden, and it names the morph |
| Y4 | Then buy or re-morph the skill by hand (no restore) | The profile becomes available without `/reloadui` |
| Y5 | Not-linked profiles | Never on the build bar or the profile keybinds. Their gear sets load from the window |

## Phase 3: editing gear sets
| # | Do | Expect |
|---|---|---|
| E1 | Drag an item from the backpack onto a gear slot | Slot shows it. Items that don't fit that slot are refused |
| E2 | Drag a skill from the skills window onto a bar slot; drag one off | Slotted / cleared |
| E3 | "Save what I'm wearing", "save my bars" | Matches what's worn and slotted, including poisons and scribed skills |
| E4 | Create and delete a gear set and a profile | Works. Deleting asks first. Deleting a default clears that default |
| E5 | Remove the last gear set that used an item, close the window, `/reloadui` | That item is gone from `items` in the saved file |

## Phase 4: cosmetics, CP and quickslots
| # | Do | Expect |
|---|---|---|
| S1 | Load a gear set with a style | Outfit, title, mount, pet, hat, skin and markings change to the style's |
| S2 | A style with "no outfit" | Outfit removed |
| S3 | The style with a costume item | Costume equipped |
| S4 | A style whose collectibles are already active | Nothing toggled off by mistake |
| S5 | Edit a style used by two gear sets | Both use the change |
| C1 | Save CP on a gear set, change your slotted stars, load the gear set | All 12 slots back as saved |
| C2 | Load a gear set with CP in combat | CP waits with the rest (L6) |
| C3 | An "Any build" profile using a CP star the loaded Armory build hasn't unlocked | Hidden, and the window names the star |
| Q1 | Save quickslots on a gear set, change the wheel, load the gear set | All 8 slots back, items and mementos |
| Q2 | A saved quickslot item you no longer have | That slot is left alone and named in the result |
| X1 | AlphaStyle disabled, `/reloadui` | No errors. Gear sets still load their styles |

## Phase 5: gear widgets
| # | Do | Expect |
|---|---|---|
| W1 | Worn armor below 100 % | Repair icon shows the lowest condition and the repair cost |
| W2 | Open a merchant that repairs | Repaired. Chat says how many items and the cost. Not enough gold says so |
| W3 | Use a weapon until its charge drops, with soul gems in the backpack | Recharged automatically, with one chat line |
| W4 | Charge and poison icons | Show charge % and poison count for both bars. Hidden on @g0thiCiCecReaM by default (imported setting) |
| W5 | Backpack and bank | Gear-set items have a mark. Their tooltip has "Part of: <profile> / <gear set>" for every gear set that uses them |
| W6 | Crafting station deconstruction list | Gear-set items marked there too |

## Phase 6: bank and house storage
| # | Do | Expect |
|---|---|---|
| K1 | Open the bank | The BuildManager panel shows: the deposit button naming the loaded Armory build, and the withdraw dropdown on the current profile |
| K2 | Carry gear from another Armory build's profiles, some gear with no gear set, and wear a set. Deposit | Only the other Armory builds' gear goes in. Worn items, items in no gear set, and items the loaded Armory build's profiles (or available "Any build" profiles) also use stay. Chat gives the count |
| K3 | Carry a stolen item that's in a gear set. Deposit | It stays, and the chat line says why |
| K4 | Fill the bank to 2 free slots, deposit 5 items | 2 go in, then "3 left (bank full)". No error |
| K5 | Withdraw a profile with gear in the bank | Every item of every gear set in that profile comes out. Items already carried are skipped |
| K6 | Withdraw with a nearly full backpack | Stops when full, and says how many were left |
| K7 | Open a house storage chest and coffer | Same panel. Deposit and withdraw work on that container |
| K8 | Auto-deposit at bank on, open the bank | Deposits without a click. Off: nothing moves until you click |
| K9 | Loaded Armory build is "Unknown" | Deposit is disabled, with the reason on hover. Withdraw works |
| K10 | Guild bank | No panel |

## Phase 7: new features
| # | Do | Expect |
|---|---|---|
| N1 | Reconstruct or transmute an item a gear set uses, then load the gear set | The matching copy is equipped. You're offered to update the gear set to it |
| N2 | An item a gear set uses is in the bank or a house chest | The gear set's tooltip and the load result say where |
| N3 | Export a gear set, paste the string into chat | One line, under the chat limit |
| N4 | Paste the string back in on another character | A new gear set is created. Gear is matched by item; missing gear is listed |
| N5 | Paste a broken string | Refused with a clear message, no error |

### After removal (final switch-over)
| # | Do | Expect |
|---|---|---|
| Z1 | AlphaGear and AlphaStyle moved out of `AddOns`, log in on each account | Neither appears in the add-on list. No errors |
| Z2 | Restore an Armory build, load gear sets, cosmetics, CP and quickslots on Redharc | Same as phases 2 and 4 |
| Z3 | Settings → BuildManager → Import | Says AlphaGear isn't loaded, so there's nothing to import |
| Z4 | Login and `/reloadui` time | No slower than before. Note what you see |
