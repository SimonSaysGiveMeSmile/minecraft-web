# Minecraft Web — Build Anything With Words

Minecraft Web is an open-source Minecraft clone that runs in the web browser (Three.js + TypeScript), with a word builder that turns a typed description into a structure built block by block, for anyone who wants to play a voxel sandbox game without installing anything.

By **[SimonSaysGiveMeSmile](https://github.com/SimonSaysGiveMeSmile)**

![Minecraft Web start menu in the browser, with Play, Load Game, Setting and Guide buttons over a blurred voxel landscape of grass, water and sand](docs/screenshot.png)

Live demo: **https://minecraft-web-psi.vercel.app**

A browser Minecraft clone (Three.js + TypeScript) with a twist: press **B**,
type a description — *"a giant glass castle"*, *"wooden ship"*, *"rainbow"* —
and watch it get built **block by block, right in front of your eyes**.

## Features

- **Word builder**: describe a structure and it is built in front of you (details below)
- **AI build mode**: descriptions are first sent to a serverless endpoint (`api/build.mjs`) that uses Claude to compile free text into voxel operations; if it is unavailable (for example on a local dev server), the built-in procedural shapes are used instead
- **Survival layer**: health, hearts HUD, fall damage, knockback, death screen and respawn
- **Mobs**: hostile (zombie, skeleton, creeper, spider, enderman) and passive (pig, cow, sheep, chicken)
- **Villages** of generated houses, and a **day/night cycle**
- Inherited from minecraft-threejs: block placing and breaking, infinite procedurally generated terrain and trees, save / load, sound effects and music, adjustable render distance and field of view, desktop and mobile (touch joystick) controls

## The Word Builder

- **B** opens the build prompt while playing
- Understands ~20 shapes: house, castle, tower, pyramid, tree, bridge, ship,
  wall, sphere, cube, arch, statue, heart, star, smiley, rainbow, pillar,
  fountain, igloo, snowman — plus synonyms
- Modifiers: materials (*stone, wooden, glass, diamond, quartz, sand, …*)
  and sizes (*tiny, small, big, giant, massive*)
- Anything it doesn't recognize gets spelled out as **giant block letters**,
  so every description builds *something*
- Structures face you, sit on the terrain, and animate in over ~4 seconds

## Controls

| Key | Action |
| --- | --- |
| WASD / Space / Shift | move / jump / sneak |
| Left / Right click | destroy / place block |
| **B** | **build anything from words** |
| Q | toggle flying |
| E | menu |
| F | fullscreen |

## Getting started

```bash
npm install
npm run dev     # local dev server
npm run build   # production build to dist/
npm run preview # preview the build on port 8080
npm run lint    # type-check (tsc --noEmit)
```

AI build mode needs the serverless function in `api/build.mjs` (deployed on Vercel) with `ANTHROPIC_API_KEY` set; optional `ANTHROPIC_BASE_URL`, `BUILD_MODEL` (default `claude-sonnet-4-6`) and `MAX_BUILDS_PER_DAY` (default 300). Without it the word builder uses its procedural shapes.

## How it works / Tech stack

- **Three.js** (WebGL) rendering, **TypeScript**, **Vite**
- Terrain generation runs in a web worker (`src/terrain/worker`)
- The word builder (`src/builder/`) turns a description into voxels: `shapes.ts` holds the procedural shapes, `font.ts` the block-letter fallback, `ai.ts` calls `/api/build` and runs the returned ops through the same canvas so AI builds animate the same way

## Project structure

```
api/build.mjs     # serverless endpoint: description -> voxel ops via Claude
src/
  main.ts         # wires up core, terrain, player, survival, mobs, villages
  builder/        # word builder (shapes, block-letter font, AI client)
  terrain/        # world generation, meshing, workers
  player/ control/ ui/ audio/
  survival/ mobs/ world/ (day/night, villages)
```

## License

MIT, see [LICENSE](LICENSE) (includes the original minecraft-threejs copyright).

## Credits

The word builder (`src/builder/`) and this build are by
**[SimonSaysGiveMeSmile](https://github.com/SimonSaysGiveMeSmile)**.

Built on the excellent MIT-licensed
[minecraft-threejs](https://github.com/Vyse12138/minecraft-threejs) by
Yulei Zhu (Vyse12138), whose original copyright is retained in `LICENSE` per
the MIT terms.
