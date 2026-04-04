<a name="idtop"></a>

<div align="center">
<table>
<tr>
<td align="center"><a href="Home">🏠</a></td>
<td align="center"><a href="#idtop">⬆️</a></td>
<td align="center"><a href="Home">⬅️</a></td>
<td align="center"><a href="Punchy!-Mod-Debug-Position-FR-FR">➡️</a></td>
</tr>
</table>
</div>

<a name="idtop"> </a>
# Guide de compatibilité des packs de ressources

Ce guide montre comment expédier le réglage Punchy dans un pack de ressources. Le pack se charge et se décharge avec Punchy, vous pouvez donc corriger la position des objets et des bras sans toucher à la configuration du mod.

## Où placer les fichiers compatibles
Dans votre pack de ressources :
 ```
your-resourcepack/
  pack.mcmeta
  assets/
    minecraft/
      punchy/
        compat/
          <any_name>.json
```
Punchy charge chaque JSON dans `assets/minecraft/punchy/compat/` .

## Charger l'ordre
Punchy applique le réglage dans cet ordre :
1. Paramètres par défaut du module
2. Votre configuration locale `config/punchy/punchy_tuning.json`
3. Compatibilité des fichiers à partir des packs de ressources

A l'intérieur de chaque fichier, l'ordre est le suivant :
1. `globalItem` et `globalArm`
2. `item` groupes
3. `itemSpecific`

Les couches ultérieures remplacent les précédentes.

## Flux de travail rapide avec l'outil de réglage
1. Exécutez `/punchy debugposition` .
2. Utilisez les touches de réglage pour déplacer les objets et les bras.
3. Appuyez sur `F6` pour enregistrer.
4. Copiez depuis `config/punchy/creator_tuning_helper.json` dans votre fichier compat.

Remarque
 `creator_tuning_helper.json` exporte uniquement `item` et `itemSpecific` .
Si vous modifiez `armMesh` , copiez-le depuis `config/punchy/punchy_tuning.json` .

## Présentation de la structure JSON
Clés de niveau supérieur :
*`customGroups`
* `globalItem` , `globalArm`
* `item`
* `emptyHand`
* `itemSpecific`
* `armMesh`

### Groupes personnalisés
Utilisez des alias que vous pouvez réutiliser dans `item` .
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

### Réglage global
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

### Réglage du groupe
S'applique à un ToolKind ou à un nom de groupe personnalisé.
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

### Réglage spécifique à un objet
S'applique à un identifiant d'article.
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

### Les mains vides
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

### Filet de bras
Déplace uniquement le maillage du bras Punchy. Cela ne déplace pas l'élément.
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

Transformations d'objets
* `scale` , `offX` , `offY` , `offZ`
* `rotX` , `rotY` , `rotZ`
* `pivotX` , `pivotY` , `pivotZ`
* `physics` peut être défini par côté

Le bras se transforme
* `scale` , `offX` , `offY` , `offZ`
* `rotX` , `rotY` , `rotZ`
* `pivot` est ignoré pour les armes

## Options physiques
Vous pouvez définir la physique sur un groupe ou un élément spécifique.
La valeur peut être :
* Une chaîne comme `FULL_PENDULUM`
* Un objet avec `name` et des champs de réglage
* Une liste d'objets. Punchy utilise le premier valide

Domaines de physique
* `name` l'un des `NONE` , `FULL_PENDULUM` , `FORWARD_PENDULUM`
* `limitDeg` , `limitDegUp` , `limitDegDown` , `force` , `speed` , `cameraSens` , `gravity` , `motionSens` , `invert` , `handSpace` , `enableCreaturePhysics`

Remarques
* `limitDegUp` et `limitDegDown` vous permettent de fixer le pas de haut en bas.
* `handSpace: true` applique le pendule avant les rotations des éléments.
* `enableCreaturePhysics: false` désactive le mouvement à l'intérieur des seaux de créatures.

## Listes de types d'outils
Règles de blocage
* Les blocs de cube complets utilisent toujours `FULL_BLOCK` .
* D'autres blocs peuvent utiliser `BUILDING_BLOCKS` , `COLORED_BLOCKS` , `NATURAL_BLOCKS` ou `FUNCTIONAL_BLOCKS` si la balise vanilla correspond.
* Si rien ne correspond, Punchy utilise `BLOCK` .

Types d'éléments pour `item` et `itemSpecific.kind`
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
* `armKind` permet à un élément d'utiliser une logique de bras différente de celle de son type d'élément.
* `armTransforms` déplace le bras et l'objet le suit.
* Utilisez `F3 + T` pour recharger les packs de ressources après avoir modifié JSON.
* Les animations personnalisées sont définies dans `customAnimation` et décrites dans le guide d'animation.
* `customGroups` peut être défini dans n'importe quel fichier compat et utilisé dans un autre.