<a name="idtop"></a>

<div align="center">
<table>
<tr>
<td align="center"><a href="Home">🏠</a></td>
<td align="center"><a href="#idtop">⬆️</a></td>
<td align="center"><a href="Bucket-Creatures-Physics-Wiki-Model-Parts-FR-FR">⬅️</a></td>
<td align="center"><a href="Model-Parts-Particle-System-FR-FR">➡️</a></td>
</tr>
</table>
</div>

Guide détaillé de l'API Model Parts de Punchy (éléments de type Bedrock), axé sur :

- `definitions` (JSON principal)
- `geo` (modèle de substrat rocheux)
- `animations` (clips de substrat rocheux)
- `modelPartsAnimation` (sélection de clips par état/déclencheur)
- textures par os / animation de texture
- émissif par os
- crochets physiques / os spéciaux
- particules déclarées dans `definition` (JSON)
- intégration avec `compat`

Ce document décrit l'API de création JSON publique (low-code) pour les pièces de modèle/éléments de substrat rocheux.
L'accent est mis ici sur la configuration du pack de ressources (accessoires, formats, exemples et comportement attendu), centrée sur le comportement de l'API publique et la création JSON.
Model Parts est plus facile à considérer comme une API JSON low-code à 4 couches :

1. `definition` choisit les éléments, la géo, la texture, les animations et le comportement
2. `geo` définit les os/cubes (modèle Bedrock)
3. `animations` définit les clips (rotation/position/échelle)
4. `modelPartsAnimation` décide quel clip doit être lu dans chaque état (inactif, utilisation, exploitation minière, chute, etc.)

En pratique, le système s'applique :

- transformation d'affichage
- animation osseuse
- textures par os
- émissif par os
- feedback physique (axolotl/puffer)
- particules de `definition`

## Où le mod recherche les fichiers

Le système charge `definitions` à partir de n'importe quel espace de noms, à condition que le chemin soit :

-`punchy/model_parts_items/definitions/*.json`

Exemple de pack de ressources courant :

-`assets/minecraft/punchy/model_parts_items/definitions/bucket_milk.json`

`geo` et `animations` sont référencés par `Identifier` à l'intérieur du `definition` .

## Aperçu de l'utilisation

En utilisation normale, le débit est :

1. le pack de ressources fournit `definition` , `geo` et `animations`
2. le `definition` référence les fichiers et configure le comportement
3. `modelPartsAnimation` sélectionne les clips par état/déclencheur
4. le système applique l'animation, les textures, les émissions et les particules de la configuration

## Structure de dossiers recommandée (pack de ressources)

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

## `definition` (JSON principal)

Le `definition` est le fichier principal de l'API Model Parts.

### Champs obligatoires (en pratique)

Pour qu'un `definition` soit valide, l'API nécessite :

- `items` (ou `item` )
-`geo`
-`texture`

Si l’un de ces éléments manque, le `definition` est ignoré.

### Champs de niveau supérieur pris en charge (1.21.11)

## Identification et correspondance des articles

- `items` : tableau d'éléments/tags
- `item` : chaîne unique (alias simple)
- `customName` : correspondance exacte du nom personnalisé (insensible à la casse)
- `name` : alias de `customName`

## Références principales des fichiers

- `geo` : `.geo.json` fichier `Identifier`
- `texture` : texture de base (normalisée automatiquement)
- `animations` : tableau de fichiers `.animation.json`
- `animation` : chaîne unique (alias)

## Animation des pièces du modèle (sélection de clips)

- `modelPartsAnimation` : tableau d'entrées ( `CustomAnimationEntry` )

## Affichage/rendu/comportement

- `display` : transformations par main (touches de type affichage d'objet)
- `physicsFeedback` : feedback physique (axolotl)
- `fallingFeedBack` : alias hérité (faute de frappe prise en charge)
- `fallingFeedback` : alias hérité
-`disable_sprint_lateral_tilt`
-`keep_arm_tuning`
-`keep_trigger_arm_tuning`
-`keep_arm_tuning_l`
-`keep_arm_tuning_r`

Priorité de réglage du bras :

- `keep_arm_tuning_l` contrôle uniquement le bras gauche
- `keep_arm_tuning_r` contrôle uniquement le bras droit
- `keep_trigger_arm_tuning` continue de régler uniquement sur le bras qui a déclenché l'animation
- `keep_arm_tuning` fonctionne comme solution de secours générale lorsque les champs spécifiques à un côté ne sont pas définis

## Texture par os et émissive

-`bone_textures`
-`texture_anim`
-`bone_texture_anim`
-`bone_emission`
-`bone_mirror`

## Contrôles spéciaux des os/pipelines

-`disable_physics_bones`
- `disable_pendulum_bones` (alias)
-`camera_transparent_bones`
- `inside_visible_bones` (alias)

## Particules en définition (JSON)

-`particle`
-`particles`
-`particle_effects`
-`particle_emission`
-`particleEmission`

## Exemple de définition minimale

```json
{
  "items": ["minecraft:water_bucket"],
  "geo": "minecraft:punchy/model_parts_items/geo/bucket_water.geo.json",
  "texture": "minecraft:punchy/model_parts_items/textures/baldes"
}
```

## Élément correspondant ( `items` / `item` )

Un `definition` peut être appliqué par :

- identifiant d'article direct : `"minecraft:water_bucket"`
- tag : `"#c:bucket"` (ou tout tag valide)

Exemple:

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

### Comment fonctionne le matching (détail important)

- si un `definition` pour cet élément a `customName`, le système donne la priorité aux définitions nommées
- si des définitions nommées existent pour l'élément et qu'aucune ne correspond au nom personnalisé actuel, le rendu peut être bloqué (même si une définition générique existe)

Ceci est utile pour :

- variantes de noms personnalisés
- skins spéciaux sans CMD

## `customName` / `name`

Règles de comparaison :

- utilise l'article `CUSTOM_NAME`
- comparaison insensible à la casse
- coupe les espaces entourant

Exemple:

```json
{
  "items": ["minecraft:bucket"],
  "customName": "Bucket of Stars",
  "geo": "minecraft:meupack/punchy/model_parts_items/geo/bucket_stars.geo.json",
  "texture": "minecraft:meupack/punchy/model_parts_items/textures/bucket_stars"
}
```

## `texture` (texture de base) et normalisation

L'API normalise automatiquement `texture` :

- s'il commence par `punchy/model_parts_items/textures/` , il assure uniquement `.png`
- sinon il préfixe `textures/` et assure `.png`

Equivalent en pratique :

-`minecraft:punchy/model_parts_items/textures/baldes`
-`minecraft:punchy/model_parts_items/textures/baldes.png`

## `animations` / `animation`

Accepté:

- `animations` : tableau de fichiers `.animation.json`
- `animation` : chaîne unique

Les clips chargés sont enregistrés avec 2 clés :

- `name` (ex. : `idle_axo` )
- `namespace:name` (ex. : `minecraft:idle_axo` )

Cela permet à `modelPartsAnimation` de référencer des clips avec ou sans espace de noms.

## `display` (transformation d'affichage par main)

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

### Clés acceptées par l'API

Pour chaque main, la définition essaie :

- `thirdperson_righthand` (retour à `firstperson_righthand` )
- `thirdperson_lefthand` (retour à `firstperson_lefthand`)

Note:

- ce qui compte réellement pour le moteur de rendu Model Parts est `definition.display`
- `item_display_transforms` à l'intérieur de `.geo.json` (courant dans les exportations Bedrock) n'est pas utilisé par ce système

Si `display` n'est pas défini :

- le moteur de rendu revient à la transformation d'élément Vanilla ( `FIRST_PERSON_LEFT/RIGHT_HAND` )

## `modelPartsAnimation` (sélection de clips par état)

C'est le cœur de l'API d'animation des pièces de modèle.

Chaque entrée `modelPartsAnimation` utilise la même structure `CustomAnimationEntry` (du système d'animation personnalisé), notamment :

-`type`
- `name` / `animation` / `var_1` (nom du clip)
-`keep_looping`
-`skip_blend_in`
-`skip_blend_out`
-`loop_speed_max`
-`loop_speed_ramp`
-`isJavaBlock`
-`disable_swim_animation`
-`disable_walk_on_water_animation`
-`disable_rain_dry_out`
-`disable_physics_bones` / `disable_pendulum_bones`
- déclencheurs mondiaux ( `in_water` , `inside_water` , `block_detection` , `weather_detection` , `time_detection` , `biome_detection` )
- filtre local `items` par entrée

### Exemple réel (Seaux raffinés - simplifié)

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

### Comment le nom du clip est résolu (ordre)

Pour chaque entrée :

1. `animation`
2. `name`
3. `var_1`

Le système essaie ensuite :

1. `clipName_<left|right>` (ex. : `idle_axo_left` )
2. `clipName`

### Valeurs `type` communes utilisées par le système

Types naturellement utilisés par les machines/systèmes à états :

-`idle`
-`useItem`
-`useDrink`
-`useEat`
-`mining`
-`falling`
-`hand_in`
-`hand_out`

Remarques :

- `type` est normalisé (minuscules + supprime `_` , `-` , espaces)
- `in_water` est traité comme une variante `idle` (comportement compatible)

Exemples équivalents :

-`"useDrink"`
-`"use_drink"`
-`"use-drink"`

### `keep_looping` (intro + boucle)

Modèle utile pour les animations en 2 phases :

- Le clip `name` est lu une fois (intro)
- à la fin, le système passe au clip en boucle `keep_looping`

Exemple:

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

détail du système :

- `keep_looping` utilise une petite fenêtre de grâce de déclenchement ( `KEEP_LOOP_FALSE_GRACE_TICKS` ) pour éviter le scintillement

### Mélanger les drapeaux

- `skip_blend_in` : coupures/zéros blend-in
- `skip_blend_out` : fondu coupures/zéros

Utilisation courante :

- réactions instantanées ( `falling` , `useDrink` )
- éviter les images fantômes entre des clips très différents

## Déclencheurs mondiaux dans `modelPartsAnimation`

Les entrées `modelPartsAnimation` prennent en charge les déclencheurs mondiaux (même forme que les animations personnalisées).

### 1) Eau

- `in_water` : contact avec l'eau (vérification robuste ; prélèvements autour du joueur)
- `inside_water` : yeux dans l'eau (avec grâce tics quand `true` )

Exemple:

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

### 2) Météo ( `weather_detection` )

Champs :

-`raining`
-`thundering`
-`clear`

Exemple:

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

détail du système :

- `raining=true` utilise des graduations de grâce pour réduire le scintillement lorsque la pluie s'arrête/bascule

### 3) Heure ( `time_detection` )

Champs :

-`min`
-`max`
-`range` (`[min, max]`)

Prend en charge les plages qui dépassent minuit.

Exemple:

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

### 4) Bloquer ( `block_detection` )

Champs :

- `block` (chaîne unique)
- `blocks` (liste)
-`radius`
-`offsetX`
-`offsetY`
-`offsetZ`

Accepte les identifiants et les balises d'articles ( `#tag` ).

Exemple:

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

### 5) Biome ( `biome_detection` )

Champs :

- `biome` (chaîne unique)
- `biomes` (liste)
-`radius`
-`offsetX`
-`offsetY`
-`offsetZ`

Accepte les identifiants et les balises de biome ( `#tag` ).

Exemple (similaire aux seaux raffinés) :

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

### Priorité entre les entrées

Lorsque plusieurs entrées du même `type` correspondent :

- le système donne la priorité à celui qui a la plus grande spécificité de déclenchement mondial
- la spécificité compte combien de ces champs existent :
-`in_water`
-`inside_water`
-`block_detection`
-`weather_detection`
-`time_detection`
-`biome_detection`

En cas d'égalité, l'ordre du tableau peut affecter celui qui se comporte comme solution de repli.

## `geo` (Géométrie du substrat rocheux) - support réel dans la version 1.21.11

Le système prend en charge un sous-ensemble pratique de la géométrie du substrat rocheux.

### Structure attendue

- root avec `minecraft:geometry` (tableau)
- seul le premier élément est utilisé
- doit avoir `bones`

### Dimensions des textures

Lire sur :

1. `description.texture_width` / `description.texture_height`
2. solution de secours héritée : root `texture_width` / `texture_height`

### Pris en charge `bones`

Champs d'os utilisés :

-`name`
-`parent`
-`pivot`
-`rotation`
-`cubes`

### Pris en charge `cubes`

Champs de cube utilisés :

-`origin`
-`size`
-`inflate`
-`mirror`
- `pivot` (pivot par cube)
- `rotation` (rotation par cube)
-`uv`

### UV pris en charge (2 formats)

1. UV simple (Bedrock classique) :

```json
"uv": [0, 0]
```

2. UV par visage :

```json
"uv": {
  "north": { "uv": [0, 0], "uv_size": [4, 4] },
  "south": { "uv": [4, 0], "uv_size": [4, 4] },
  "up":    { "uv": [0, 4], "uv_size": [4, 4], "uv_rotation": 90 }
}
```

En UV per face, le système utilise :

-`uv`
-`uv_size`
- `uv_rotation` (ou alias `rotation` )

### Bedrock -> Notes de compatibilité percutantes

le système convertit/miroir les coordonnées/rotations dans l'espace système :

- La position X est reflétée
- Les rotations X et Y sont reflétées (lors de l'importation de géo/animation)

Résumé pratique :

- Les fichiers exportés par Bedrock fonctionnent généralement
- mais un réglage fin peut encore nécessiter des tests en raison du comportement de mise en miroir/de gauche

### Ce qui est habituellement ignoré/non utilisé

Champs courants des fichiers Bedrock que ce système n'utilise pas directement :

- `item_display_transforms` à l'intérieur de `.geo.json`
- métadonnées de l'éditeur
- fonctionnalités Bedrock plus avancées en dehors de `bones/cubes/uv`

Utilisez `definition.display` pour les transformations d'affichage des éléments.

## `animations` ( `*.animation.json` ) - vrai support dans la 1.21.11

Le système d'animation accepte le format de style Bedrock avec quelques adaptations.

### Structure attendue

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

### Champs pris en charge au niveau du clip

-`animation_length`
-`loop`

`loop` accepte :

- booléen ( `true` / `false` )
- chaîne ( `"true"` , `"false"` )
- chaîne spéciale : `"hold_on_last_frame"`

Lorsque `loop = "hold_on_last_frame"` :

- le clip ne boucle pas
- tient sur la dernière image

### Pistes d'os prises en charge

Dans `animations.<clip>.bones.<bone>` :

-`rotation`
-`position`
-`scale`

Chacun peut être :

1. tableau fixe (s'applique à `0.0` )
2. objet image clé avec clés temporelles ( `"0.0"` , `"0.5"` , etc.)

### Valeurs d'images clés prises en charge

le système accepte :

- tableau simple : `[x, y, z]`
- objet avec `post`
- objet avec `vector`
- objet avec `pre`

Exemple (travaux):

```json
"position": {
  "0.0": { "post": [0, 0, 0], "lerp_mode": "catmullrom" },
  "0.5": { "post": [0, 1, 0], "lerp_mode": "catmullrom" }
}
```

### Limitation importante : `lerp_mode`

système:

- accepte l'objet
- mais ignore actuellement `lerp_mode`
- et crée des images clés avec l'interpolation `"linear"`

Si vous exportez `catmullrom` , il accepte, mais le système n'utilise pas cette courbe dans `1.21.11` .

### Expressions dans les animations (chaînes)

Les composants `position` / `rotation` / `scale` peuvent être :

- numéro
- chaîne numérique ( `"1.25"` )
- expression compilable par `AnimationExpression`

Exemple (selon votre cas d'utilisation) :

```json
"rotation": {
  "0.0": ["0", "0", "0"],
  "0.5": ["query.anim_time * 10", 0, 0]
}
```

Remarques :

- si la chaîne n'est pas compilée en tant qu'expression, le système essaie d'accepter numériquement
- si les deux échouent, il revient à `0`

## Chronologie dans les fichiers d'animation (effets)

le système accepte toujours `timeline` et collecte les effets de chaîne par heure.

Note de version pour `1.21.11` :

- les particules de la chronologie de `.animation` sont désactivées
- JSON `on_animation` dans les particules de définition est la source principale

Résumé pratique :

- `timeline` peut exister dans le fichier
- mais pour les particules, préférez `particles` à `definition` + `on_animation`

## `bone_textures` (texture par os)

Vous permet d'échanger des textures par os sans remplacer toute la texture de base.

###Formats acceptés

### 1) Objet (carte)

```json
{
  "bone_textures": {
    "water": "minecraft:punchy/model_parts_items/textures/water",
    "fish": "minecraft:punchy/model_parts_items/textures/axos"
  }
}
```

### 2) Array (beaucoup utilisé dans les exemples)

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

### Comment cela se résout dans le moteur de rendu

- chaque os utilise sa texture cartographiée (si définie)
- sinon, il hérite/retombe dans la hiérarchie jusqu'à la texture de base
- Le moteur de rendu résout la texture par os en tenant compte de la hiérarchie

## `texture_anim` et `bone_texture_anim` (animation de texture de bande verticale)

Ces champs animent les textures par image (ex. : eau, lave).

### `texture_anim` (par défaut global)

S'applique par défaut aux os/textures (si valide) :

-`frames`
-`frametime`
-`frame_height`

### `bone_texture_anim` (remplacement par os)

Même format, mais par os :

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

### Règles système importantes

Pour que l'animation fonctionne, le moteur de rendu valide :

-`frames > 1`
-`frametime > 0`
- taille réelle de la texture chargée
-`texturePixelHeight == frame_height * frames`

Si la hauteur ne correspond pas, l'animation de texture est ignorée.

Cela évite une animation UV cassée.

## `bone_emission` (émissif par os)

Contrôle la lueur/l'émission par os (séparé des particules).

###Format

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

### Touches spéciales

- `strength` (alias : `intensity` , `brightness` ) -> échelle globale `0..100`
- `blur` -> flou émissif
- `clamp` -> pince de couche de rendu émissive

### Clés osseuses

Toute autre touche numérique est traitée comme une intensité osseuse :

-`0..100`

Comportement:

- `1..15` : lueur de base
- `> 15` : éclat supplémentaire

## `bone_mirror` (remplacement de la mise en miroir de l'importation d'animation)

L'importateur applique déjà Bedrock -> mise en miroir du système.

`bone_mirror` existe pour corriger les cas où un os spécifique doit conserver/supprimer une partie de cette mise en miroir.

###Formats acceptés

### 1) Booléen simple

```json
{
  "bone_mirror": {
    "meu_bone": false
  }
}
```

### 2) Objet par aspect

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

- `false` sur `position` / `rotation` permet au système d'"annuler" une partie de la mise en miroir appliquée lors de l'importation
- il s'agit d'un outil de mise au point ; utilisez-le uniquement lorsqu'un os est mal reflété

## `disable_physics_bones` / `disable_pendulum_bones`

Liste des os qui ne devraient pas recevoir d'influence physique sur les objets (pendule/delta physique).

Peut être défini :

- en `definition` (global pour l'article)
- en entrée active `modelPartsAnimation` (dynamique par état)

Exemple:

```json
{
  "disable_pendulum_bones": ["fish"]
}
```

détail du système :

- l'entrée `modelPartsAnimation` active peut remplacer ce comportement via `disable_physics_bones`

## `camera_transparent_bones` / `inside_visible_bones`

Liste des os rendus avec un comportement spécial de transparence/visibilité lorsque la caméra entre dans le modèle.

Exemple:

```json
{
  "camera_transparent_bones": ["inside", "water"]
}
```

détail du système :

- la hiérarchie est prise en compte (si un ancêtre est répertorié, les descendants peuvent hériter du comportement)

## `physicsFeedback` (et alias)

Champs acceptés :

-`physicsFeedback`
- `fallingFeedBack` (faute de frappe héritée)
-`fallingFeedback`

Dans `1.21.11` :

- ce drapeau est utilisé pour activer le retour physique sur les modèles de type axolotl ( `axolModel` )
- Puffer a sa propre intégration d'état/pipeline dédiée dans le moteur de rendu

Exemple réel ( `Refined Buckets` ):

```json
{
  "items": ["minecraft:pufferfish_bucket"],
  "physicsFeedback": true,
  "geo": "minecraft:punchy/model_parts_items/geo/bucket_puffer.geo.json",
  "texture": "minecraft:punchy/model_parts_items/textures/baldes"
}
```

## Particules dans les pièces du modèle `definition` (JSON) [recommandé]

Model Parts prend en charge les particules déclarées directement dans le `definition` , en utilisant les mêmes champs documentés dans la documentation sur les particules.

Champs de particules de premier niveau acceptés :

-`particle`
-`particles`
-`particle_effects`
-`particle_emission`
-`particleEmission`

### Recommandation actuelle (1.21.11)

Utilisez des particules via `definition` + `on_animation` (JSON), car :

- Les particules de chronologie dans `.animation` sont désactivées dans le système actuel

### Exemple : lueur d'eau sur l'os `water`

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

### Exemple : rafale au moment de l'animation ( `on_animation` )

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

### Exemple : particule avec déclencheur mondial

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

- les particules `triggers` sont évaluées par le système de particules
- ceci est distinct des déclencheurs `modelPartsAnimation`

## `compat` + Pièces du modèle (comment elles fonctionnent ensemble)

Model Parts ne remplace pas `compat` ; ils se complètent.

Utilisation typique (comme dans `Refined Buckets` ) :

- `compat.json` gère :
- transformations d'objets/bras
- physique (physique du pendule/des créatures)
- arm customAnimation (pas de sélection de clip de modèle Bedrock)

- `definition` gère :
- géo/texture/animations pour les pièces du modèle
- `modelPartsAnimation` (clips de modèle)
- textures per-os / émissives / particules

### Règle pratique

Utilisez `compat` pour "comment la main tient l'objet".

Utilisez `definition` pour "comment se comporte le modèle d'élément 3D".

## Exemple complet (simplifié)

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

## Dépannage (pièces du modèle)

### "Rien ne s'affiche"

Liste de contrôle:

- `items` / `item` présents
- valide `geo`
- valide `texture`
- le fichier est sous `assets/<ns>/punchy/model_parts_items/definitions/*.json`
- pack rechargé ( `F3 + T` )

### "Le modèle apparaît, mais pas d'animation"

- `animations` pointe vers le fichier correct
- le clip existe dans le fichier d'animation
- `modelPartsAnimation` a un système `type` réellement utilisé ( `idle` , `useItem` , `useDrink` , `mining` , `falling` , etc.)
- le nom du clip existe dans `name` / `animation` / `var_1`

### "L'animation existe, mais le clip n'est pas lu"

- pour la main gauche, testez à la fois le suffixe `_left` et le clip sans suffixe
- vérifier les déclencheurs d'entrée ( `inside_water` , `weather_detection` , etc.)
- vérifier le filtre local `items` à l'intérieur de l'entrée (si utilisé)

### "La texture animée ne s'anime pas"

- vérifiez `frames` , `frametime` , `frame_height`
- vérifier la hauteur réelle de la texture : doit correspondre à `frame_height * frames`
- vérifier que l'os est cartographié dans `bone_textures` / `bone_texture_anim`

### "La particule synchronisée avec l'animation ne se déclenche pas"

- utiliser `particles` dans `definition`, pas la chronologie dans `.animation` (particules de chronologie désactivées dans `1.21.11`)
- vérifiez `on_animation.name` par rapport au nom réel du clip
- vérifiez `timecode`
- tester sans trigger au préalable ( `rate` ) pour valider le spawn/base

### "La transformation de l'affichage géographique ne s'applique pas"

- `item_display_transforms` dans `.geo` est courant chez les exportateurs, mais ce système utilise `definition.display`
- si `display` est absent, le moteur de rendu utilise la transformation Vanilla

## Limitations et comportements importants (1.21.11)

- Les particules de chronologie dans `.animation` sont désactivées dans le système actuel.
- `lerp_mode` dans les images clés Bedrock est ignoré (le système utilise le linéaire sur les images clés importées).
- `definition.display` est le chemin officiel de transformation d'affichage pour le moteur de rendu Model Parts.
- Un `definition` non valide (`items` , `geo` ou `texture` manquant) est ignoré en silence.
- Les clés inconnues sont souvent ignorées en silence.
