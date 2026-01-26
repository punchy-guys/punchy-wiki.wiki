# Bahasa Indonesia: Punchy!-Resource-Pack-Models-and-Geo-Mapping

(Translated content for Bahasa Indonesia)

<table align="center"><tr><!-- NAVIGATION BAR -->
        <td align="center"><!-- PREVIOUS PAGE -->
                <a href="Punchy!-Model-Parts-Guide-EN-US">
                <img height="30px" src="https://psop.uk/wi-l" alt="Previous page" title="Previous page"></a></td>
        <td align="center"><!-- HOME -->
                <a href="../Home">
                <img height="30px" src="https://psop.uk/wi-h" alt="Home" title="Home"></a></td>
        <td align="center"><!-- NEXT PAGE -->
                <a href="Home">
                <img height="30px" src="https://psop.uk/wi-r" alt="Next page" title="Next page"></a></td>
</tr></table>
<br>
# Resource Pack Models and Geo Mapping

This page covers Geo mapping only. For Model Parts, use the Model Parts guide.

## What this does
Punchy can map items to Bedrock geo models from your pack so they can be rendered and animated.

## Files and folders
Place files like this:
```
your-resourcepack/
  assets/
    <namespace>/
      punchy/
        rp_geo_map.json
      geo/
        my_item.geo.json
```

Notes
* The map file can have any name that ends with `rp_geo_map.json`.
* The file must be inside `assets/<namespace>/punchy/`.

## Mapping format
Use `geo` inside `mappings`.

Target format
* `namespace:item/<item_id>`
* Example `minecraft:item/diamond_sword`

Geo format
* Example `mymod:geo/diamond_sword.geo.json`

Example
```json
{
  "mappings": [
    {
      "target": "minecraft:item/diamond_sword",
      "geo": "mymod:geo/diamond_sword.geo.json"
    }
  ]
}
```

## Conditional mapping by enchant
You can swap the geo model when the item has an enchant.
Use `require_enchant` with the full id.

Order matters. Put the most specific entry first.

Example
```json
{
  "mappings": [
    {
      "target": "minecraft:item/diamond_sword",
      "geo": "mymod:geo/diamond_sword_fire.geo.json",
      "require_enchant": "minecraft:fire_aspect"
    },
    {
      "target": "minecraft:item/diamond_sword",
      "geo": "mymod:geo/diamond_sword.geo.json"
    }
  ]
}
```

## Animation tip
Use `customAnimation` in compat JSON to choose attack, mining, use, and idle clips.
Bone names in the model must match the clip bones.
