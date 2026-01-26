# Bahasa Indonesia: Punchy!-Model-Parts-Guide

(Translated content for Bahasa Indonesia)

<table align="center"><tr><!-- NAVIGATION BAR -->
        <td align="center"><!-- PREVIOUS PAGE -->
                <a href="Specific-Animation-&-More-Tuning-System-EN-US">
                <img height="30px" src="https://psop.uk/wi-l" alt="Previous page" title="Previous page"></a></td>
        <td align="center"><!-- HOME -->
                <a href="../Home">
                <img height="30px" src="https://psop.uk/wi-h" alt="Home" title="Home"></a></td>
        <td align="center"><!-- NEXT PAGE -->
                <a href="Punchy!-Resource-Pack-Models-and-Geo-Mapping-EN-US">
                <img height="30px" src="https://psop.uk/wi-r" alt="Next page" title="Next page"></a></td>
</tr></table>
<br>
# Punchy Model Parts Guide

Model Parts are normal item JSON models that Punchy renders when you hold an item. You can animate them if the bone names match your animation clips.

## Quick setup
### 1. Create a mapping file
Create a JSON file that ends with `rp_geo_map.json` inside:
```
assets/<namespace>/punchy/
```

### 2. Map the item to a model
Use `model` in the mapping entry.

Target format
* `namespace:item/<item_id>`
* Example `minecraft:item/end_crystal`

Model format
* Full id `mymod:models/item/end_crystal.json`
* Short id `mymod:item/end_crystal`

Example `rp_geo_map.json`:
```json
{
  "mappings": [
    {
      "target": "minecraft:item/end_crystal",
      "model": "minecraft:item/end_crystal"
    }
  ]
}
```

### 3. Create the model file
Put the model here:
```
assets/<namespace>/models/item/<model_name>.json
```

### 4. Add textures
Textures use the item atlas. Put them here:
```
assets/<namespace>/textures/item/
```

### 5. Reload
Press `F3 + T` in game.

## Model rules
* The model must include `elements` or it is ignored.
* `groups` become bones. If you do not use groups, element names become bones.
* `texture_size` is supported for non 16x16 textures.
* Uses the standard item atlas.

## Lighting options
Add these per `element` in the model JSON.

### light_emission
Range 0 to 17. Higher is brighter.

### world_light
If true, the element contributes to hand light for shaders.
This does not create real world light.

Example
```json
{
  "from": [1, 1, 1],
  "to": [3, 3, 3],
  "light_emission": 12,
  "world_light": true,
  "faces": { }
}
```

## Shader notes
* Hand light depends on Iris and a shader option like Dynamic Handlight.
* If shaders are off, `world_light` has no effect.
* `light_emission` still affects brightness.

## Troubleshooting
* Model not showing. Check the map file location and the model id.
* No animation. Bone names must match your animation clips.
* No hand light. Ensure at least one element has `world_light: true` and shaders are enabled.
