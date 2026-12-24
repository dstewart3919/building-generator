# Building generator

Low-poly buildings and infrastructure with high-detail parallax textures, made in the browser and exported for games and 3D scenes. three.js r160, no build step.

**Live:** https://dstewart3919.github.io/building-generator/

To run it locally, serve this folder (for example `python3 -m http.server`) and open the address it prints. Opening `index.html` straight from disk does not work, because browsers block modules and workers there.

## What it makes
- **City:** skyscrapers, office blocks, apartments, shop rows, open parking garages with ramps and parked cars, hospitals, supermarkets, stadiums, building sites, and a city block that puts several on a street grid. Also hotels, movie theaters, schools, libraries, art museums, fire and police stations, banks, diners, drive-throughs, malls, motels, domed arenas, twin towers.
- **Homes and farms:** houses, barns with silos, grain elevators, windmills. Also log cabins, cottages, villas, mansions, row houses, mobile homes, stilt houses, igloos, greenhouses, stables, windpumps, hay barns, beach huts.
- **Industry:** warehouses and factories, gas stations, refineries, container yards, hangars, storage tanks. Also brick factories, sawmills, breweries, cement plants, steelworks, coal mines, pumpjacks, offshore rigs, data centers, water works.
- **Power:** nuclear, coal and gas power plants, hydro dams, solar farms, wind turbines, substations, transmission towers with hanging wires, utility poles. Also biogas plants, battery storage, solar towers, gas holders.
- **Transport:** bridges, control towers, train stations, airport terminals, bus stations, metro entrances, signal boxes, toll plazas, piers, viaducts, rocket launch pads.
- **Landmarks:** water towers with your own lettering, lighthouses, radio masts, churches, city halls, castles, billboards, pyramids, Greek temples, pagodas, obelisks, triumphal arches, clock towers, mosques, TV towers, observatories, radio telescopes, Ferris wheels, circus tents.

## How it works
- **Real sizes:** every texture is laid out in metres. A facade tile is a whole number of bays and floors, and walls snap to whole bays, so a window is never cut at a corner.
- **Maps:** albedo, normal, 16-bit height, occlusion, roughness, metallic, specular with gloss, and glow. Relief depth is a real distance.
- **Light:** a coarse grid around the model is traced in a worker to find how much sky each side sees and how much light bounces off walls and ground (`giworker.js`).
- **Memory:** textures are sized to what the screen can show and packed to BC or ETC2 in the workers (`texpack.js`). The cache is capped lower on phones.
- **Real depth:** walls are swapped for geometry built from the height map (`core/relief.js`) in a worker (`reliefworker.js`), in chunks with four levels of detail picked by distance. When the finest level of a whole building would go over the triangle budget (450k on desktop, 160k on phones), far stretches only get the coarser levels.
- **Max detail:** the button at the top overrides the quality settings (`FULL` in `main.js`) and puts them back when it is switched off. If memory runs short, texture sizes are halved. Phones start with it off on each visit.
- **100 types** in six groups (City 24, Homes and farms 17, Industry 16, Power 13, Transport 11, Landmarks 19). The older 38 are in `buildings.js`, `infra.js` and `more.js`; the newer 62 in `city2.js`, `homes2.js`, `industry2.js`, `transport.js` and `landmarks2.js`, built from the shared pieces in `kit.js`. The order is set in `modes.js`, icons for the newer ones are in `js/icons.js`, and the picker has a searchable list of all of them.
- **Force parallax:** the other button at the top. Runs at every distance, and deepens joints, boards and stones around the local wall face (up to four times when small on screen); window recesses keep their real depth. `hAmp`/`deeper` in `shader.js`. It can be switched on or off without leaving Max detail.
- **Smooth while moving:** if frames run slow, the scene is drawn with fewer pixels while the camera moves (`setPace` in `main.js`, `scale` in `taa.js`) and at full sharpness again at rest. The parallax march takes only as many steps as the shift has pixels (`march`).
- **Small parts:** railings, ladders, door handles, sills, gutters, lamps, louvre blades and rounded edges near the camera (`core/fittings.js`), worked out from the same lists the textures are painted from. They are in the `_detailed.glb` export too.
- **Painting on the graphics card:** `glsl.js` reads the painting code and writes a shader from it, `gpuworker.js` runs it. If the card is busy, slow or cannot do a surface, the workers paint it instead; both give the same picture. `?gpu=off` turns it off, `?gpu=on` forces it on without a graphics card. After changing `lib.js`, `texworker.js` or `closeup.js`, run `npm i acorn && node tools/build-gpu.mjs`. `tools/gpucheck.html` compares the two.
- **Ready-made textures:** `starters/` holds the first textures of ten buildings at their default settings, made with `tools/starters.js`. Make them again after changing the painting code or a default.
- **Smoothness:** painting, joining and packing run in a worker of their own (`paintboss.js`, `paintcore.js`), with the page as fallback where workers cannot be nested. `textures.js` puts finished pictures on the graphics card a few milliseconds a frame. Picking uses a box tree (`core/bvh.js`). Texture sizes are fitted into the memory allowed and only given up when something nearer needs the room; only as many close-ups are asked for as are kept.
- **Loading order:** every texture job goes through one queue (`paintcore.js`): a rough look first, then close-ups of what is on screen, then larger sizes. Sizes and close-ups are picked for where the camera is heading. Finished textures up to 2048 are kept in the browser (`store.js`, 300 MB on desktop, 90 MB on phones). Raise `VERSION` in `store.js` whenever a material changes, or returning visitors see the old one.
- **Surroundings:** nearby buildings, each one mesh and one small texture set (`far.js`, `core/atlas.js`), repeated around the model and mirrored in its windows.
- **Close up:** each surface in view gets two nested patches painted finer than the tile, a wide one and one down to about 0.15 mm a pixel, a quick pass first and the full one after. `closeup.js` holds a finish for every material (sand in mortar, chipped bricks, bug holes, peeling paint, granules, rust, grass blades), all with real relief. Heights in a patch are half floats, so the parallax and its shadows resolve a fraction of a millimetre. Double-tap a surface to fly to it, and again to go closer.
- **Destroy:** blast, cannonball, topple, demolish and earthquake. The model is cut into pieces joined by bonds that break under load; everything runs in a worker, with dust, chips, falling glass, fire, scorch marks, bent rebar, a draining dam, sound, slow motion and rebuild.
- **Viewer:** parallax occlusion mapping with relief self-shadows, rooms behind the glass (interior mapping), sky reflections, five times of day, rain, temporal anti-aliasing. It draws only when something changes.
- **Textures panel:** change the relief, colour, brightness and roughness of any material, or swap it for one of the 115 from Parallax Texture Generator.
- **Export:** a zip with a GLB (three LODs, `UCX_` collision hulls, spinning rotor clip for turbines), full texture sets, GLSL, a three.js helper that turns the parallax on (`shaders/parallax_three.js`), and `manifest.json` with each tile's size and relief depth. Each finish also comes as a seamless 90 cm close-up tile with its own height and cone maps, which the three.js helper blends in near the camera; a one-material version and a one-material far level come along, and a real-depth GLB, a KTX2 copy and a pre-cut breakable GLB are options. `_cone.png` maps and `parallaxCone` in the GLSL give the faster parallax.

## Files
- `js/core/`: pure JS, no three.js. `mesh.js` (mesh builder), `style.js` (facade recipes and palettes), `buildings.js`, `infra.js` and `more.js` (one generator per type), `break.js` (cutting and collapse physics), `modes.js` (the list), `glb.js` (GLB and PNG writers).
- `js/texworker.js`: the building materials, run in Web Workers.
- `js/destroy.js`, `js/breakworker.js`: the destroy tools, dust and sound, and the worker that runs the physics.
- `js/shader.js`, `js/textures.js`, `js/export.js`, `js/main.js`: surface shader and sky, texture cache, export, viewer and panels.
- `vendor/`: `lib.js` from parallax-texture-generator, `rng.js` and `zip.js` from dynamic-plants, `taa.js` and `fx.js` from rock-smasher, and the Basis Universal encoder (Apache 2.0, see `vendor/basis/NOTICE.md`) for the KTX2 copy.

To add a type, write a `build(mesh, settings, seed)` function and add an entry with its sliders to `buildings.js`, `infra.js` or `more.js`, then list its id in `modes.js`.
