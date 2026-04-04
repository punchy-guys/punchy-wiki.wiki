<a name="idtop"></a>

<div align="center">
<table>
<tr>
<td align="center"><a href="Home">🏠</a></td>
<td align="center"><a href="#idtop">⬆️</a></td>
<td align="center"><a href="Punchy!-Mod-Debug-Position-FR-FR">⬅️</a></td>
<td align="center"><a href="Punchy!-Model-Parts-Guide-FR-FR">➡️</a></td>
</tr>
</table>
</div>

<a name="idtop"> </a>
## Fichiers d'animation
Punchy charge ces fichiers.

Animations à la première personne
* Fichier de base `assets/punchy/animations/player.animation.json`
* Pack de fichiers `assets/minecraft/punchy/animations/*.animation.json`

Fusionner les règles
Punchy charge d'abord le fichier de base. Ensuite, il charge tous les fichiers du pack et les fusionne par nom de clip. Si un fichier ultérieur porte le même nom de clip, il remplace l'ancien.

Rechargez avec `F3 + T` après les modifications.

## Utilisation du modèle Punchy bb
C'est le flux simple. Vous obtiendrez le bbmodel et l'animation JSON par défaut de Punchy.

Téléchargements
 ```
https://github.com/punchy-mod/punchy-wiki/blob/main/player.animation.json
https://github.com/punchy-mod/punchy-wiki/blob/main/punchy-player.geo.bbmodel
```

notes du modèle bb
* `right_arm` et `left_arm` sont les principaux os qui contrôlent les bras du joueur dans le jeu et exécutent les animations.
* À l'intérieur d'eux, `itemgrip_right` et `itemgrip_left` sont utilisés pour attacher des éléments et les animer.
* Ces os envoient des données de position, de rotation et d'échelle aux maillages de bras et d'objets.
* Les cubes 3D du bbmodel ne sont que des guides visuels et ne sont pas utilisés dans le jeu.

1. Ouvrez le modèle Punchy bb dans Blockbench.
2. Modifiez ou créez vos animations.
3. Exportez vers `.animation.json` .
4. Mettez-le dans `assets/minecraft/punchy/animations/` à l'intérieur de votre pack.
5. Appelez le nom du clip dans `customAnimation` ou dans `default_animations` .
6. Rechargez avec `F3 + T` .

Remarques
* Gardez les mêmes noms d'os.
* Si un nom de clip existe déjà, votre fichier le remplace.

## entrées d'animation personnalisées
Vous pouvez utiliser `customAnimation` dans `item` , `itemSpecific` ou `emptyHand` .
Le champ `type` n'est pas sensible à la casse et ignore les espaces, les tirets et les traits de soulignement.

Types pris en charge
* `attack` utilise l'ordre combiné `var_1` , `var_2` , `var_3`
  * `critical_hit` en option pour les coups critiques
* `mining` utilise `name` ou `var_1` (version héritée)
* `mining_v2` utilise `start` , `looping` et `end` pour les phases d'animation
* `useItem` utilise `name` ou `var_1`
* `eating` utilise `start` , `looping` et `end` (facultatif `skip_blend_in` : vrai/faux)
* `drinking` utilise `start` , `looping` et `end` (facultatif `skip_blend_in` : vrai/faux)
* `spear_charge` utilise `stage_1` , `stage_2` et `stage_3`
* `hand_in` et `hand_out` jouent sur l'échange d'objets
* `falling_on_ground` fait une boucle en tombant au sol
* `falling_on_water` fait une boucle en tombant à l'eau, retombe au sol
* `inspect` joue sur la clé d'inspection
* `triggerable` joue sur une clé personnalisée
* `idle` est destiné aux modèles d'objets animés

Exemple
 ```json
{
  "itemSpecific": {
    "minecraft:lantern": {
      "customAnimation": [
        { "type": "attack", "var_1": "lantern_attack_1", "var_2": "lantern_attack_2", "critical_hit": "lantern_attack_crit" },
        { "type": "mining_v2", "start": "lantern_mine_start", "looping": "lantern_mine_loop", "end": "lantern_mine_end" },
        { "type": "useItem", "name": "lantern_use" },
        { "type": "hand_in", "name": "lantern_hand_in" },
        { "type": "hand_out", "name": "lantern_hand_out" },
        { "type": "falling_on_ground", "name": "lantern_fall_ground" },
        { "type": "falling_on_water", "name": "lantern_fall_water" },
        { "type": "inspect", "name": "lantern_inspect" },
        { "type": "triggerable", "name": "lantern_trigger", "key": "G" }
      ]
    }
  }
}
```

Remarques importantes
* `useItem` est le seul type d'utilisation valide.  `use` est ignoré.
* `loop_speed_max` et `loop_speed_ramp` fonctionnent uniquement sur les clips en boucle.
* Si le clip n'existe pas, Punchy utilise sa logique par défaut.
* Seule la première entrée de chaque type est utilisée, sauf `triggerable` qui correspond par clé.
* Pour le ciblage d'articles renommés dans `itemSpecific` , utilisez `renamed` et un suffixe de clé unique tel que `minecraft:totem_of_undying#patrick` .

## Animations par défaut (default_animations)
Vous pouvez définir des animations globales par défaut pour le lecteur directement dans le JSON, sans les préciser élément par élément. Celui-ci est placé à la racine du fichier compat :

```json
{
  "default_animations": [
    {
      "type": "mining_v2",
      "start": "new_punch_start",
      "looping": "new_punch_loop",
      "end": "new_punch_end"
    },
    {
      "type": "attack",
      "var_1": "new_punch_attack"
    },
    {
      "type": "eating",
      "skip_blend_in": true,
      "start": "eat_start",
      "looping": "eat_loop",
      "end": "eat_end"
    },
    {
      "type": "drinking",
      "skip_blend_in": true,
      "start": "drink_start",
      "looping": "drink_loop",
      "end": "drink_end"
    }
  ]
}
```

## Suffixes gauche et droit
Si vous ajoutez `_left` ou `_right` , Punchy utilise la main qui a déclenché l'action.
Si vous n'ajoutez pas de suffixes, il utilise `name` tel quel.
Si le clip choisi a `dual_handed` , il se joue à deux mains.

## Clés déclenchables
Exemples de clés valides
* `G` , `H` , `1` , `0`
* `F1` à `F25`
* `INSERT` , `HOME` , `PAGEUP` , `PAGEDOWN` , `END`
* `NUMPAD5` , `KP5` , `KEY.KEYPAD.5`

S'il existe plusieurs entrées déclenchables, Punchy utilise la première qui correspond à la clé.

## Attendez la dernière image
Vous pouvez définir `loop` sur `hold_on_last_frame` pour figer la dernière pose.

Exemple
 ```json
{
  "animations": {
    "shield_hold": {
      "loop": "hold_on_last_frame",
      "bones": {}
    }
  }
}
```

## Effets et chronologie
Punchy lit les effets de `effects` , `effect` , `events` , `event` et `timeline` .
Vous pouvez utiliser une chaîne, un tableau ou un objet. Utilisez des points-virgules pour séparer plusieurs effets dans une seule chaîne.

Effets courants
*`dual_handed`
* `sync_walk_arms` (à utiliser avec `dual_handed` pour garder les deux bras synchronisés pendant la marche/le sprint/le balancement piloté par la caméra, avec des mouvements plus légers)
*`disable_tuning`
*`disable_arm_tuning`
* `start_mesh_animation` , `loadstart` , `load_start`
* `left_switch_item_<id>` et `right_switch_item_<id>`
* `hide_left_switch_item` et `hide_right_switch_item`
*`hide_item`

Exemple de chronologie
 ```json
{
  "animations": {
    "swap_demo": {
      "timeline": {
        "0.2": "right_switch_item_minecraft:torch",
        "0.7": "hide_right_switch_item"
      }
    }
  }
}
```

Exemple de marche synchronisée à deux mains
 ```json
{
  "animations": {
    "inspect_dual_demo": {
      "timeline": {
        "0.0": "dual_handed;sync_walk_arms;"
      }
    }
  }
}
```

## Effets sonores
Vous pouvez ajouter `sound_effects` dans l'animation JSON.

Exemple
 ```json
{
  "animations": {
    "charge": {
      "sound_effects": {
        "0.0": "load_bow",
        "0.6": { "effect": "pancada_chaves" }
      }
    }
  }
}
```

Règles sonores
* Punchy lit `assets/punchy/sounds/animationssounds/<name>.ogg` .
* Si vous ajoutez de nouveaux noms de sons, incluez `assets/punchy/sounds.json` .json `.son` .