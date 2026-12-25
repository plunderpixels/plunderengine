# MCWIND Reference

Signatures and defaults. This is the whole reference.

## Setup

1. `shaders/mcwind/mcwind.glsl` - create **empty**, never delete. The provider fills it at pack load.
2. `#include "/mcwind/mcwind.glsl"` wherever you want the functions.
3. Ask for halves in `shaders.properties`.
4. Guard every call site with `#ifdef MCWIND`.
5. Supply absolute world coordinates and `at_midBlock` clamped to +/- 2.0 on block id.

## Directives

In `shaders.properties`. The first ten are **off** until written; the last three are **on**.

| directive | value | effect |
| --- | --- | --- |
| `mcwind.field` | `true` | the foliage responses |
| `mcwind.volume` | `true` | the fog and smoke half. Implies `field` |
| `mcwind.weather` | `true` | the `mcw_wx*` half. Implies nothing |
| `mcwind.occupancy` | `true` | `mcw_readVoxel`, `mcw_readAir`, `mcw_caveCalm`, the pendant family. One texture image unit per program |
| `mcwind.lightcells` | `true` | `mcw_readLightCell`. One texture image unit per program |
| `mcwind.hangingsigns` | `true` | `MCW_MAT_HANGING_SIGN`. **Takes a block id you already use** |
| `mcwind.moddedfoliage` | `true` | `MCW_MAT_MODDED_GRASS`, `MCW_MAT_MODDED_LEAVES`, `MCW_MAT_MODDED_VINES`: unlisted modded plants |
| `mcwind.flowfade` | `true` | `mcw_flowAt` fades at the window edge instead of cutting |
| `mcwind.fieldlut` | `true` | the foliage responses tap a wind field the mod bakes once per block instead of evaluating it per vertex. One texture image unit per program |
| `mcwind.dataBuffer` | **a binding index**, e.g. `12` | fills the `mcw_data` SSBO. Not `true` |

| `mcwind.vine` | `false` | REMOVES the vine family. 3 unrolled loops of 20 voxel reads, per program |
| `mcwind.pendant` | `false` | REMOVES the pendant family. 2 loops of 20, 5 taps, 6 modes |
| `mcwind.floater` | `false` | REMOVES the floater family and two `vec4[16]` dynamically indexed uniform arrays |

## Per-program gates

Every switch above is an `#ifndef` in the header, so one program can set it for itself by defining
the token before its include. A directive decides for the pack; a define decides for the program.

| define | removes |
| --- | --- |
| `MCW_MOTION_OFF` | grass, draft push, leaf sway, fire, stalks. Implies `MCW_VINE_OFF` and `MCW_PENDANT_OFF` |
| `MCW_VINE_OFF`, `MCW_PENDANT_OFF`, `MCW_FLOATER_OFF` | as the directives |
| `MCW_VOLUME_OFF`, `MCW_WEATHER_OFF` | those halves |
| `MCW_IMPULSE_OFF`, `MCW_PORTAL_OFF` | `mcw_impulseA/B[16]`, `mcw_portals[]` and their readers |
| `MCW_WX_NO_UNIFORMS` | the weather uniforms, leaving the `mcw_wx*` readers answering zero |

A fragment program does no displacement. Setting `MCW_MOTION_OFF` there sheds about forty percent.

## Version gates

`MCWIND_PROVIDER_VERSION` = `major*10000 + minor*100 + patch`. Release **12200** in 1.1.21. 1.1.20 answered 11900.
Every build answers the same number: Fabric and NeoForge, Minecraft 26.2, 26.1.2, 1.21.11 and 1.21.1 all
inject one header.

| gate | first carries |
| --- | --- |
| `11100` | `mcw_readVoxel(vec3,vec3)` |
| `11200` | `mcw_windAtFast`, `mcw_volWallAt`, `mcw_turbAt`, `mcw_vineRise`, stiffness overloads |
| `11300` | `mcw_pendantSwing`, `mcw_readAir`, `mcw_caveCalm` |
| `11400` | `mcw_pendulum`, `mcw_pendulumRead` |
| `11500` | `mcw_occRegion` |
| `11600` | `mcw_draftDown` |
| `11700` | `mcw_readCanopy`, `mcw_readFloater`, `mcw_seasonModOwnsColor`, `mcw_dayTicks`, `mcw_dialLilyTurn` |
| `11800` | `mcw_readVent`. **Provisional. Names may move. Do not ship against it** |
| `11900` | `mcw_waveFade`, `mcw_waveFadeTo`, `mcw_headingLock`, and a `mcw_frost*` family that 12000 replaced whole |
| `12000` | `mcw_readWaterSmooth`, `mcw_readWindSample`, `mcw_trustSample`, `mcw_waveFadeShadow`, `mcw_waveEndNow`, `mcw_waveEndShadowNow`, and the rebuilt `mcw_frost*` family, still **WIP**. The wave, sample and frost calls reached builds before this number did, so gate them on `12000`: no release carrying them answers lower |
| `12100` | `mcw_portalPush`, `mcw_portalCore`, `mcw_portalFalloff` |
| `12200` | the portal breath, and a SIGNED portal strength: an overworld frame pulls, a Nether frame blows |

## Structs

`known == false` means no data, no producer, or out of range. **Never zero.**

```glsl
struct mcw_Clock     { bool known; float seconds; };
struct mcw_Ctl       { bool known; float drive; float strength; float gustFloor; float flash; };
struct mcw_Bolt      { bool known; bool snow; vec3 dir; };
struct mcw_Season    { bool known; float phase; };            // 0..4. Off by default. UNSTABLE
struct mcw_Cover     { bool known; bool modDrawsGrass; };     // modDrawsGrass always false since 1.1.15
struct mcw_Sprite    { bool known; float shortBlade; float tallBlade; };
struct mcw_Flow      { bool known; float speed; vec2 deflect; };
struct mcw_Wood      { bool known; float dist; };
struct mcw_Draft     { bool known; vec2 push; float down; };
struct mcw_Ground    { bool known; float y; float loose; };
struct mcw_Canopy    { bool known; float y; };                // 11700
struct mcw_Heat      { bool known; float heat; float baseY; };
struct mcw_Water     { bool known; float open; float surfaceY; float cls; float shoreDist; };  // open 0..1, 0 at the waterline. Per-block: see Traps
struct mcw_WaterSmooth { bool known; float open; float surfaceY; };                            // 12000. open and surfaceY FILTERED
struct mcw_Sample    { bool known; vec2 dir; float speed; float gust; };  // 12000. needs mcwind.fieldlut
struct mcw_Impulse   { bool known; vec2 pos; float age; float strength; vec2 dir; float seed; float size; };
struct mcw_Floater   { bool known; vec2 pos; float surfaceY; float since; float seed; };   // 11700
struct mcw_Voxel     { bool known; bool solid; bool sky; bool support; float depth; };     // depth 0..31, LIGHT
struct mcw_Air       { bool known; bool sky; float depth; };                               // depth 0..127, AIR
struct mcw_LightCell { bool known; vec3 rgb; float level; };
struct mcw_VineHold  { bool readable; bool found; bool backed; bool foliage; float anchorY; };
struct mcw_Pendant   { bool readable; bool tied; float anchorY; float strand; };
struct mcw_Advect    { vec3 a; vec3 b; float weightA; };      // weightA belongs to a
struct mcw_Vent      { float enclosure; float strength; vec3 dir; };   // 11800, no known member
```

## Channel decode - the marker file alone, no directive

```glsl
mcw_Clock   mcw_readClock();
mcw_Ctl     mcw_readCtl();
mcw_Bolt    mcw_readBolt();
mcw_Season  mcw_readSeason();
bool        mcw_seasonModOwnsColor();          // true: stand your own foliage tinting down
mcw_Cover   mcw_readCover();
mcw_Sprite  mcw_readSpriteMetrics();
mcw_Flow    mcw_readFlow(vec2 worldXZ);
mcw_Wood    mcw_readWood(vec2 worldXZ);
mcw_Draft   mcw_readDraft(vec2 worldXZ);
mcw_Ground  mcw_readGround(vec2 worldXZ);
mcw_Canopy  mcw_readCanopy(vec2 worldXZ);      // needs MCW_GROUND_WIDE
mcw_Heat    mcw_readHeat(vec2 worldXZ);
mcw_Water   mcw_readWater(vec2 worldXZ);
mcw_WaterSmooth mcw_readWaterSmooth(vec2 worldXZ);   // 12000. known is wider: water NEAR here
mcw_Vent    mcw_readVent();                    // provisional
mcw_Sample  mcw_readWindSample(vec2 worldXZ);  // 12000. needs mcwind.fieldlut
int         mcw_impulseCount();
mcw_Impulse mcw_readImpulse(int i);
int         mcw_floaterCount();                // 0..16
mcw_Floater mcw_readFloater(int i);
float       mcw_readOccBaseY();
float       mcw_turbulenceAmount();
float       mcw_leafCoherenceAmount();
float       mcw_wallDistance(vec3 worldPos);
float       mcw_impulseNow();                  // impulse clock, seconds
vec3        mcw_turbulence(vec3 worldPos, float timeSeconds, float strength, float shape);
vec3        mcw_turbAt(vec3 p, float t, float component);
```

**Fade with these instead of branching.** 1 at the camera, 0 at the range edge.

```glsl
float mcw_trustFlow(vec2 p, vec3 cam);   float mcw_trustGround(vec2 p, vec3 cam);
float mcw_trustWood(vec2 p, vec3 cam);   float mcw_trustHeat(vec2 p, vec3 cam);
float mcw_trustWater(vec2 p, vec3 cam);  float mcw_trustDraft(vec2 p, vec3 cam);
float mcw_trustOccupancy(vec2 p, vec3 cam); float mcw_trustSample(vec2 p, vec3 cam);
```

**Shorelines interpolate smoothly from 12000.** `mcw_readWater` returns one value per block, so foam
or a shore ramp built on its `open` steps at every block edge. `mcw_readWaterSmooth` reads the same
texture filtered between blocks and returns only the two channels that can be blended, `open` and
`surfaceY`. The result is a continuous ramp from the waterline outward. Its `known` means water is
near here, not that this column is water, so foam still reaches the bank.

```glsl
mcw_WaterSmooth w = mcw_readWaterSmooth(worldPos.xz);
float foam = w.known ? (1.0 - w.open) * mcw_trustWater(worldPos.xz, cameraPosition) : 0.0;
```

Keep `mcw_readWater` for `cls` and `shoreDist`, which are an enum and a bucket and must not be blended.

## Foliage - needs `mcwind.field`

```glsl
float mcw_grassHeight(vec3 worldPos, vec3 blockCenter, float upperHalf);
vec2  mcw_grassPush(vec3 blockCenter, float heightWeight);
float mcw_leafWeld(vec3 worldPos, vec3 blockCenter);
vec3  mcw_leafSway(vec3 worldPos, vec3 blockCenter, float weld);
vec2  mcw_vineSwing(vec3 worldPos, vec3 blockCenter, float weld);
vec2  mcw_stalkSway(vec3 worldPos, vec3 blockCenter, float groundY);
vec2  mcw_stalkSway(vec3 worldPos, vec3 blockCenter, float groundY, float stiffness);
vec3  mcw_fireLean(vec3 blockCenter, float topWeight);
vec3  mcw_rainLean(vec3 worldPos, float topWeight);        // snow returns zero
vec2  mcw_draftPush(vec3 blockCenter, vec3 cameraPos, float heightWeight);
float mcw_draftDown(vec3 blockCenter, vec3 cameraPos);     // 11600. 116 blocks. 0 when ceilinged
float mcw_groundHeight(vec3 blockCenter, vec3 cameraPos);  // -1 outside the trusted radius
vec3  mcw_flowAt(vec3 blockCenter);
vec3  mcw_honami(vec3 objectNormal, vec2 push);
float mcw_caveCalm(vec3 blockCenter);                      // needs mcwind.occupancy
float mcw_caveAir (vec3 p, float calm);                    // the draught that calm leaves behind
float mcw_windMag (vec3 blockCenter);                      // the field's magnitude at a block
vec2  mcw_windDir (vec3 blockCenter);                      // and its direction
float mcw_gustRise(vec2 cellXZ, float t);                  // 0 in steady wind, never negative
vec2  mcw_portalPush(vec3 blockCenter, float heightWeight); // 12100. mcw_grassPush already adds it
float mcw_waveFade(vec3 blockCenter, vec3 cameraPos);       // 1 near, 0 past the wave distance
float mcw_waveFadeShadow(vec3 blockCenter, vec3 cameraPos); // 12000. the shadow pass's own distance
float mcw_dayTicks();                                      // NOT always 24000
#define mcw_windPhase                                      // seconds. Overridable
```

**Vines**, all with a trailing `float stiffness` overload:

```glsl
vec3 mcw_vineMotion(vec3 sway, vec3 worldPos, vec3 blockCenter, vec3 faceNormal);  // climbing
vec3 mcw_vineDrop  (vec3 sway, vec3 worldPos, vec3 blockCenter);                   // from a ceiling
vec3 mcw_vineRise  (vec3 sway, vec3 worldPos, vec3 blockCenter);                   // from below
vec3 mcw_vineWeld  (vec3 offset, vec3 faceNormal, vec3 worldPos, vec3 blockCenter);
vec2 mcw_vineHang  (vec3 blockCenter, float below);
vec3 mcw_vineDrift (vec3 blockCenter, float anchorY);
mcw_VineHold mcw_vineSupport(vec3 blockCenter, vec3 faceNormal);
mcw_VineHold mcw_vineRoof(vec3 blockCenter);
mcw_VineHold mcw_vineFloor(vec3 blockCenter);
```

**Pendants** - lantern and chain take ONE id and the same call. Needs `mcwind.occupancy`:

```glsl
vec3 mcw_pendantSwing(vec3 worldPos, vec3 blockCenter);
vec3 mcw_pendantSwing(vec3 worldPos, vec3 blockCenter, float stiffness);
vec3 mcw_pendantLight(vec3 blockCenter);                   // add to the LIGHT position
vec3 mcw_pendantHang (vec3 blockCenter, float below, float strand);
mcw_Pendant mcw_pendantHold(vec3 blockCenter);
vec3 mcw_pendantDrive(vec2 smp, float t, float period, float damp);   // the raw oscillator
```

**Sample at:** grass block center, leaves per vertex, fog true world position, block entities
`floor(worldPos) + 0.5`.

**Portal air** is a sphere around each frame: full strength inside `mcw_portalCore` blocks, fading to
nothing over `mcw_portalFalloff` more, 3 and 3 by default. From 12200 the strength in `mcw_portals[i].w`
is signed, so an overworld frame pulls toward itself and a Nether frame pushes away. With no frame in
range `mcw_portalN` is 0 and the call costs one compare.

**The wave distance is the player's** when WindLink is installed: its Performance tab sets the camera
and shadow distances separately, and `mcw_waveEndNow()` and `mcw_waveEndShadowNow()` read them.
Without the mod both fall back to `MCW_WAVE_END`.

**`mcwind.fieldlut`** swaps the per-vertex field for one filtered tap: a grass vertex spends one texture
read where it spent twenty-eight noise evaluations. The tap is the field as of WindLink's last bake,
not this frame, so a gust updates in steps, and toward `MCW_SAMPLE_TRUST` (200 blocks) it fades back
to the evaluated field. Without WindLink `mcw_readWindSample` answers `known = false` and nothing
changes.

## Fog and smoke - needs `mcwind.volume`

```glsl
vec3 mcw_windAt    (vec3 worldPos, float t);
vec3 mcw_windAt    (vec3 worldPos, float t, float gy, float wall, vec3 flow);
vec3 mcw_windAtFast(vec3 worldPos, float t);                       // 4 noise evals against 6
vec3 mcw_windAtFast(vec3 worldPos, float t, float gy, vec3 flow);
mcw_Advect mcw_advect(vec3 p, float t, float period);
float mcw_windShear   (vec3 p, float t);
mat3  mcw_windJacobian(vec3 p, float t);                           // 4x mcw_windAt. Composite only
float mcw_volWallAt (vec3 worldPos);
float mcw_volCarryAt(vec3 worldPos, float gy, float wall);         // 0 pinned to terrain, 1 carried
float mcw_volProfile(vec3 worldPos);
vec3  mcw_volCurlAt (vec3 worldPos, float gy, float t, float speed);
vec3  mcw_volCurlAt (vec3 worldPos, float gy, float t, float speed, float wall);
```

```glsl
mcw_Advect adv = mcw_advect(p, mcw_windPhase, 8.0);
float d = mix(myNoise(adv.b), myNoise(adv.a), adv.weightA);   // b first
```

Sample the field **once per ray or froxel column**, march your noise per step. `MCW_VOL_CURL` is 0
and only earns its cost if you carry state across frames; raising it arms the wall walk too.

## Local weather - needs `mcwind.weather`

WeatherLink is unreleased and currently broken. You should not build against it. The calls will
stay as they might get used in the future.

| function | gives you |
| --- | --- |
| `mcw_wxRain(vec2 worldXZ)` | rain coverage 0..1 at that column, from every rain-bearing cell |
| `mcw_wxStorm(vec2 worldXZ)` | the same for storm cells only |
| `mcw_wxDust(vec2 worldXZ)` | the same for dust cells only |
| `mcw_wxCellAt(int i, vec2 worldXZ)` | one cell's coverage, if you want to walk them yourself |
| `mcw_wxCellTop(int i)` | that cell's cloud top Y, or 160 when it has none |
| `mcw_wxSnow01(float worldY)` | 0 below the snow line, 1 above it, smooth across `MCW_WX_SNOW_BAND` |
| `mcw_wxFlash()` | lightning flash 0..1 this frame |
| `mcw_wxLocalRain()`, `mcw_wxLocalDust()` | rain and dust at the camera, with no position lookup |
| `mcw_wxTempC()` | temperature in Celsius at the camera |
| `mcw_wxHasClimate()` | 1 when the temperature is real, 0 when nobody is producing one |
| `mcw_wxFrostThaw()` | the climate's thaw term, which frost melt reads |

No texture unit and implies nothing: uniforms and arithmetic, so a sky pass or a composite can take
local weather without pulling in the field half. `mcw_wxRain`, `mcw_wxStorm` and `mcw_wxDust` each
walk up to `MCW_WX_MAX_CELLS` (8), so calling all three walks the list three times - want more than
one, call `mcw_wxCellAt` yourself in a single loop.

## Occupancy - needs `mcwind.occupancy` / `mcwind.lightcells`

```glsl
bool          mcw_hasOccupancy();
bool          mcw_inOccupancy(vec3 worldPos, vec3 cameraPos);
mcw_Voxel     mcw_readVoxel    (vec3 worldPos, vec3 cameraPos);   // LIGHT connectivity
mcw_Air       mcw_readAir      (vec3 worldPos, vec3 cameraPos);   // AIR connectivity
mcw_LightCell mcw_readLightCell(vec3 worldPos, vec3 cameraPos);
float         mcw_occRegionNow();                                 // window width, default 96
```

One-argument forms exist and **cannot bounds check**. `mcw_Voxel` is stopped by `solid` alone, so
glass reads outdoors `mcw_Air` by `solid` **or** `support`, so glass seals. `mcw_Air.depth` is
breadthfirst, so its negative gradient points at the opening.


## `mcw_data` - needs all three lines

Optional - `mcw_readOccBaseY()` and `mcw_turbulenceAmount()` already give you the same values.

```properties
iris.features.optional = ssbo
bufferObject.12 = 16
mcwind.dataBuffer = 12
```

You declare the block. Only the offsets are the contract. `0` version 1.0, `4` occupancy base Y or
`-1.0e6`, `8` 1.0 when published, `12` turbulence 0..1.

## Frost - needs `mcwind.field`

**WORK IN PROGRESS, AND 1.1.21 REPLACED IT 100%.** None of the calls 1.1.20 listed here exist any
more. Names and behavior may still move. Do not ship against it.

It draws with two concept instead of a blend: the **lip**, the white strip vanilla already puts
across the top of a snowy grass block's side, and the **plaster**, texels turning white in a fixed order
and compared against coverage instead of faded. Coverage is `mcw_frostCover`, a uniform the mod
integrates over time.

| call | returns |
| --- | --- |
| `mcw_frostMask(vec3 n, vec2 lm[, float canopy, float grip])` | `float` 0..1, how much of this face is white |
| `mcw_frostLoad(vec3 n, float canopy, float grip)` | `float`, what the arriving weather lays on a face at that normal |
| `mcw_frostLip(float topLoad, float rowFromTop, float rows)` | `float` 0 or 1, the top strip of a side face |
| `mcw_frostOrder(vec2 texel)` | `float`, the order a texel turns white in. Compare it against coverage |
| `mcw_frostShed(float push, float hash)`, `mcw_frostTip(...)`, `mcw_frostCanopyShed(float push)` | what a bend or a gust knocks off, and the wait before it settles back |
| `mcw_frostBank(vec3 blockCenter)` | `float` from 1 up, more frost near the ground |
| `mcw_frostArrive()`, `mcw_frostHeading()` | the direction the weather arrives from |
| `mcw_frostShelter(vec2 lm)`, `mcw_frostMelt(vec2 lm)`, `mcw_frostThaw(vec3 worldPos)` | the sky, block light and heat terms |
| `mcw_frostHasSprite()`, `mcw_frostSpriteUV(vec2 faceCoord)`, `mcw_frostSpriteSize()` | the frost sprite's atlas rect |

`mcw_frostMaskAt` and `mcw_frostLoadAt` take cover, arrival and stick as arguments, for a pack that
integrates its own.

## Dials

122 dials and 9 switches, all `#ifndef` guarded. **Define above the include or it does nothing.**

| family | dials and defaults |
| --- | --- |
| Canopy | `MCW_LEAF_AMP` 0.5, `_LEAN` 0.90, `_STEADY` 0.24, `_BOUNCE` 1.0, `_INERTIA` 2.6, `_CALM` 0.25, `_GUST` 1.45, `_CHURN` 1.0, `_STIR` 0.24, `_IDLE` 0.055, `_CLING` 0.45, `_REACH` 4.0, `_FLOOR` 0.4, `_WELD_MISS` 1.0, `_COHERENCE` |
| Fronds | `MCW_FROND_BEND` 1.0, `_DROOP` 1.0, `_EXPOSE` 0.5, `_TIP` 1.5 |
| Grass, wind | `MCW_GRASS_AMP` 0.5, `_IDLE` 0.046, `_CHURN` 1.0, `_INERTIA` 0.25, `_TALL` 1.0, `MCW_HONAMI`, `MCW_BREEZE`, `MCW_SWELL`, `MCW_EDDY`, `MCW_DRAFT` 0.5, `_CALM`, `MCW_STYLE` |
| Fire, stalks | `MCW_FIRE_LEAN`, `_FLICKER`, `_INERTIA`, `MCW_STALK_BEND`, `_SPAN` |
| Rain | `MCW_RAIN_LEAN` 3.0, `_FALL` 1.0, `_MAX` 3.0 |
| Vines | 20, `MCW_VINE_STIFF` 1.0 .. `MCW_VINE_RISE_BLIND`, plus `MCW_VINE_GUST` 0.0, `MCW_VINE_SURGE` 0.0, `_PEEL` 0.0, `_ANCHOR` 0.0 |
| Caves | `MCW_CAVE_CALM` 0.0, `_SPAN` 8.0, `_DRIFT` 0.02, `_AIR` 0.0, `_BORE` 0.45, `_DRAUGHT` 0.75, `_EDGE` 6.0, `_PROBE` 2.0, `_RATE` 0.005236 |
| Volume | `MCW_VOL_REF` 24.0, `_GROUND` 0.35, `_SHEAR` 0.30, `_CURL` 0.0, `_CURL_ANCHOR` 16.0, `_LIFT` 1.0, `_LIFT_SPAN` 3.0, `_LIFT_FADE` 24.0, `_LIFT_MAX` 1.0, `_FALLBACK`, `_EPS`, `_JITTER`, `_DRIFT` |
| Weather | `MCW_WX_EDGE` 0.55, `_SNOW_BAND` 12.0, `_MAX_CELLS` 8 |
| Gust shape | `MCW_GUST_STREAK` 1.0, `_WARP` 0.0, `_MIN` 0.0, `_MAX` 1.0 |
| Pendant | `MCW_PENDANT_PERIOD` 1.15, `_DAMP` 0.20, `_STIFF` 1.0, `_SWAY` 1.0, `_SWAY_MAX` 0.26, `_LEAN_MAX` 0.20, `_IDLE` 1.0, `_HANG` 1.0, `_KNEE` 0.6, `_MEMORY` 1.3, `_FRONT` 0.08, `_MODES` 6, `_TAPS` 5, `_SEARCH` 20, `_RADIUS` 0.75, `_WEATHER` 0.0 |
| Nether | `MCW_NETHER_AIR` 0.0, `_BREATH` 1.0, `_PERIOD` 64.0, `_SWIRL` 0.85, `_CHURN` 1.0, `_SOFT` 0.25, `_PULSE` 0.55, `_PLUME` 9.0, `_DRAW` 1.0, `_REACH` 40.0, `_ROOF` 128.0 |
| Soul sand | `MCW_SOUL_DRAG` 1.0, `_DECK` 6.0, `_BACK` 0.85 |
| Odds | `MCW_PORTAL_PULL` 0.9, `_REACH` 15.0, `MCW_ROOM_CALM` 0.97, `MCW_WAVE_END` 160.0 |

Name your sliders `MYPACK_*` and assign them to `MCW_*` above the include.

Declare `MCW_PENDANT_RADIUS` once. The resonator board and closed form read the number
independently. They will only agree on a lantern swing while both see the same number.

The Nether *breathe* feature is not ideal at the moment and needs work. This makes the Nether feel
like a lung breathing in and out. Both fold into `mcw_windAt` so you get it without calling
anything, defaulted to off - and while WindLink is installed the mod drives it and these defines do
nothing.

`MCW_GUST_*` reshapes the gustfield. `STREAK` stretches a gust along the wind, so gusts stop
crossing the world against the grain. `WARP` bends the lattice. `MIN` and `MAX` set the range their
strength spans. *Defaults are the old field.*

## Compatible mods



| mod | what this wind moves |
| --- | --- |
| BetterSmoke | campfire smoke. Their own sliders stay the carrier |
| Physics Mod | cloth lean and flutter, debris bodies, their smoke, their rain and snow, the wind sound |
| Grassier Grass | blade lean, on both their core-shader path and their Iris compute path. Their entity trail stays theirs and takes a scale from us, nothing more |
| Fancy World Animations | lantern and chain swing, through the `SwingDrivers` hook contributed upstream for it |
| Serene Seasons | nothing - it drives US. Its calendar sets the season phase, and its foliage tint wins over the pack's own SEASONS recolor |

The one that reaches into a pack is `mcw_seasonModOwnsColor()`. True means a season mod owns foliage
tint and your own SEASONS recolor should stand down; leave both on and the recolor lands twice.

### Other mods' plants

`mcwind.moddedfoliage = true` gives each listed plant your `block.properties` does not name one
of these defines. Map it to your own id after reading `mc_Entity.x`, in terrain and shadow.

| define | treat as |
| --- | --- |
| `MCW_MAT_MODDED_GRASS` | short grass |
| `MCW_MAT_MODDED_LEAVES` | leaves |
| `MCW_MAT_MODDED_VINES` | vine |

| | mods |
| --- | --- |
| leaves and vines | Biomes O' Plenty, Oh The Biomes We've Gone, Regions Unexplored, Nature's Spirit, Terrestria, Traverse, Promenade, Wilder Wild, Atmospheric, Autumnity, Environmental, Upgrade Aquatic, Ecologics, Quark, Cobblemon, Ars Nouveau, Let's Do Vinery, Let's Do Meadow, Let's Do Beachparty, Let's Do BloomingNature, The Aether, Deep Aether, Paradise Lost, The Undergarden, Deeper and Darker, BetterEnd, BetterNether, Enderscape |
| grasses | No Man's Land, Supplementaries, Immersive Weathering |

## Traps

| do not | because |
| --- | --- |
| define a dial below the include | it does nothing |
| use `at_midBlock` on a block entity | it is zero outside the terrain vertex format. Use `floor(worldPos) + 0.5` |
| branch on `known` at a visible edge | use the matching `mcw_trust*` |
| use the one-argument `mcw_readVoxel` outside the window | it aliases onto another column and answers `known = true` |
| difference `mcw_wallDistance`, `mcw_groundHeight` or `mcw_flowAt` | all piecewise constant. Pass them to the 5-argument `mcw_windAt` |
| put `adv.a` first in the `mix` | `weightA` is `a`'s weight |
| take the rain weight from `texcoord.y` | vanilla scrolls the V |
| sample fog at block center | `mcw_windAt` needs true world position |
| add a second block id for a block you map | Iris `putIfAbsent`, first claim wins. It must come OFF the old line |
| copy the pendant tuning | board and text agree only while `MCW_PENDANT_RADIUS` is declared once |
| ship against `mcw_readSeason`, `mcw_readVent` or `mcw_frost*` | one is UNSTABLE, one is provisional, one is WIP |
| gate on the PlunderEngine or WindLink mod version | those are for players and the launcher and move independently. `MCWIND_PROVIDER_VERSION` is the only number that tracks this API |
| tune `MCW_NETHER_*` with WindLink installed | the mod drives that family unconditionally and the defines are the fallback for when nothing does. They are not dead code, they are just not yours to set here |
| read `MCW_GUST_MIN`/`_MAX` as a width | they bound the gust's STRENGTH. `mcw_dialGustWidth` is a different uniform and a different idea |
| leave `mcwind.vine`, `.pendant` or `.floater` unwritten because you never call them | they default ON and cost their loops in every program the header reaches, a bloom composite included. If you do not call the family, write the `false` line |
| optimize the header before counting your programs | set `enableDebugOptions=true` in `iris.properties`, reload, and count `patched_shaders/`. The saving is per program, so the count is the multiplier |
| sample grass per vertex | it shears the blades apart. Grass samples at the block center; leaves are the ones that sample per vertex |
| gate `mcw_readWindSample` on the version alone | it needs `mcwind.fieldlut` as well. Without it the reader answers `known = false` |
| read a portal's pull as always inward | from 12200 a Nether frame pushes. Take the sign from `mcw_portals[i].w`, or just call `mcw_portalPush` |
| build a shore ramp out of `shoreDist` | it is the raw 3-bit bucket and you will see the eight plateaus as contour lines. `open` is the same field blurred continuous, 0 at the waterline. Foam wants `1.0 - open` |
| expect `mcw_readWater` to interpolate | the texture is bound LINEAR, but the reader samples at the block center, so every member comes back per-block. It is deliberate - `.b` is a class enum, `.a` a 3-bit bucket, and filtering is per-texture, not per-channel. For a filtered `open`/`surfaceY`, call `mcw_readWaterSmooth` |

## Log lines

| line | means |
| --- | --- |
| `injected N lines ...: the channel decode and the foliage responses` | working |
| `...: the channel decode only` | no `mcwind.field = true` |
| `this pack ships no /mcwind/mcwind.glsl` | marker missing or misplaced |
| `MCWIND injection failed and was skipped` | my bug. Your pack takes its `#else` |
| `mcw_data is opted in at binding N` | the buffer is filled |
| `a 16 byte buffer is declared at binding 12 but this pack has not opted in` | add `mcwind.dataBuffer = 12`, or ignore it if the buffer is yours |
| `... and declared M bytes there` | `bufferObject.N` is the wrong size. It is 16 |
| `... and declared no buffer there` | directive written, `bufferObject.N` missing |
| `mcwind.dataBuffer ... is not a binding index` | you wrote `true` |
| `this pack's directives earned these MCWIND defines: ...` | the opt-ins that took effect, by define |
| `this pack asked for no MCWIND opt-ins` | shipped defaults. A misspelled directive lands here too |

Iris only, on Fabric and NeoForge aike. `shaders.properties` is yours. A new channel needs a new `#ifdef` from you.
