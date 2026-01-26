<a name="idtop"></a>
<table align="center"><tr><!-- NAVIGATION BAR -->
        <td align="center"><!-- PREVIOUS PAGE -->
                <a href="Home">
                <img height="30px" src="https://psop.uk/wi-l" alt="Previous page" title="Previous page"></a></td>
        <td align="center"><!-- HOME -->
                <a href="../Home">
                <img height="30px" src="https://psop.uk/wi-h" alt="Home" title="Home"></a></td>
        <td align="center"><!-- NEXT PAGE -->
                <a href="Punchy!-Mod-Debug-Position-FR-FR">
                <img height="30px" src="https://psop.uk/wi-r" alt="Next page" title="Next page"></a></td>
</tr></table>
<br>
# Guide de Compatibilité des Packs de Ressources

Ce guide montre comment inclure des réglages Punchy dans un pack de ressources. Le pack se charge et se décharge avec Punchy, vous pouvez donc corriger les positions des objets et des bras sans toucher à la configuration du mod.

## Où placer les fichiers de compatibilité
À l'intérieur de votre pack de ressources :
```
your-resourcepack/
  pack.mcmeta
  assets/
    minecraft/
      punchy/
        compat/
          <n_importe_quel_nom>.json
```
Punchy charge chaque fichier JSON à l'intérieur de `assets/minecraft/punchy/compat/`.

## Ordre de chargement
Punchy applique les réglages dans cet ordre :
1. Les valeurs par défaut du mod
2. Votre configuration locale `config/punchy/punchy_tuning.json`
3. Les fichiers de compatibilité des packs de ressources

À l'intérieur de chaque fichier, l'ordre est :
1. `globalItem` et `globalArm`
2. Groupes `item`
3. `itemSpecific`

Les couches ultérieures écrasent les précédentes.

## Flux de travail rapide avec l'outil de réglage
1. Exécutez `/punchy debugposition`.
2. Utilisez les touches de réglage pour déplacer les objets et les bras.
3. Appuyez sur `F6` pour sauvegarder.
4. Copiez depuis `config/punchy/creator_tuning_helper.json` vers votre fichier de compatibilité.

Note
`creator_tuning_helper.json` exporte uniquement `item` et `itemSpecific`.
Si vous modifiez `armMesh`, copiez-le depuis `config/punchy/punchy_tuning.json`.

## Aperçu de la structure JSON
Clés de niveau supérieur :
* `customGroups`
* `globalItem`, `globalArm`
* `item`
* `emptyHand`
* `itemSpecific`
* `armMesh`

### Groupes personnalisés (Custom groups)
Utilisez des alias que vous pouvez réutiliser dans `item`.
```json
{
  "customGroups": [
    {
      "name": "daggers",
      "items": [
        "bettercombat:iron_dagger",
        "bettercombat:gold_dagger"
      ]
    }
  ]
}
```

### Réglage global (Global tuning)
```json
{
  "globalItem": {
    "right": { "offY": -0.02 },
    "left": { "offY": -0.02 }
  },
  "globalArm": {
    "right": { "rotZ": 2.0 },
    "left": { "rotZ": -2.0 }
  }
}
```

### Réglage de groupe (Group tuning)
S'applique à un `ToolKind` ou à un nom de groupe personnalisé.
```json
{
  "item": {
    "SWORD": {
      "transforms": {
        "right": { "offY": -0.05, "rotZ": 8.0 },
        "left":  { "offY": -0.05, "rotZ": -8.0 }
      },
      "armTransforms": {
        "right": { "offX": 0.06 },
        "left":  { "offX": -0.06 }
      },
      "physics": {
        "name": "FORWARD_PENDULUM",
        "limitDeg": 25.0,
        "speed": 1.0
      }
    },
    "daggers": {
      "transforms": {
        "right": { "scale": 0.9 }
      }
    }
  }
}
```

### Réglage spécifique à l'objet (Item specific tuning)
S'applique à un ID d'objet unique.
```json
{
  "itemSpecific": {
    "minecraft:diamond_sword": {
      "kind": "SWORD",
      "armKind": "TRIDENT",
      "transforms": {
        "right": { "offY": -0.1 }
      },
      "armTransforms": {
        "right": { "rotZ": 35.0 }
      }
    }
  }
}
```

### Mains vides (Empty hands)
Utilisé lorsqu'une main est vide.
```json
{
  "emptyHand": {
    "armTransforms": {
      "right": { "rotZ": 3.0 },
      "left": { "rotZ": -3.0 }
    },
    "customAnimation": [
      { "type": "attack", "var_1": "punch_air_1", "var_2": "punch_air_2" }
    ]
  }
}
```

### Maillage du bras (Arm mesh)
Déplace uniquement le maillage du bras de Punchy. Cela ne déplace pas l'objet.
```json
{
  "armMesh": {
    "global": {
      "right": { "offX": 0.02 },
      "left": { "offX": -0.02 }
    }
  }
}
```

## Champs de pose
`transforms` et `armTransforms` utilisent ces champs.

Transformations d'objet
* `scale`, `offX`, `offY`, `offZ`
* `rotX`, `rotY`, `rotZ`
* `pivotX`, `pivotY`, `pivotZ`
* `physics` peut être défini par côté

Transformations de bras
* `scale`, `offX`, `offY`, `offZ`
* `rotX`, `rotY`, `rotZ`
* `pivot` est ignoré pour les bras

## Options de physique
Vous pouvez définir la physique sur un groupe ou un objet spécifique.
La valeur peut être :
* Une chaîne comme `FULL_PENDULUM`
* Un objet avec `name` et des champs de réglage
* Une liste d'objets. Punchy utilise le premier valide

Champs de physique
* `name` un parmi `NONE`, `FULL_PENDULUM`, `FORWARD_PENDULUM`
* `limitDeg`, `limitDegUp`, `limitDegDown`, `force`, `speed`, `cameraSens`, `gravity`, `motionSens`, `invert`, `handSpace`, `enableCreaturePhysics`

Notes
* `limitDegUp` et `limitDegDown` vous permettent de limiter l'inclinaison vers le haut et vers le bas.
* `handSpace: true` applique le pendule avant les rotations de l'objet.
* `enableCreaturePhysics: false` désactive le mouvement à l'intérieur des seaux de créatures.

## Listes de ToolKind
Règles de bloc
* Les blocs pleins utilisent toujours `FULL_BLOCK`.
* D'autres blocs peuvent utiliser `BUILDING_BLOCKS`, `COLORED_BLOCKS`, `NATURAL_BLOCKS`, ou `FUNCTIONAL_BLOCKS` si le tag vanilla correspond.
* Si rien ne correspond, Punchy utilise `BLOCK`.

Types d'objets pour `item` et `itemSpecific.kind`
```
AXE, PICKAXE, HOE, SWORD, SHOVEL, SHIELD, BLOCK, FULL_BLOCK, BUILDING_BLOCKS,
COLORED_BLOCKS, NATURAL_BLOCKS, FUNCTIONAL_BLOCKS, CHEST, TORCH, LANTERN,
FLOWER_PENDULUM, CREATURE_BUCKET, MINECART, BOAT, BUTTON_PLATE, TRAPDOOR,
BUCKET, CARPET, BED, BOW, ARROW, CROSSBOW, SPYGLASS, FLINT, FOOD, SHUBBA_DUCK,
MACE, SPEAR, TRIDENT, FISHING_ROD, REDSTONE, INGREDIENT
```

Types de bras pour `armKind`
```
AXE, PICKAXE, HOE, SWORD, SHOVEL, SHIELD, BLOCK, FULL_BLOCK, BUILDING_BLOCKS,
COLORED_BLOCKS, NATURAL_BLOCKS, FUNCTIONAL_BLOCKS, BLOCK_DOUBLE, FOOD, BOW,
BOW_DOUBLE, CROSSBOW, CROSSBOW_DOUBLE, SHUBBA_DUCK, MACE, SPEAR, TRIDENT,
TORCH, LANTERN, BOAT, BUTTON_PLATE, TRAPDOOR, CARPET, BED, ARROW, SPYGLASS,
FLINT, FISHING_ROD, REDSTONE, INGREDIENT, MINECART, CREATURE_BUCKET,
BUCKET, FLOWER_PENDULUM
```

## Notes communes
* `armKind` permet à un objet d'utiliser une logique de bras différente de son type d'objet.
* `armTransforms` déplace le bras et l'objet le suit.
* Utilisez `F3 + T` pour recharger les packs de ressources après avoir édité le JSON.
* Les animations personnalisées sont définies dans `customAnimation` et décrites dans le guide d'animation.
* `customGroups` peut être défini dans n'importe quel fichier de compatibilité et utilisé dans un autre.
