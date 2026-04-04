<a name="idtop"></a>

<div align="center">
<table>
<tr>
<td align="center"><a href="Home">🏠</a></td>
<td align="center"><a href="#idtop">⬆️</a></td>
<td align="center"><a href="Model-Parts-Bedrock-Items-System-API-EN-US">⬅️</a></td>
<td align="center"><a href="Home">➡️</a></td>
</tr>
</table>
</div>

Documentation for the particle system used by Punchy Model Parts / Bedrock Items.

This document describes the JSON particle API (low-code) for Punchy Model Parts / Bedrock Items.
The focus here is resource-pack authoring (props, formats, examples, and expected behavior), focused on public API behavior and JSON authoring.

## Where to configure

### Definition (item JSON)

Typical file:

- `assets/.../model_parts_items/definitions/*.json`

Accepted fields in the definition JSON:

- `particle`
- `particles`
- `particle_effects`
- `particle_emission`
- `particleEmission`

Each field above accepts:

- full string: `"particle(type=minecraft:smoke, ...)"`,
- shorthand string with `=`: `"type=minecraft:smoke, bone=fogo"`,
- plain particle id string: `"minecraft:smoke"`,
- JSON object,
- mixed array with any combination above.

## Accepted formats in Definition (JSON object)

Example object:

```json
{
  "type": "minecraft:flame",
  "bone": "fogo",
  "rate": 8,
  "count": 1,
  "triggers": { "mining": true }
}
```

This object is accepted directly by the API (you do not need to write strings manually).

### Important rules for object format

- `enabled: false` disables the whole entry (it is ignored).
- Primitive values (`string`, `number`, `boolean`) are converted directly.
- Accepted vector formats:
- 3-value array `[x, y, z]`
- object `{ "x": ..., "y": ..., "z": ... }`
- `triggers` (object) gets special handling and generates `trigger_*` tokens.
- `on_animation` (object) gets special handling and generates `on_animation_name` / `on_animation_timecode`.

### Ignored fields in object format (definition)

In definition object format, these fields are intentionally ignored:

- `emissive_strength`
- `emission_strength`
- `emissive_blur`
- `emission_blur`
- `emissive_clamp`
- `emission_clamp`

Notes:

- this applies to `JSON object` entries in definitions
- to keep authoring simple and low-noise, prefer the JSON/compat flow

## How emission works (definition)

For particles declared in the definition:

- `triggers` control when emission is allowed
- `emit_for` / `duration` limits total emitter lifetime
- `emit_interval` has priority over `rate`
- `rate` uses an accumulator (FPS-independent)
- without `rate` and without `emit_interval`, it emits at most once per tick (while triggers match)

Practical summary:

- `rate`: "x particles per second"
- `emit_interval`: "one emission every x seconds"
- without both: "tick-based"

## Supported props (definitions/compat JSON) (1.21.11)

Below is the complete reference for props supported by the API.

## 1) Spawn / emission target

### `type`

- Particle type (`minecraft:smoke`, `minecraft:flame`, etc.)
- Default: `minecraft:crit`

### `bone`

- Reference bone/model part name
- If empty in generic item compat, several cases fall back to item center

### `target` / `emit_target`

Shortcut to define where the particle spawns from (mainly for definition/item render):

- `bone`
- `item_center`
- `face:<direction>` (ex.: `face:north`)
- `faces:all` (random face)

Examples (definition/compat JSON):

```json
{
  "particles": [
    { "type": "minecraft:crit", "target": "item_center" },
    { "type": "minecraft:smoke", "target": "face:up" },
    { "type": "minecraft:flame", "target": "faces:all" }
  ]
}
```

### `target_type` / `emit_target_type`

Same idea as `target`, but explicit/separate.

Accepted values (including aliases):

- `bone`
- `item_center` (`center`, `item`)
- `face_center` (`face`)
- `all_faces` (`faces`)

### `target_face` / `face` / `direction` / `dir`

Face used when `target_type=face_center`.

Accepted directions:

- `north` / `n`
- `south` / `s`
- `east` / `e`
- `west` / `w`
- `up` / `u` / `top`
- `down` / `d` / `bottom`

## 2) Count and chance

### `count` / `burst`

- Base amount per emission event
- Default: `1`
- Clamp: `0..120`
- Note: final value follows the `ease + t` factor (with scale adjustment depending on visual context)

### `chance`

- Chance for the event to emit
- Default: `1.0`
- Clamp: `0..1`

Example (definition/compat JSON):

```json
{
  "particles": [
    {
      "type": "minecraft:crit",
      "count": 6,
      "chance": 0.25
    }
  ]
}
```

## 3) Position / spread / velocity

### `offset`

- Spawn origin offset (vec3)
- Default: `0:0:0`

### `spread`

- Random spread applied to spawn (and partially to velocity)
- Default: `0:0:0`

Note:

- `spread` affects the full spawn position
- and also affects velocity with a `0.25` factor

### `velocity`

- Initial velocity (vec3)
- Multiplied by the `eased` factor (`ease + t`)
- Default: `0:0:0`

Example (definition/compat JSON):

```json
{
  "particles": [
    {
      "type": "minecraft:smoke",
      "offset": [0, 0.05, 0],
      "spread": [0.01, 0.02, 0.01],
      "velocity": [0, 0.03, 0]
    }
  ]
}
```

## 4) Local emission easing (event scale)

### `ease`

- Curve used to compute the `eased` factor from `t`
- Default: `linear`

Implemented curves:

- `linear`
- `ease_in_quad`
- `ease_out_quad`
- `ease_in_out_cubic`

Any other name:

- falls back to linear behavior (no error)

### `t`

- `0..1` parameter used by `ease`
- Default: `1.0`
- Clamp: `0..1`

Practical use:

- controls event intensity (count/velocity/etc.) without changing system logic

## 5) Emission over time (rate / interval / duration)

### `rate` / `rate_per_sec` / `pps`

- Emission rate per second
- Default: `0`
- Clamp: `0..120`

### `emit_interval` / `emit_every_seconds` / `interval_seconds` / `spawn_every_seconds`

- Fixed interval between emissions (seconds)
- Default: `0`
- Clamp: `0..60`

### `emit_for` / `duration`

- Max emitter duration (seconds)
- Default: `0` (no extra limit)
- Clamp: `0..30`

### `emit_ease`

- Emission ramp curve over emitter lifetime
- Uses the same curve names as `ease`
- More relevant for active emitters (ex.: emission tied to animation time)

### `emit_full_anim` / `emit_full_animation` / `full_anim` / `full_animation`

- When applicable, extends emission to the full animation duration
- Most useful when emission depends on animation time

Note (definition):

- in passive definition emitters, `emit_ease` / `emit_full_animation` are not the main mechanism
- continuous behavior is mostly driven by `rate`, `emit_interval`, `triggers`, `emit_for`

## 6) Particle lifetime and visuals

### `life` / `lifetime`

- Particle lifetime in seconds
- Default: `1.1`
- Clamp: `0.05..60`

### `size`

- Initial size
- Default: `0.028`
- Clamp: `0.001..2.0`

### `size_end`

- Final size (interpolated over life using `ease`)
- Default: `0.006`
- Clamp: `0..2.0`

### `alpha`

- Initial alpha
- Default: `0.95`
- Accepts `0..1` (normal) and also `0..255` (auto-converted)
- Final clamp: `0..1`

### `alpha_end`

- Final alpha
- Default: `0.0`
- Accepts `0..1` (normal) and also `0..255` (auto-converted)
- Final clamp: `0..1`

### `drag`

- Per-tick drag (delta-time adjusted)
- Default: `0.93`
- Clamp: `0..1.2`

Practical rule:

- `< 1.0` slows down
- `= 1.0` no drag
- `> 1.0` accelerates (can look explosive)

### `gravity`

- Simulation gravity on Y axis
- Default: `0.0`
- Clamp: `-2..2`

Note:

- positive value moves upward (adds Y)
- negative value moves downward

## 7) Lighting / brightness / emissive

### `fullbright` / `full_bright`

- Enables full brightness lighting
- Default: `true`

### `full_day_light` / `fulldaylight` / `day_fullbright` / `daylight_fullbright`

- Forces fullbright only during day (0..12000) in dimensions with skylight
- Default: `false`

### `light_percent` / `light_pct` / `light` / `brightness_percent`

- Blends world-sampled lighting with fullbright
- Internal default: `-1` (unset)
- Clamp when provided: `0..100`

Examples:

- `light_percent=0` -> world lighting only
- `light_percent=50` -> 50% blend
- `light_percent=100` -> fullbright

### `emissive_strength` / `emission_strength` / `emissive` / `strength`

- Emissive overlay intensity
- Default: `100`
- Clamp: `0..100`

### `emissive_blur` / `emission_blur` / `blur`

- Enables extra emissive blur glow
- Default: `false`

### `emissive_clamp` / `emission_clamp` / `clamp`

- Clamp control for the emissive render layer
- Default: `true`

Note:

- the extra emissive overlay only shows when `fullbright` (or active `full_day_light`) is enabled and `light_percent` is not limiting brightness below ~100

## 8) Color and texture

### `texture`

- Custom particle texture
- Accepts `namespace:path`
- Can be direct path or partial path

Examples:

- `minecraft:particle/flame`
- `minecraft:textures/particle/flame.png`
- `minecraft:punchy/particles/blue_glow`

### `tint` / `color` / `rgb`

- Multiplicative color (vec3 in `0..1` range)
- Per-channel clamp: `0..1`

Example (definition/compat JSON):

```json
{
  "particles": [
    {
      "type": "minecraft:smoke",
      "tint": [0.2, 0.7, 1.0]
    }
  ]
}
```

### Texture resolution order

When `texture` is provided:

1. try direct path (`namespace:path(.png)`)
2. try `namespace:textures/<path>.png`
3. try `namespace:textures/particle/<path>.png`
4. extra compat for paths starting with `particle/...` -> `textures/particle/...`

If none exist, it keeps the explicit id as fallback (adds `.png` if needed).

When `texture` is NOT provided:

1. try `assets/<ns>/particles/<type>.json` and use the first texture
2. try `textures/particle/<type>.png`
3. try `textures/particle/<type>_0.png`
4. heuristic fallback by name (`soul`, `smoke`, `campfire/ash`)
5. final fallback: default flame texture

### Automatic tint (special case)

If `tint` is not defined:

- some lava particle types (`falling_lava`, `landing_lava`, etc.) get an automatic tint
- otherwise it stays white (`1,1,1`)

## 9) Orbital motion (orbit)

### `motion` / `movement` / `motion_mode`

Values:

- `linear` (default)
- `orbit`

Accepted aliases:

- `default`, `drag` -> `linear`
- `orbital`, `circle` -> `orbit`

### `motion_space` / `orbit_space`

- Space used for `orbit_axis` and `orbit_center`
- Default: `bone`

### `orbit_radius` / `radius`

- Orbit radius
- Clamp: `0..4`

### `orbit_speed` / `angular_speed`

- Angular velocity (applied as rad/tick)
- Clamp: `-20..20`

### `orbit_axis` / `axis`

- Orbit axis (vec3)
- Default: `0:1:0`

### `orbit_phase` / `phase`

- Initial phase in degrees
- No clamp (float)

### `orbit_center` / `center_offset` / `motion_center`

- Orbit center offset (vec3)
- Added to the emission center

Example (definition/compat JSON):

```json
{
  "particles": [
    {
      "type": "minecraft:end_rod",
      "bone": "fogo",
      "motion": "orbit",
      "orbit_radius": 0.05,
      "orbit_speed": 2.0,
      "orbit_axis": [0, 1, 0],
      "orbit_phase": 90,
      "rate": 10,
      "life": 0.8
    }
  ]
}
```

## 10) Triggers (definition and token-style fields)

You can configure triggers using:

- direct fields (`trigger_jump=true`, etc.) in JSON
- `triggers` object in definition JSON

### Supported triggers

- `jump` (pulse)
- `landing` (pulse)
- `walking` (continuous)
- `sprinting` (continuous)
- `swimming` (continuous)
- `falling` (continuous, optional `min_blocks`)
- `attacking` (pulse)
- `useItem` (continuous, per hand that is using the item)
- `mining` (hybrid: continuous + pulse)
- `biome` (continuous filter)

### Common trigger aliases (API)

- `trigger_jump`, `jump`
- `trigger_landing`, `landing`
- `trigger_walking`, `walking`, `walkgin` (typo alias supported)
- `trigger_sprinting`, `sprinting`
- `trigger_swimming`, `swimming`, `swiming` (typo alias supported)
- `trigger_falling`, `falling`
- `trigger_attacking`, `attacking`, `attack`
- `trigger_use_item`, `trigger_useitem`, `use_item`, `useitem`
- `trigger_mining`, `mining`

### `falling` with minimum blocks

In `triggers` object, accepted:

```json
"triggers": {
  "falling": { "min_blocks": 3 }
}
```

Accepted aliases for `min_blocks` in the object:

- `min_blocks`
- `minBlocks`
- `min_height`
- `minHeight`
- `min`

### `biome` accepted formats

Accepted:

- string: `"minecraft:badlands"`
- array: `["minecraft:badlands", "#minecraft:is_overworld"]`
- single-biome object: `{ "name": "minecraft:badlands" }`
- list object: `{ "names": ["minecraft:badlands"] }`
- alias list object: `{ "biomes": ["minecraft:badlands"] }`

Biome tags with `#` are also supported.

### `trigger_mode` / `trigger_logic` / `triggers_mode` / `triggers_logic`

Controls how triggers combine:

- default: `ALL` (all configured triggers must match)
- `any` / `or`: any configured trigger may match

Example (definition/compat JSON):

```json
{
  "particles": [
    {
      "type": "minecraft:crit",
      "trigger_walking": true,
      "trigger_sprinting": true,
      "trigger_mode": "any"
    }
  ]
}
```

## 11) Animation trigger (`on_animation`)

Supports triggering by animation name + timecode.

### Accepted JSON forms (recommended)

Short form in a string field:

```json
{
  "particles": [
    {
      "type": "minecraft:crit",
      "on_animation": "nome_da_animacao@0.25"
    }
  ]
}
```

Or split into direct fields:

```json
{
  "particles": [
    {
      "type": "minecraft:crit",
      "on_animation_name": "nome_da_animacao",
      "on_animation_timecode": 0.25
    }
  ]
}
```

Accepted aliases:

- `on_animation_name` / `trigger_animation_name` / `animation_name`
- `on_animation_timecode` / `trigger_animation_timecode` / `animation_timecode` / `timecode`
- `on_animation` / `trigger_on_animation`

### Accepted object form in definition

```json
"on_animation": {
  "name": "mining_forward",
  "timecode": 0.15
}
```

Notes:

- compares current animation clip name (case-insensitive)
- supports looping clips (system handles time wrap)
- behaves as a pulse trigger (not continuous)

## 12) Advanced props (usually only for fine tuning)

These props exist and are supported, but are advanced:

### `ignore_model_rotation_for_emit` / `ignore_model_rotation` / `emit_ignore_model_rotation` / `no_model_rot_emit`

- Default: `true`
- Affects how offset/emission center orientation is applied in the in-hand pipeline
- Can help when item rotation causes visual drift

### `synthetic_world_local` / `fake_world_local` / `pseudo_world_local`

- Default: `true`
- Special mode for local-space visual stability (especially in some camera/shader scenarios)

### `lock_in_model` / `lock_model` / `pinned_in_model`

- Default: `false`
- When `true`, the particle is locked to the model/item (no camera/world drift).
- Dynamic simulation is disabled:
  - no `velocity` / `drag` / `gravity` motion
  - no orbit
  - no `size_end` / `alpha_end` interpolation
  - no frame-based texture animation
- `life` becomes effectively irrelevant (the particle stays persistent for the emitter lifetime).
- If neither `rate` nor `emit_interval` is configured, the emitter performs a single spawn (no every-tick respawn).

### `world_preview_behind_local` / `world_layer_behind_local` / `world_behind_local` / `release_preview_layer`

- Default: `true`
- Controls world-pass preview behind the local layer (advanced visual behavior)

### `world_preview_bias` / `world_layer_bias` / `behind_local_bias` / `release_preview_bias`

- Internal default: `0.0015`
- Clamp: `0..0.05`

Note:

- this group is advanced configuration
- in the current `1.21.11` pipeline, part of delayed release/world preview flow was simplified/disabled to avoid drift
- only use these if you are fixing visual artifacts

## Important defaults (quick summary)

- `type = minecraft:crit`
- `count = 1`
- `chance = 1.0`
- `ease = linear`
- `t = 1.0`
- `life = 1.1`
- `size = 0.028`
- `size_end = 0.006`
- `alpha = 0.95`
- `alpha_end = 0.0`
- `drag = 0.93`
- `gravity = 0.0`
- `fullbright = true`
- `offset_space = bone`
- `velocity_space = world`
- `motion_mode = linear`
- `motion_space = bone`
- `orbit_axis = 0:1:0`

## Examples

### Example 1: simple smoke on a bone (definition/compat JSON)

```json
{
  "particles": [
    {
      "type": "minecraft:smoke",
      "bone": "fogo",
      "rate": 18,
      "count": 1,
      "life": 1.2,
      "size": 0.03,
      "size_end": 0.01,
      "alpha": 0.95,
      "alpha_end": 0.0,
      "drag": 0.93,
      "gravity": -0.01,
      "offset": [0, 0, 0],
      "spread": [0.01, 0.01, 0.01]
    }
  ]
}
```

What it does:

- emits smoke continuously
- each particle spawns with some randomness (`spread`)
- particles fade out and shrink over time

### Example 2: custom blue glow with mining trigger (definition object)

```json
{
  "particles": [
    {
      "type": "minecraft:falling_lava",
      "bone": "fogo",
      "rate": 10,
      "count": 1,
      "fullbright": true,
      "texture": "minecraft:punchy/particles/blue_glow",
      "tint": [0.25, 0.55, 1.0],
      "triggers": {
        "mining": true
      }
    }
  ]
}
```

What it does:

- emits only while `mining` is active
- uses a custom texture
- colors the particle blue

### Example 3: dust only after a higher fall

```json
{
  "particles": [
    {
      "type": "minecraft:campfire_cosy_smoke",
      "target": "item_center",
      "rate": 8,
      "count": 1,
      "triggers": {
        "falling": { "min_blocks": 3 }
      }
    }
  ]
}
```

What it does:

- does not activate on small falls
- starts emitting after the fall exceeds the threshold

### Example 4: trigger at the exact animation moment

```json
{
  "particles": [
    {
      "type": "minecraft:crit",
      "count": 8,
      "chance": 1.0,
      "on_animation": {
        "name": "attack_right",
        "timecode": 0.12
      }
    }
  ]
}
```

What it does:

- emits a burst at the animation time/frame
- good for impact sparks, slash dust, etc.

### Example 5: orbit around item center

```json
{
  "particles": [
    {
      "type": "minecraft:end_rod",
      "target": "item_center",
      "rate": 6,
      "life": 0.8,
      "motion": "orbit",
      "orbit_radius": 0.05,
      "orbit_speed": 3.0,
      "orbit_axis": [0, 1, 0],
      "orbit_phase": 45,
      "fullbright": true,
      "tint": [0.5, 1.0, 0.9]
    }
  ]
}
```

## Practical workflow tips

1. Start simple:
- `type`, `bone/target`, `rate`, `life`, `size`, `alpha`

2. Then add motion:
- `offset`, `spread`, `velocity`

3. Then refine visuals:
- `texture`, `tint`, `fullbright`, `light_percent`

4. Only then use advanced features:
- `motion=orbit`
- `trigger_mode=any`
- `on_animation`
- advanced visual-compat props

## Troubleshooting

### "Nothing appears"

Checklist:

- valid `type` (`minecraft:smoke`, etc.)
- `count > 0`
- `chance > 0`
- `alpha > 0` and `size > 0`
- trigger condition is actually happening
- reload packs with `F3 + T`

### "Trigger does not fire"

- confirm whether you are using `triggers` (object) or `trigger_*` (direct fields)
- if using multiple triggers, remember default is `ALL`
- test `trigger_mode=any`
- for `attacking`, you need a valid damageable target
- for `useItem`, you must be actively using an item (holding use)
- for `mining`, you need active mining state / aiming at a block

### "Custom texture does not show"

- test with full namespaced path
- check `.png`
- confirm file location under `assets/<namespace>/...`
- try explicit `textures/particle/...`

### "Emissive/brightness looks wrong"

- `fullbright` controls a lot of the final result
- `light_percent` can cap brightness (ex.: 50)
- `emissive_*` object fields in definitions are ignored (prefer `fullbright` / `light_percent` in JSON to reduce noise)
