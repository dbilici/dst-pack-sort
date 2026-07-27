# Pack & Sort — Steam Workshop Copy

This file contains ready-to-paste copy and the release checklist for `v0.8.9`.
It is not loaded by the mod.

## Title

Pack & Sort

## Short description

Expanded inventory, dedicated equipment slots, deterministic sorting, manual
slot locks, bag sorting, and Quick Stack — with server-authoritative item
movement.

## Workshop description

[h1]Pack & Sort[/h1]

Pack & Sort expands and organizes the Don't Starve Together inventory
without moving item authority away from the server.

[h2]Features[/h2]

[list]
[*]Optional 24-slot main inventory with per-player scaled vanilla single-row or compact 2 x 12 HUD layout
[*]Separate optional Bag, Armor, and Accessory equipment slots
[*]Deterministic category sorting with optional stack merging
[*]Craftable-item categories derived from DST's native crafting filters
[*]In-game category order panel with persistent per-player preferences
[*]Default, Combat, Building, Survivor, and best-effort Anti Drop presets
[*]Per-player option for F7 to sort the equipped bag together with the inventory
[*]Independent sorting for the equipped bag, even while its UI is closed
[*]Persistent manual slot locks for items you want to keep in place
[*]Quick Stack into compatible stacks already present in the equipped bag
[*]Configurable hotkeys plus client-local inventory HUD layout and scale
[*]Server-side cooldowns, transaction guards, and item recovery
[/list]

[h2]Default controls[/h2]

[table]
[tr][th]Input[/th][th]Action[/th][/tr]
[tr][td]F7[/td][td]Sort the main inventory; optionally also sort the equipped bag[/td][/tr]
[tr][td]F8[/td][td]Open the category order panel[/td][/tr]
[tr][td]Hover a main slot + L[/td][td]Toggle that slot's sort lock[/td][/tr]
[/table]

All hotkeys can be changed in the mod configuration. Conflicting inventory
hotkeys are detected and the secondary action is disabled instead of running
two operations at once. Quick Stack and a separate bag-only sort key remain
configurable, but the default setup only uses F7 and F8.

[h2]Main configuration[/h2]

[table]
[tr][th]Setting[/th][th]Choices[/th][th]Default[/th][/tr]
[tr][td]Inventory Size[/td][td]Vanilla 15 / Expanded 24[/td][td]Expanded 24[/td][/tr]
[tr][td]Bag / Armor / Accessory slots[/td][td]Each enabled separately[/td][td]Enabled[/td][/tr]
[tr][td]Sort Mode[/td][td]Compact Only / Category Sort[/td][td]Category Sort[/td][/tr]
[tr][td]Merge Stacks on Sort[/td][td]Disabled / Enabled[/td][td]Enabled[/td][/tr]
[tr][td]Equipped Bag Sort[/td][td]Disabled / Enabled[/td][td]Enabled[/td][/tr]
[tr][td]Quick Stack to Bag[/td][td]Disabled / Enabled[/td][td]Disabled[/td][/tr]
[tr][td]Manual Slot Locks[/td][td]Disabled / Enabled[/td][td]Enabled[/td][/tr]
[tr][td]Debug Mode[/td][td]Off / Log Only / Chat + Log[/td][td]Off[/td][/tr]
[/table]

All action hotkeys are configurable. HUD layout, HUD scale, category order,
preset selection, and Sort Bag Too are managed in game from the F8 panel and
saved per player.

[h2]Quick Stack behavior[/h2]

Quick Stack only fills compatible stacks that already exist in the equipped
bag. It does not introduce a new item type into the bag. Locked source slots
are skipped, and leftovers return to their original main-inventory slot.

[h2]Multiplayer[/h2]

This is an all-clients mod: the server and every joining player must install and
enable the same version. Inventory movement, sorting, locks, and Quick Stack are
validated by the server.

[h2]Validation[/h2]

Current Workshop update target: [b]v0.8.9[/b]. The local Workshop test copy was
exercised in game on 27 July 2026: the slot-lock indicator, Vanilla 15
inventory, 2 x 12 HUD, F8 settings panel, and simplified Mods configuration
screen were checked without observed Lua errors. This update does not change
the server-authoritative sorting or multiplayer protocol core already exercised
by the public v0.8.8 build.

[h2]Compatibility[/h2]

Pack & Sort targets Don't Starve Together API version 10. Existing
v0.2.6+ saves remain compatible. Mods that replace the inventory HUD, change
the base inventory size, or redefine equipment slots may conflict.

[h2]Feedback and bug reports[/h2]

Please include the host and client logs, enabled mod list, world type, and exact
steps needed to reproduce the problem. Run
[code]PACK_SORT_DEBUG()[/code] on the affected runtime and include its three
status lines; it reports the effective protocol, layout, slots, actions, and
hotkeys without changing the world. [b]Chat + Log[/b] broadcasts debug lines
from the host, so prefer [b]Log Only[/b] unless everyone in the test world
expects diagnostic chat.

Source and issue tracker:
https://github.com/dbilici/dst-pack-sort

## Change notes

[h1]v0.8.9[/h1]

[list]
[*]Redesigned the F8 sort-settings panel with a cleaner, more compact layout.
[*]Replaced the red slot-lock badge with a small transparent lock icon aligned to the slot's upper-right corner.
[*]Fixed the Vanilla 15 inventory background when optional equipment slots are enabled.
[*]Hidden inactive HUD layout and scale controls from F8 while Vanilla 15 is active.
[*]Removed redundant HUD and category-priority options from the Mods configuration screen.
[*]Kept HUD layout and scale in F8 and migrated existing client preferences to a dedicated local save.
[*]Standardized the in-game author credit as k0za1ak.
[/list]

Validated with an in-game local Workshop test copy on 27 July 2026. Upload the
clean v0.8.9 package to the existing Workshop item, then verify the downloaded
subscribed copy before tagging the release.

## Workshop visibility policy

Pack & Sort is already Public. Update the existing Workshop item without
changing its visibility; do not delete or recreate it. Keep the checksum-backed
v0.8.9 package available for rollback.

## Preview and screenshot plan

Use a square preview image that remains legible at thumbnail size. Recommended
screenshot order:

1. Compact 24-slot inventory plus the three dedicated equipment slots.
2. The clean Sort It Your Way promotional image from `_workshop_assets`.
3. Before/after main-inventory category sort.
4. A locked slot with its overlay visible.
5. Equipped bag before/after bag sort.
6. Quick Stack before/after, showing that no new item type enters the bag.

Do not use debug chat or developer overlays in the Workshop screenshots.

## Pre-publish checklist

- [x] Subscribe/upload account owns the Workshop item.
- [x] Mod folder contains no save data, logs, `.DS_Store`, or development cache.
- [x] `modinfo.lua` reports `0.8.9`, author `k0za1ak`, and API version 10.
- [x] Preview image and screenshots match the current expanded inventory layouts.
- [x] Workshop description and v0.8.9 change notes are ready in this file.
- [x] Local in-game checks passed for the lock, HUD, F8 panel, and Mods screen.
- [x] Build and checksum the clean v0.8.9 runtime package.
- [x] Upload v0.8.9 to the existing Public Workshop item.
- [ ] Host smoke test passes after the updated subscribed copy is downloaded.
- [ ] Master and Caves load the refreshed subscribed copy without Lua errors.
- [ ] If another player is available, confirm the subscribed copy joins cleanly.
- [ ] Confirm late join, reconnect and Forest/Caves travel on `v0.8.9`.

## v0.8.9 release checklist

- [x] Update source version references to `0.8.9`.
- [x] Change the `modinfo.lua` author field to `k0za1ak`.
- [x] Add v0.8.9 change notes.
- [x] Build the clean runtime package and checksums.
- [x] Upload to the existing Public item.
- [ ] Download and smoke test the subscribed copy.
- [ ] Confirm no `[Pack & Sort][WARN]` messages or Lua errors after that
  update.
- [x] Tag `v0.8.9` and publish the matching GitHub release.

## RC validation record

- 2026-07-04: Uploaded `v0.5.0-rc1` to Steam Workshop with Friends Only
  visibility. The subscribed Workshop copy loaded and passed the host smoke test
  without observed errors.
- 2026-07-05: Three players completed late-join, reconnect, death/revive, bag
  operations, and Forest/Caves tests without observed problems or replication
  warnings. GitHub issue #3 is complete.
- 2026-07-20: Uploaded and subscribed to a `v0.8.7` copy; the owner confirmed
  the host smoke test.
- 2026-07-23: Existing Master and Caves logs were reviewed. That downloaded
  `v0.8.7` copy loaded without Pack & Sort warnings or Lua errors, but a file
  comparison showed it lacks the final drag/drop reliability changes on
  `main`. Re-upload and all refreshed-copy checks remain required.
- 2026-07-27: Published `v0.8.9` to the existing Public Workshop item and
  published the matching GitHub release after the lock, HUD layouts, F8 panel,
  and simplified Mods configuration screen passed local in-game validation.
