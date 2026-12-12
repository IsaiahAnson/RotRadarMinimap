# Rot Radar Minimap

Rot Radar Minimap is a UE4SS Lua mod for Grain Rot (UE 5.7) by Mentalize. It draws a live, toggleable minimap
of the generated dungeon, turned so the spawn elevator's opening faces up, with the player and teammates on
it. It works as host or joining client and is purely visual. `README.md` is the promise to users; the
comments in `Mods/MiniMap/Scripts/main.lua` record the calibration and the crashes already found.

## Parts

- `Mods/MiniMap/Scripts/main.lua`: the whole mod. Colours, sizes and feature flags are at the top.
- `Mods/MiniMap/enabled.txt` loads the mod. `UE4SS_Signatures/`: four UE 5.7 AOB signatures (UE4SS #1228).
- `tools/make_downloads_card.py` and `.github/workflows/downloads-card.yml`: the README downloads card.

## Commands

- Draw the card offline: `python tools/make_downloads_card.py --out card.svg --downloads 1234 --version 1.0.0`
- There are no tests. A change is checked in game, as host and as a client; F8 and F9 dump to the UE4SS log.

## Rules for every change

1. **Host or client, from replicated data.** The map is built from the dungeon generator's replicated data,
   so a joining client gets the real layout. Don't add a source that only exists on the host.
2. **Visual and local.** No game file changes, no game value is written, and friends don't need the mod.
3. **The folder stays `Mods/MiniMap`.** Installs and the README use that path.
4. **Per-run state keys on the run seed** (`CurrentSeed.Seed`), never on actor addresses. The dungeon actor is
   reused between runs.
5. **Never drop a live widget on `ClientRestart`.** It fires during normal play; only an invalid widget goes.
6. **Known crash shapes stay out.** No `LoopAsync` or `ExecuteWithDelay` timers, no `IsInputKeyDown` or other
   key-state APIs (keys use `RegisterKeyBind`), structs passed as tables. Never bulk-read a render target from
   Lua; a per-pixel readback loop crashed the game. Big scans keep their budget (`PREFAB_SCAN_BUDGET`).
7. **Shipped defaults are fixed at load.** `USE_FLOOR_MESHES`, `NAVMESH_FILL`, `FILL_UNMAPPED`, `SHOW_TRAIL`
   and `USE_GAME_MAP` default to `false`, and nothing reassigns the first three after load. No key may bring
   back a preset cycler.
8. **Keys match the README.** M, +/-, Home/End/Delete/Insert, F3, F4, F8 and F9 do what the controls table
   says. A new or changed binding updates the table. F10 is the UE4SS console; don't take it.
9. **Debug probes stay read-only.** F7 and F8 count and log; they never draw, write or read back a texture.

## Working rules

- Never commit to `main`. One topic per branch and pull request.
- Bump the `v.. loaded` log line and the release tag together.
- Hot reload (Ctrl+R) only while idle, never during a level transition.
- Don't edit `UE4SS_Signatures/` in a feature change. No personal values in code, logs or commit text.

## Reviewing a pull request

- Check the change against the rules above first, then look for bugs.
- Say which rule a finding breaks and name the file and line.
- Flag new per-frame work that is not gated or budgeted; the hook runs for every animated character.
- Skip style and naming, and problems that were there before the pull request.
