<a name="idtop"></a>

<div align="center">
<table>
<tr>
<td align="center"><a href="Home">🏠</a></td>
<td align="center"><a href="#idtop">⬆️</a></td>
<td align="center"><a href="Bucket-Creatures-Physics-Wiki-Model-Parts-EN-US">⬅️</a></td>
<td align="center"><a href="Model-Parts-Particle-System-EN-US">➡️</a></td>
</tr>
</table>
</div>

Detailed guide for Punchy's Model Parts API (Bedrock-like items), focused on:

- `definitions` (main JSON)
- `geo` (Bedrock model)
- `animations` (Bedrock clips)
- `modelPartsAnimation` (clip selection by state/trigger)
- per-bone textures / texture animation
- per-bone emissive
- physics hooks / special bones
- particles declared in `definition` (JSON)
- integration with `compat`

This document describes the public JSON authoring API (low-code) for Model Parts / Bedrock Items.
The focus here is resource-pack configuration (props, formats, examples, and expected behavior), centered on public API behavior and JSON authoring.
Model Parts is easier to think about as a 4-layer low-code JSON API:

1. `definition` chooses item(s), geo, texture, animations and behavior
2. `geo` defines bones/cubes (Bedrock model)
3. `animations` defines clips (rotation/position/scale)
4. `modelPartsAnimation` decides which clip should play in each state (idle, use, mining, falling, etc.)

In practice, the system applies:

- display transform
- bone animation
- per-bone textures
- per-bone emissive
- physics feedback (axolotl/puffer)
- particles from `definition`

## Where the mod looks for files

The system loads `definitions` from any namespace, as long as the path is:

- `punchy/model_parts_items/definitions/*.json`

Common resource pack example:

- `assets/minecraft/punchy/model_parts_items/definitions/bucket_milk.json`

`geo` and `animations` are referenced by `Identifier` inside the `definition`.

## Usage overview

In normal use, the flow is:

1. the resource pack provides `definition`, `geo`, and `animations`
2. the `definition` references the files and configures behavior
3. `modelPartsAnimation` selects clips by state/trigger
4. the system applies animation, textures, emissive, and particles from the configuration

## Recommended folder structure (resource pack)

```txt
assets/<namespace>/punchy/model_parts_items/
  definitions/
    my_item.json
  geo/
    my_item.geo.json
  animations/
    my_item.animation.json
  textures/
    base.png
    water.png
    glow.png
```

## `definition` (main JSON)

The `definition` is the main file of the Model Parts API.

### Required fields (in practice)

For a `definition` to be valid, the API requires:

- `items` (or `item`)
- `geo`
- `texture`

If any of these is missing, the `definition` is discarded.

### Supported top-level fields (1.21.11)

## Item identification and matching

- `items`: array of items/tags
- `item`: single string (simple alias)
- `customName`: exact custom name match (case-insensitive)
- `name`: alias for `customName`

## Main file references

- `geo`: `.geo.json` file `Identifier`
- `texture`: base texture (normalized automatically)
- `animations`: array of `.animation.json` files
- `animation`: single string (alias)

## Model Parts animation (clip selection)

- `modelPartsAnimation`: array of entries (`CustomAnimationEntry`)

## Display / render / behavior

- `display`: per-hand transforms (item-display-like keys)
- `physicsFeedback`: physics feedback (axolotl)
- `fallingFeedBack`: legacy alias (typo supported)
- `fallingFeedback`: legacy alias
- `disable_sprint_lateral_tilt`
- `keep_arm_tuning`
- `keep_trigger_arm_tuning`
- `keep_arm_tuning_l`
- `keep_arm_tuning_r`

Keep-arm-tuning precedence:

- `keep_arm_tuning_l` controls only the left arm
- `keep_arm_tuning_r` controls only the right arm
- `keep_trigger_arm_tuning` keeps tuning only on the arm that triggered the animation
- `keep_arm_tuning` works as the general fallback when side-specific fields are not set

## Per-bone texture and emissive

- `bone_textures`
- `texture_anim`
- `bone_texture_anim`
- `bone_emission`
- `bone_mirror`

## Special bones / pipeline controls

- `disable_physics_bones`
- `disable_pendulum_bones` (alias)
- `camera_transparent_bones`
- `inside_visible_bones` (alias)

## Particles in definition (JSON)

- `particle`
- `particles`
- `particle_effects`
- `particle_emission`
- `particleEmission`

## Minimal definition example

```json
{
  "items": ["minecraft:water_bucket"],
  "geo": "minecraft:punchy/model_parts_items/geo/bucket_water.geo.json",
  "texture": "minecraft:punchy/model_parts_items/textures/baldes"
}
```

## Item matching (`items` / `item`)

A `definition` can be applied by:

- direct item id: `"minecraft:water_bucket"`
- tag: `"#c:bucket"` (or any valid tag)

Example:

```json
{
  "items": [
    "minecraft:cod_bucket",
    "#minecraft:fishes"
  ],
  "geo": "minecraft:punchy/model_parts_items/geo/bucket_cod.geo.json",
  "texture": "minecraft:punchy/model_parts_items/textures/baldes"
}
```

### How matching works (important detail)

- if any `definition` for that item has `customName`, the system prioritizes named definitions
- if named definitions exist for the item and none matches the current custom name, rendering may be blocked (even if a generic definition exists)

This is useful for:

- custom-name variants
- special skins without CMD

## `customName` / `name`

Comparison rules:

- uses item `CUSTOM_NAME`
- case-insensitive comparison
- trims surrounding whitespace

Example:

```json
{
  "items": ["minecraft:bucket"],
  "customName": "Bucket of Stars",
  "geo": "minecraft:meupack/punchy/model_parts_items/geo/bucket_stars.geo.json",
  "texture": "minecraft:meupack/punchy/model_parts_items/textures/bucket_stars"
}
```

## `texture` (base texture) and normalization

The API normalizes `texture` automatically:

- if it starts with `punchy/model_parts_items/textures/`, it only ensures `.png`
- otherwise it prefixes `textures/` and ensures `.png`

Equivalent in practice:

- `minecraft:punchy/model_parts_items/textures/baldes`
- `minecraft:punchy/model_parts_items/textures/baldes.png`

## `animations` / `animation`

Accepted:

- `animations`: array of `.animation.json` files
- `animation`: single string

Loaded clips are registered with 2 keys:

- `name` (ex.: `idle_axo`)
- `namespace:name` (ex.: `minecraft:idle_axo`)

This allows `modelPartsAnimation` to reference clips with or without namespace.

## `display` (per-hand display transform)

Format:

```json
{
  "display": {
    "thirdperson_righthand": {
      "rotation": [70, 0, 0],
      "translation": [0, 1.5, -1.75],
      "scale": [0.6, 0.6, 0.6]
    },
    "thirdperson_lefthand": {
      "rotation": [70, 0, 0],
      "translation": [0, 1.5, -1.75],
      "scale": [0.6, 0.6, 0.6]
    }
  }
}
```

### Keys accepted by the API

For each hand, the definition tries:

- `thirdperson_righthand` (fallback to `firstperson_righthand`)
- `thirdperson_lefthand` (fallback to `firstperson_lefthand`)

Note:

- what actually matters to the Model Parts renderer is `definition.display`
- `item_display_transforms` inside `.geo.json` (common in Bedrock exports) is not used by this system

If `display` is not defined:

- renderer falls back to vanilla item transform (`FIRST_PERSON_LEFT/RIGHT_HAND`)

## `modelPartsAnimation` (clip selection by state)

This is the core of the Model Parts animation API.

Each `modelPartsAnimation` entry uses the same `CustomAnimationEntry` structure (from the custom animation system), including:

- `type`
- `name` / `animation` / `var_1` (clip name)
- `keep_looping`
- `skip_blend_in`
- `skip_blend_out`
- `loop_speed_max`
- `loop_speed_ramp`
- `isJavaBlock`
- `disable_swim_animation`
- `disable_walk_on_water_animation`
- `disable_rain_dry_out`
- `disable_physics_bones` / `disable_pendulum_bones`
- world triggers (`in_water`, `inside_water`, `block_detection`, `weather_detection`, `time_detection`, `biome_detection`)
- local `items` filter per entry

### Real example (Refined Buckets - simplified)

```json
{
  "modelPartsAnimation": [
    {
      "type": "idle",
      "name": "idle_axo"
    },
    {
      "type": "falling",
      "name": "falling_puffer",
      "keep_looping": "falling_puffer_loop",
      "in_water": false
    }
  ]
}
```

### How clip name is resolved (order)

For each entry:

1. `animation`
2. `name`
3. `var_1`

Then system tries:

1. `clipName_<left|right>` (ex.: `idle_axo_left`)
2. `clipName`

### Common `type` values used by system

Types naturally used by state machines / system:

- `idle`
- `useItem`
- `useDrink`
- `useEat`
- `mining`
- `falling`
- `hand_in`
- `hand_out`

Notes:

- `type` is normalized (lowercase + removes `_`, `-`, spaces)
- `in_water` is treated as an `idle` variant (compat behavior)

Equivalent examples:

- `"useDrink"`
- `"use_drink"`
- `"use-drink"`

### `keep_looping` (intro + loop)

Useful pattern for 2-phase animations:

- `name` clip plays once (intro)
- when it ends, system switches to `keep_looping` clip in loop

Example:

```json
{
  "modelPartsAnimation": [
    {
      "type": "falling",
      "name": "falling_intro",
      "keep_looping": "falling_loop"
    }
  ]
}
```

system detail:

- `keep_looping` uses a small trigger grace window (`KEEP_LOOP_FALSE_GRACE_TICKS`) to avoid flicker

### Blend flags

- `skip_blend_in`: cuts/zeros blend-in
- `skip_blend_out`: cuts/zeros blend-out

Common use:

- instant reactions (`falling`, `useDrink`)
- avoiding ghosting between very different clips

## World triggers in `modelPartsAnimation`

`modelPartsAnimation` entries support world triggers (same shape as custom animations).

### 1) Water

- `in_water`: water contact (robust check; samples around player)
- `inside_water`: eyes in water (with grace ticks when `true`)

Example:

```json
{
  "modelPartsAnimation": [
    {
      "type": "idle",
      "name": "idle_underwater",
      "inside_water": true
    }
  ]
}
```

### 2) Weather (`weather_detection`)

Fields:

- `raining`
- `thundering`
- `clear`

Example:

```json
{
  "modelPartsAnimation": [
    {
      "type": "idle",
      "name": "idle_rain",
      "keep_looping": "idle_rain_loop",
      "weather_detection": {
        "raining": true
      }
    }
  ]
}
```

system detail:

- `raining=true` uses grace ticks to reduce flicker when rain stops/toggles

### 3) Time (`time_detection`)

Fields:

- `min`
- `max`
- `range` (`[min, max]`)

Supports ranges that cross midnight.

Example:

```json
{
  "modelPartsAnimation": [
    {
      "type": "idle",
      "name": "idle_night",
      "time_detection": {
        "range": [13000, 23000]
      }
    }
  ]
}
```

### 4) Block (`block_detection`)

Fields:

- `block` (single string)
- `blocks` (list)
- `radius`
- `offsetX`
- `offsetY`
- `offsetZ`

Accepts item ids and tags (`#tag`).

Example:

```json
{
  "modelPartsAnimation": [
    {
      "type": "idle",
      "name": "idle_on_sand",
      "block_detection": {
        "blocks": ["minecraft:sand", "#minecraft:sand"],
        "radius": 1,
        "offsetY": -1
      }
    }
  ]
}
```

### 5) Biome (`biome_detection`)

Fields:

- `biome` (single string)
- `biomes` (list)
- `radius`
- `offsetX`
- `offsetY`
- `offsetZ`

Accepts biome ids and tags (`#tag`).

Example (similar to Refined Buckets):

```json
{
  "modelPartsAnimation": [
    {
      "type": "idle",
      "name": "idle_cold",
      "inside_water": false,
      "biome_detection": {
        "biomes": [
          "minecraft:snowy_plains",
          "minecraft:ice_spikes"
        ],
        "radius": 2,
        "offsetY": 0
      }
    }
  ]
}
```

### Priority between entries

When multiple entries of the same `type` match:

- system prioritizes the one with higher world-trigger specificity
- specificity counts how many of these fields exist:
- `in_water`
- `inside_water`
- `block_detection`
- `weather_detection`
- `time_detection`
- `biome_detection`

If tied, array order may affect which one behaves as fallback.

## `geo` (Bedrock geometry) - real support in 1.21.11

The system supports a practical subset of Bedrock geometry.

### Expected structure

- root with `minecraft:geometry` (array)
- only the first element is used
- must have `bones`

### Texture dimensions

Read from:

1. `description.texture_width` / `description.texture_height`
2. legacy fallback: root `texture_width` / `texture_height`

### Supported `bones`

Used bone fields:

- `name`
- `parent`
- `pivot`
- `rotation`
- `cubes`

### Supported `cubes`

Used cube fields:

- `origin`
- `size`
- `inflate`
- `mirror`
- `pivot` (per-cube pivot)
- `rotation` (per-cube rotation)
- `uv`

### Supported UV (2 formats)

1. Simple UV (classic Bedrock):

```json
"uv": [0, 0]
```

2. Per-face UV:

```json
"uv": {
  "north": { "uv": [0, 0], "uv_size": [4, 4] },
  "south": { "uv": [4, 0], "uv_size": [4, 4] },
  "up":    { "uv": [0, 4], "uv_size": [4, 4], "uv_rotation": 90 }
}
```

In per-face UV, system uses:

- `uv`
- `uv_size`
- `uv_rotation` (or alias `rotation`)

### Bedrock -> Punchy compatibility notes

system converts/mirrors coordinates/rotations to system space:

- X position is mirrored
- X and Y rotations are mirrored (during geo/animation import)

Practical summary:

- Bedrock-exported files usually work
- but fine tuning may still require tests because of mirroring / left-hand behavior

### What is usually ignored / not used

Common Bedrock file fields this system does not use directly:

- `item_display_transforms` inside `.geo.json`
- editor metadata
- more advanced Bedrock features outside `bones/cubes/uv`

Use `definition.display` for item display transforms.

## `animations` (`*.animation.json`) - real support in 1.21.11

Animation system accepts Bedrock-style format with some adaptations.

### Expected structure

```json
{
  "format_version": "1.8.0",
  "animations": {
    "idle_axo": {
      "animation_length": 2.0,
      "loop": true,
      "bones": { ... }
    }
  }
}
```

### Supported clip-level fields

- `animation_length`
- `loop`

`loop` accepts:

- boolean (`true` / `false`)
- string (`"true"`, `"false"`)
- special string: `"hold_on_last_frame"`

When `loop = "hold_on_last_frame"`:

- clip does not loop
- holds on the last frame

### Supported bone tracks

In `animations.<clip>.bones.<bone>`:

- `rotation`
- `position`
- `scale`

Each one can be:

1. fixed array (applies at `0.0`)
2. keyframe object with time keys (`"0.0"`, `"0.5"`, etc.)

### Supported keyframe values

system accepts:

- simple array: `[x, y, z]`
- object with `post`
- object with `vector`
- object with `pre`

Example (works):

```json
"position": {
  "0.0": { "post": [0, 0, 0], "lerp_mode": "catmullrom" },
  "0.5": { "post": [0, 1, 0], "lerp_mode": "catmullrom" }
}
```

### Important limitation: `lerp_mode`

system:

- accepts the object
- but currently ignores `lerp_mode`
- and creates keyframes with `"linear"` interpolation

If you export `catmullrom`, it accepts, but system does not use that curve in `1.21.11`.

### Expressions in animations (strings)

`position` / `rotation` / `scale` components can be:

- number
- numeric string (`"1.25"`)
- expression compilable by `AnimationExpression`

Example (depending on your use case):

```json
"rotation": {
  "0.0": ["0", "0", "0"],
  "0.5": ["query.anim_time * 10", 0, 0]
}
```

Notes:

- if string does not compile as expression, system tries numeric accept
- if both fail, it falls back to `0`

## Timeline in animation files (effects)

system still accepts `timeline` and collects string effects by time.

Version note for `1.21.11`:

- timeline particles from `.animation` are disabled
- JSON `on_animation` in definition particles is the main source

Practical summary:

- `timeline` may exist in the file
- but for particles, prefer `particles` in `definition` + `on_animation`

## `bone_textures` (per-bone texture)

Lets you swap textures per bone without replacing the whole base texture.

### Accepted formats

### 1) Object (map)

```json
{
  "bone_textures": {
    "water": "minecraft:punchy/model_parts_items/textures/water",
    "fish": "minecraft:punchy/model_parts_items/textures/axos"
  }
}
```

### 2) Array (used a lot in examples)

```json
{
  "bone_textures": [
    {
      "texture": "minecraft:punchy/model_parts_items/textures/water",
      "bones": ["water"]
    },
    {
      "texture": "minecraft:punchy/model_parts_items/textures/baldes",
      "bones": ["bucket", "handle"]
    }
  ]
}
```

### How it resolves in renderer

- each bone uses its mapped texture (if defined)
- otherwise it inherits / falls back through hierarchy to base texture
- renderer resolves per-bone texture considering hierarchy

## `texture_anim` and `bone_texture_anim` (vertical strip texture animation)

These fields animate textures by frame (ex.: water, lava).

### `texture_anim` (global default)

Applies as default for bones/textures (when valid):

- `frames`
- `frametime`
- `frame_height`

### `bone_texture_anim` (per-bone override)

Same format, but per bone:

```json
{
  "bone_texture_anim": {
    "water": {
      "frames": 32,
      "frametime": 2,
      "frame_height": 16
    }
  }
}
```

### Important system rules

For animation to work, renderer validates:

- `frames > 1`
- `frametime > 0`
- real loaded texture size
- `texturePixelHeight == frame_height * frames`

If height does not match, texture animation is ignored.

This avoids broken UV animation.

## `bone_emission` (per-bone emissive)

Controls glow/emissive per bone (separate from particles).

### Format

```json
{
  "bone_emission": {
    "lava": 100,
    "strength": 100,
    "blur": false,
    "clamp": true
  }
}
```

### Special keys

- `strength` (aliases: `intensity`, `brightness`) -> global scale `0..100`
- `blur` -> emissive blur
- `clamp` -> emissive render-layer clamp

### Bone keys

Any other numeric key is treated as a bone intensity:

- `0..100`

Behavior:

- `1..15`: base glow
- `> 15`: extra glow

## `bone_mirror` (animation import mirroring override)

Importer already applies Bedrock -> system mirroring.

`bone_mirror` exists to fix cases where a specific bone should keep/remove part of that mirroring.

### Accepted formats

### 1) Simple boolean

```json
{
  "bone_mirror": {
    "meu_bone": false
  }
}
```

### 2) Per-aspect object

```json
{
  "bone_mirror": {
    "meu_bone": {
      "position": false,
      "rotation": true
    }
  }
}
```

Note:

- `false` on `position` / `rotation` makes system "undo" part of the mirroring applied during import
- this is a fine-tuning tool; only use it when a bone is mirrored incorrectly

## `disable_physics_bones` / `disable_pendulum_bones`

List of bones that should not receive some item physics influence (pendulum/physics delta).

Can be defined:

- in `definition` (global for the item)
- in active `modelPartsAnimation` entry (dynamic per state)

Example:

```json
{
  "disable_pendulum_bones": ["fish"]
}
```

system detail:

- active `modelPartsAnimation` entry can override this behavior via `disable_physics_bones`

## `camera_transparent_bones` / `inside_visible_bones`

List of bones rendered with special transparency/visibility behavior when camera goes inside the model.

Example:

```json
{
  "camera_transparent_bones": ["inside", "water"]
}
```

system detail:

- hierarchy is considered (if an ancestor is listed, descendants may inherit behavior)

## `physicsFeedback` (and aliases)

Accepted fields:

- `physicsFeedback`
- `fallingFeedBack` (legacy typo)
- `fallingFeedback`

In `1.21.11`:

- this flag is used to enable physics feedback on axolotl-like models (`axolModel`)
- puffer has its own dedicated state/pipeline integration in renderer

Real example (`Refined Buckets`):

```json
{
  "items": ["minecraft:pufferfish_bucket"],
  "physicsFeedback": true,
  "geo": "minecraft:punchy/model_parts_items/geo/bucket_puffer.geo.json",
  "texture": "minecraft:punchy/model_parts_items/textures/baldes"
}
```

## Particles in Model Parts `definition` (JSON) [recommended]

Model Parts supports particles declared directly in the `definition`, using the same fields documented in the particle doc.

Accepted top-level particle fields:

- `particle`
- `particles`
- `particle_effects`
- `particle_emission`
- `particleEmission`

### Current recommendation (1.21.11)

Use particles via `definition` + `on_animation` (JSON), because:

- timeline particles in `.animation` are disabled in current system

### Example: water glow on `water` bone

```json
{
  "items": ["minecraft:water_bucket"],
  "geo": "minecraft:punchy/model_parts_items/geo/bucket_water.geo.json",
  "texture": "minecraft:punchy/model_parts_items/textures/baldes",
  "bone_textures": [
    {
      "texture": "minecraft:punchy/model_parts_items/textures/water",
      "bones": ["water"]
    }
  ],
  "particles": [
    {
      "type": "minecraft:end_rod",
      "bone": "water",
      "rate": 6,
      "life": 0.8,
      "size": 0.02,
      "size_end": 0.0,
      "alpha": 0.8,
      "alpha_end": 0.0,
      "fullbright": true,
      "tint": [0.45, 0.85, 1.0]
    }
  ]
}
```

### Example: burst at animation timing (`on_animation`)

```json
{
  "items": ["minecraft:milk_bucket"],
  "geo": "minecraft:punchy/model_parts_items/geo/bucket_milk.geo.json",
  "texture": "minecraft:punchy/model_parts_items/textures/baldes",
  "animations": [
    "minecraft:punchy/model_parts_items/animations/bucket_milk.animation.json"
  ],
  "particles": [
    {
      "type": "minecraft:crit",
      "bone": "milk",
      "count": 10,
      "chance": 1.0,
      "spread": [0.03, 0.03, 0.03],
      "on_animation": {
        "name": "drink_milk",
        "timecode": 1.58
      }
    }
  ]
}
```

### Example: particle with world trigger

```json
{
  "particles": [
    {
      "type": "minecraft:splash",
      "bone": "water",
      "rate": 8,
      "triggers": {
        "swimming": true
      }
    }
  ]
}
```

Note:

- particle `triggers` are evaluated by the particle system
- this is separate from `modelPartsAnimation` triggers

## `compat` + Model Parts (how they work together)

Model Parts does not replace `compat`; they complement each other.

Typical usage (as in `Refined Buckets`):

- `compat.json` handles:
- item/arm transforms
- physics (pendulum / creature physics)
- arm customAnimation (not Bedrock model clip selection)

- `definition` handles:
- geo/texture/animations for Model Parts
- `modelPartsAnimation` (model clips)
- per-bone textures / emissive / particles

### Practical rule

Use `compat` for "how the hand holds the item".

Use `definition` for "how the 3D item model behaves".

## Full example (simplified)

```json
{
  "items": ["minecraft:milk_bucket"],
  "geo": "minecraft:punchy/model_parts_items/geo/bucket_milk.geo.json",
  "texture": "minecraft:punchy/model_parts_items/textures/baldes",
  "animations": [
    "minecraft:punchy/model_parts_items/animations/bucket_milk.animation.json"
  ],

  "bone_textures": [
    {
      "texture": "minecraft:punchy/model_parts_items/textures/baldes",
      "bones": ["handle", "outside", "bottom", "inside", "top"]
    },
    {
      "texture": "minecraft:punchy/model_parts_items/textures/milk",
      "bones": ["milk"]
    }
  ],

  "bone_texture_anim": {
    "milk": {
      "frames": 32,
      "frametime": 2,
      "frame_height": 16
    }
  },

  "modelPartsAnimation": [
    {
      "type": "idle",
      "name": "idle_axo",
      "disable_walk_on_water_animation": true,
      "disable_rain_dry_out": true
    },
    {
      "type": "useDrink",
      "name": "drink_milk",
      "skip_blend_in": true,
      "skip_blend_out": true
    }
  ],

  "particles": [
    {
      "type": "minecraft:cloud",
      "bone": "milk",
      "on_animation": {
        "name": "drink_milk",
        "timecode": 1.4
      },
      "count": 4,
      "spread": [0.02, 0.02, 0.02],
      "alpha": 0.8,
      "alpha_end": 0.0
    }
  ]
}
```

## Troubleshooting (Model Parts)

### "Nothing renders"

Checklist:

- `items` / `item` present
- valid `geo`
- valid `texture`
- file is under `assets/<ns>/punchy/model_parts_items/definitions/*.json`
- pack reloaded (`F3 + T`)

### "Model appears, but no animation"

- `animations` points to correct file
- clip exists in animation file
- `modelPartsAnimation` has a `type` system actually uses (`idle`, `useItem`, `useDrink`, `mining`, `falling`, etc.)
- clip name exists in `name` / `animation` / `var_1`

### "Animation exists, but clip does not play"

- for left hand, test both `_left` suffix and unsuffixed clip
- check entry triggers (`inside_water`, `weather_detection`, etc.)
- check local `items` filter inside the entry (if used)

### "Animated texture does not animate"

- check `frames`, `frametime`, `frame_height`
- check actual texture height: must match `frame_height * frames`
- check the bone is mapped in `bone_textures` / `bone_texture_anim`

### "Animation-timed particle does not trigger"

- use `particles` in `definition`, not timeline in `.animation` (timeline particles disabled in `1.21.11`)
- check `on_animation.name` against actual clip name
- check `timecode`
- test without trigger first (`rate`) to validate spawn/base

### "Geo display transform does not apply"

- `item_display_transforms` in `.geo` is common in exporters, but this system uses `definition.display`
- if `display` is absent, renderer uses vanilla transform

## Limitations and important behavior (1.21.11)

- Timeline particles in `.animation` are disabled in current system.
- `lerp_mode` in Bedrock keyframes is ignored (system uses linear on imported keyframes).
- `definition.display` is the official display-transform path for Model Parts renderer.
- Invalid `definition` (missing `items`, `geo`, or `texture`) is discarded silently.
- Unknown keys are often ignored silently.

