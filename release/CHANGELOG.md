# Changelog

## 1.1.21

`MCWIND_PROVIDER_VERSION` **12200**, was 11900.

Seven new callable symbols and nothing removed, so a 1.1.20 pack compiles unchanged unless it calls `mcw_frost*`. That family was **WIP** and has been replaced whole; it still is WIP.

**Requires PlunderEngine `0.1.21`.** Sixteen jars this time: four Minecraft versions, each for Fabric and for NeoForge. The names say which: `+mc26.2`, `+mc26.1.2`, `+mc1.21.11` or `+mc1.21.1`, and `-neoforge-` for NeoForge. Take the pair that matches your game and your loader. All sixteen carry the same shader header.

-   **NeoForge.** Every Fabric  version gets a NeoForge build, with the same features.
-   **Minecraft 1.21.1.** Version of the game has no tinted leaf particle, so WindLink brings its own and every species sheds leaves, as it does on the newer versions.
-   **No crash at startup beside particle_core.**
-   **Nether portals move air.** An overworld portal  sucks air in and a Nether portal breathes it out. `mcw_portalPush` gives a pack the same push, and `mcw_grassPush` already adds it.
-   **What a portal swallows comes back out burning.** Grass, seeds, straw and leaves drawn into an overworld portal leave the Nether side, catch fire, glow and  smoke.
-   **A creative flying player wake stops having infinite vertical reach** 
-   **The wave distance is a slider,** on a new Performance tab, with the shadow pass on its own. It was a pack `#define` before.`mcw_waveFade` reads it and `mcw_waveFadeShadow` is the shadow half.
-   **Shorelines interpolate smoothly.** `mcw_readWater` returns one value per block, so foam built on its `open` stepped at every block edge. **`mcw_readWaterSmooth`** reads the same channel filtered between blocks and returns `open` and `surfaceY` only, so a shore ramp runs continuously out from the waterline. Its `known` means water is near, so foam reaches the bank. Reported by **JoshTheB**.
-   **`mcwind.fieldlut`**, off by default. Foliage reads a wind field the mod bakes once per block instead of working it out per vertex: one texture read where a grass vertex spent twenty-eight noise evaluations, with the gust updating in steps.
-   **Frost is lip and plaster now.** The white strip across the top of a snowy block's side, and texels turning white in a fixed order as it builds. Still WIP.
-   **Shared wind grid**, on the wind tab and off by default. Blown leaves and dust read one coarse grid, 147 field samples a tick however many are flying, instead of one sample each.

## 1.1.20

`MCWIND_PROVIDER_VERSION` **11900**

Fourteen new callable symbols, none removed: a 1.1.19 pack compiles unchanged. The `mcw_frost*` family ships too but is **WIP** - names and behavior are both still moving, so do not build on it.

**Requires PlunderEngine `0.1.20`.** Built three times, and the jar names say which: `+mc26.2`, `+mc26.1.2`, `+mc1.21.11`. Take the pair that matches your game. The two ports carry everything below except the Particle Rain integration.

-   **Particle Snow.** Flakes arrive from upwind instead of falling out of the sky, spindrift tears off trees, roofs and the ground crust, and boots kick snow. Vanilla or Particle are options in mod menu.
-   **Snow on a leaf moves with the leaf**, over `mcw_readCanopy`.
-   **Leaves float, gather at shorelines, and float on water.** `mcw_readFloater` publishes where floating debris is and how long it has been there, so a pack can sync the floatation with it's waves.
-   **A sealed room can tell it's sealed.** `mcw_readVent` publishes the interior draft (WIP).
-   **The ground under you sets the wind.** A snowy peak is not a sheltered valley.

-   **`mcw_draftDown`** carries the vertical half of the draft, for flier downwash.
-   **Gust shape is adjustable:** `MCW_GUST_STREAK`, `_WARP`, `_MIN`, `_MAX`. The defaults are the old shape.
-   **The Nether has an experimental wind pattern**. Off by default.
-   **Physics Mod, Grassier Grass an Fancy World Animations wind unification**, each with a toggle on the Mods screen. FWA's lanterns swing through the `SwingDrivers` hook contributed as a PR for it.
-   **Serene Seasons owns the season when installed**, calendar and foliage color both; `mcw_seasonOwner` says who is deciding. `mcw_dayTicks` and `mcw_dayLength` keep the wind in phase when a season mod varies the day.
-   **`/windlink heading`** turns the weather by hand. **Lily pads turn with the wind.**


- **Peaks blow harder** than a valley.
## 1.1.19

`MCWIND_PROVIDER_VERSION` **11500**, was 11400.

One new symbol: `mcw_occRegion`.

**WindLink still requires PlunderEngine `0.1.18`.** Nothing it calls moved the engine changed underneath it.

Both changes are engine-side - the occupancy producer and the header, both ship in `plunderengine`.

-   **The occupancy window stops being a constant that the header and the atlas each hardcode.** `mcw_occRegion` publishes its width once a frame and the header reads it, so the volume can be resized while the game runs and every voxel read still lands in the right tile. A pack that never touches it sees the shipped 96 exactly as before, and `mcw_readVoxel` outside the window answers unknown as it always did. `/plunderengine occupancy window <blocks>` moves it, 16 to 384, snapped to whole chunks. **It does not save on restart.**
-   **`mcw_readAir` answers `known = false` in the Nether, instead of answering "sealed".** 
-   **So `mcw_caveCalm` stops holding Nether foliage at its minimum.**

## 1.1.18

`MCWIND_PROVIDER_VERSION` **11400**, was 11300.

Three new symbols: `mcw_pendulum`, `mcw_pendulumRead` and `MCW_PENDULUM`.

**WindLink now requires PlunderEngine `0.1.18`.**

-   **Lanterns keep swinging after the wind drops.** WindLink integrates a bank of oscillators per patch of air and publishes it as `mcw_pendulum`; the shader reads the two that bracket the chain. Gate on `MCW_PENDULUM`. A pack that does not read it still gets the swing, without the coasting.
-   **The swing is solved instead of sampled.** `mcw_pendantResponse` evaluates the damped oscillator in closed form. It is smooth by construction, and it costs about a third of the tap loop it replaced.
-   **Chain length reaches the motion now.** A long chain swings slower than a short one and the two drift out of step, because the period follows the square root of the strand instead of the drive's own rate.
-   **`MCW_PENDANT_DAMP` is a damping ratio, was a tap-weighting exponent.** Default `0.85` to `0.20`. The number is not comparable across this release: `0.85` as a ratio is nearly critically damped.
-   **`MCW_PENDANT_MODES`, default `6`.** How many wind frequencies the swing answers, 0.4 to 12 rad/s. The only pendant define that costs frames per vertex.
-   **`MCW_PENDANT_RADIUS` default `0.35` to `0.75`.** The closed form travels further, and at `0.35` a twenty block chain sat pinned against the bound 57% of the time.
-   **`MCW_PENDANT_FRONT`, `MCW_PENDANT_MEMORY` and `MCW_PENDANT_TAPS` are legacy.** Still defined, read only under `MCW_PENDANT_LEGACY_DRIVE`, which selects the whole 1.1.17 body.

## 1.1.17

`MCWIND_PROVIDER_VERSION` **11300**, unchanged from 1.1.16.

No new symbols.

**WindLink now requires PlunderEngine `0.1.17`.** 

-   **`mcw_hasOccupancy()` now answers for your pack, not for the mod.** It is gated on `MCW_OCCUPANCY` and returns `false` when you never enabled the channel.
-   **`MCW_PENDANT_RADIUS` bounds a lantern's swing in BLOCKS.** Default `0.35`, measured at the bottom of the strand, and multiplied by `mcw_dialPendantRadius` so a player can scale it without editing your pack. 
-   **Hanging signs swing with no need for pack support.**
-   **Full grown wheat sheds husk, loose grain and broken straw.** Each with it's own weight.
-   **Blown debris fades out instead of just disappearing.**
-   **Blade and chaff colors follow a resource pack change without a restart.**

## 1.1.16

`MCWIND_PROVIDER_VERSION` **11300**, was 11200 in 1.1.15.

Minor bump. Every changed body is behind a define that ships off, and the new symbols need none. Hanging lanterns, cave wind calmed down, flicker fixes on vine.

-   **Hanging lanterns and chains swing, as one object.** `mcw_pendantSwing(worldPos, blockCenter)`Needs `mcwind.occupancy`.
-   **`mcw_pendantLight(blockCenter)` moves the glow with the lamp.** Not in ref pack as there is no lighting in it.
-   **`mcw_pendantHang(blockCenter, below, strand)` if you already know your own anchor**, plus `mcw_pendantHold` and `mcw_pendantDrive` if you want the parts. Dials are `MCW_PENDANT_FRONT`, `_SWAY`, `_IDLE`, `_HANG`, `_PERIOD`, `_DAMP`, `_MEMORY` and `_TAPS`; `_TAPS` is the only one that costs frames and it costs them per vertex.
-   **Wind stops at the cave mouth.** `mcw_caveCalm(blockCenter)` off a new AIR byte on `mcw_occupancy`: a second connectivity fill blocked by anything that stops motion so glass seals wind while daylight still reads outdoors. Applied inside every response, so no call-site changes. `MCW_CAVE_CALM` defaults to `0.0`; needs `mcwind.occupancy`.
-   **`mcw_readAir(worldPos, cameraPos)`** for the raw data: `sky` is air-connected, `depth` is 0..127 blocks of air from daylight. Its own struct, so `mcw_Voxel` is byte-identical and no positional constructor breaks.
-   **Vines answer a gust arriving.** `mcw_gustRise` is the leading-edge term `mcw_grassPush` already used; the hanging swing was reading a smoothed gust that no front ever showed on. `MCW_VINE_GUST` and `MCW_VINE_SURGE`, both default `0.0`.
-   **Banners now wave.** They blow in the wind and flex. Cloth has five hinged bands, on by default all mod-side. Four new dials in foliage settings.
-   **`mcw_occupancy` is RG8, was R8.** Only matters if you declare the sampler yourself; `.r` is the same byte it always was.
-   **The one behavior change: `mcw_vineSwing`'s amplitude curve.** Adjust the curve to become more adapted to the wind.

## 1.1.15

`MCWIND_PROVIDER_VERSION` **11200**, was 11100 in 0.1.14.

Minor bump. Symbols added, nothing you already call behaves differently.

-   **`mcw_windAtFast` for raymarched fog.** A four argument form resolves the ground and flow reads once per ray. Sample the wind once per ray and march your own noise per step.
-   **The Jacobian stopped differencing step functions.** Ground, wall and flow now read once through a new five argument `mcw_windAt` . Roughly a quarter of the texture reads. Reported from outside by **Koteinik**, thanks G.
-   **The curl is analytic.** Built from the noise's gradients rather than differenced, so a quarter of the hashes and exactly divergence free instead of nearly.
-   **Vines got eighteen dials and a fix.** Hanging plants are anchored at the ceiling. Upright vines now compute the inverse. Dial everything to your liking.
-   **Strands feature got cut from WindLink** see mods like Grassier Grass for a comparable and arguably significantly better feature.

## 0.1.14

`MCWIND_PROVIDER_VERSION` **11100**, was 11000 in 0.1.13-beta.

STABLE

-   **BREAKING, and the only one: `mcw_Advect.weight` is now `mcw_Advect.weightA`.** Rename the field, you are done. The `A` means it is the weight of sample `a`, so `a` goes second: `mix(noise(adv.b), noise(adv.a), adv.weightA)`. Putting `a` first compiles and looks more natural, and makes the fog lurch twice a cycle.
-   **The header no longer says `v0.1 UNSTABLE`.** Names are fixed from here. Anything that changes what an existing symbol does will arrive as an opt-in define.
-   **Occupancy reads can be bounds-checked.** `mcw_readVoxel(worldPos, cameraPosition)` returns `known = false` outside the window instead of another column's data wearing a straight face. Same for `mcw_readLightCell`, plus `mcw_trustOccupancy` to fade at the edge.
-   **`mcw_windAt` returns a real Y.** Orographic lift off the terrain: wind climbs a windward face, sinks on the lee, fades with height. This shipped in 0.1.13 and the docs said it had not.
-   **3D curl, opt-in.** `MCW_VOL_CURL`, default 0, so nothing moves unless you ask. It is for packs that carry density across frames; it is a no-op through a stateless flowmap.
-   **`mcw_rainLean(worldPos, topWeight)`.** Falling rain tilted into the same wind the grass bends to. Snow returns zero on purpose shearing it just slides the sprite.
-   **There is a worked example of `mcw_rainLean` in the jar.** The bundled reference pack gained a `gbuffers_weather` program that calls it unzip the jar and look under `assets/plunderengine/reference-pack/shaders/`.
