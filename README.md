# ATS — Absolute Thumbnail Studio

A browser-based Minecraft thumbnail maker. Pose blocky NPCs, shape an endless voxel world, and frame a clean shot — all in a single HTML file with no build step.

**Live:** https://its-kobi.github.io/ATS/

## Features

- **Texture packs** — real Minecraft textures are bundled and load automatically; no `client.jar` needed. 967 placeable blocks with their real shapes — full cubes, slabs, stairs, fences, gates, walls, panes, doors, trapdoors, beds, signs, shelves, torches, candles, lanterns, chains, rods, campfires, buttons, flowers/crops and fluids — plus 54 animated textures (water, lava, fire, portal, sculk, command blocks, lanterns, …) that actually play. Import `client.jar` for the full block/item set, or drop resource packs on top
- **Splash screen** — solid dark editor palette with a Continue button, recent projects, and Flat world / Terrain quick-start cards
- **Voxel world** — essentially unlimited: terrain is generated on demand around the camera in 16×16 chunks and streamed as you move. Only visible faces are meshed (neighbours hidden, ambient occlusion), and Three.js frustum culling plus chunk unloading keeps only what you can see on the GPU. Flat or hilly generator, or build from scratch
- **Import a Minecraft world** — *World → Import world (.zip)* takes a Java Edition save (the folder with `level.dat` and `region/*.mca`, zipped) and loads the 5×5 chunks around your spawn, keeping the visible shell of each column (top layers plus everything down to the neighbouring terrain). Vanilla block names are mapped onto the studio's blocks; works offline with any 1.13+ world (1.18+ section format and the older packed format). Only the spawn area is read — the rest of the map stays in the zip
- **NPCs** — Minecraft-style player models with skins, slim/classic arms, poses, gear and imported glTF hats/models
- **Camera** — orbit, pan, distance/height controls, camera presets
- **Rendering** — multiple passes and shader packs, PNG export
- **Projects** — `.ats` / `.json` save and open, plus autosave in the browser (IndexedDB)
- **Undo/redo** — up to 60 steps, `Ctrl+Z` / `Ctrl+Y` (or `Ctrl+Shift+Z`)

## Run locally

Open `index.html` in a modern browser (Chrome, Edge, Firefox). Three.js and JSZip are loaded from a CDN, so an internet connection is needed on first load.

## Bundled textures

`packs/texture-pack-classique-26.4-and-below.zip` — "Classic Texture Pack for Minecraft 26.4 and all versions below (Textures only)" by truyty, as provided in `pack.mcmeta`. It supplies real block, item and player-skin textures out of the box: the block catalogue (967 blocks, 1,087 textures including all animated strips), 836 item textures and the classic player skins (wide/slim). Importing a `client.jar` replaces it with the jar's block set.

Startup only downloads `packs/core.zip` (about 637 KB: every block texture and animation metadata, chest normal, elytra and the player skins), so the editor is ready quickly. The full 3 MB pack is then fetched in the background just for the 836 item textures. Both are cached in Cache Storage (`ats-packs-v2`), so repeat visits load the editor from disk with no pack download. Resource packs you add are layered on top of the bundled one.

## Notes

- Projects save the world generator + seed and only your edits, so a saved `.ats` of a terrain world is tiny.
- World import reads NBT in the browser (zlib/gzip via `DecompressionStream`; LZ4 chunks, if any, are skipped with a message). Pre-1.13 saves with old numeric block IDs are not supported.
- Everything runs client-side; projects are stored only in your browser unless you export them.
- Skins must be 64×64 or 64×32 PNG files.
- Imported models should be exported from Blockbench as glTF.
