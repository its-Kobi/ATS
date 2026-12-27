# ATS — Absolute Thumbnail Studio

A browser-based Minecraft thumbnail maker. Pose blocky NPCs, shape a small voxel world, and frame a clean shot — all in a single HTML file with no build step.

**Live:** https://its-kobi.github.io/ATS/

## Features

- **Voxel world** — flat or hilly terrain with grass, dirt, stone, water and custom blocks
- **NPCs** — Minecraft-style player models with skins, slim/classic arms, poses, gear and imported glTF hats/models
- **Camera** — orbit, pan, distance/height controls, camera presets
- **Rendering** — multiple passes and shader packs, PNG export
- **Projects** — `.ats` / `.json` save and open, plus autosave in the browser (IndexedDB)
- **Undo/redo** — up to 60 steps, `Ctrl+Z` / `Ctrl+Y` (or `Ctrl+Shift+Z`)

## Run locally

Open `index.html` in a modern browser (Chrome, Edge, Firefox). Three.js and JSZip are loaded from a CDN, so an internet connection is needed on first load.

## Notes

- Everything runs client-side; projects are stored only in your browser unless you export them.
- Skins must be 64×64 or 64×32 PNG files.
- Imported models should be exported from Blockbench as glTF.
