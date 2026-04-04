<a name="idtop"></a>

<div align="center">
<table>
<tr>
<td align="center"><a href="Home">🏠</a></td>
<td align="center"><a href="#idtop">⬆️</a></td>
<td align="center"><a href="Model-Parts-Bedrock-Items-System-API-FR-FR">⬅️</a></td>
<td align="center"><a href="Home">➡️</a></td>
</tr>
</table>
</div>

Documentation pour le système de particules utilisé par Punchy Model Parts / Bedrock Items.

Ce document décrit l'API de particules JSON (low-code) pour les pièces de modèle Punchy/éléments de substrat rocheux.
L'accent est mis ici sur la création de packs de ressources (accessoires, formats, exemples et comportement attendu), axé sur le comportement des API publiques et la création JSON.

## Où configurer

### Définition (élément JSON)

Fichier type :

-`assets/.../model_parts_items/definitions/*.json`

Champs acceptés dans la définition JSON :

-`particle`
-`particles`
-`particle_effects`
-`particle_emission`
-`particleEmission`

Chaque champ ci-dessus accepte :

- chaîne complète : `"particle(type=minecraft:smoke, ...)"` ,
- chaîne raccourcie avec `=` : `"type=minecraft:smoke, bone=fogo"` ,
- chaîne d'identification de particule simple : `"minecraft:smoke"` ,
- Objet JSON,
- tableau mixte avec n'importe quelle combinaison ci-dessus.

## Formats acceptés dans la définition (objet JSON)

Exemple d'objet :

```json
{
  "type": "minecraft:flame",
  "bone": "fogo",
  "rate": 8,
  "count": 1,
  "triggers": { "mining": true }
}
```

Cet objet est accepté directement par l'API (vous n'avez pas besoin d'écrire des chaînes manuellement).

### Règles importantes pour le format des objets

- `enabled: false` désactive toute l'entrée (elle est ignorée).
- Les valeurs primitives ( `string` , `number` , `boolean` ) sont converties directement.
- Formats vectoriels acceptés :
- Tableau à 3 valeurs `[x, y, z]`
- objet `{ "x": ..., "y": ..., "z": ... }`
- `triggers` (objet) bénéficie d'un traitement spécial et génère des jetons `trigger_*`.
- `on_animation` (objet) bénéficie d'un traitement spécial et génère `on_animation_name` / `on_animation_timecode` .

### Champs ignorés au format objet (définition)

Au format objet de définition, ces champs sont intentionnellement ignorés :

-`emissive_strength`
-`emission_strength`
-`emissive_blur`
-`emission_blur`
-`emissive_clamp`
-`emission_clamp`

Remarques :

- cela s'applique aux entrées `JSON object` dans les définitions
- pour garder une création simple et peu bruyante, préférez le flux JSON/compat

## Comment fonctionne l'émission (définition)

Pour les particules déclarées dans la définition :

- Contrôle `triggers` lorsque l'émission est autorisée
- `emit_for` / `duration` limite la durée de vie totale de l'émetteur
- `emit_interval` a la priorité sur `rate`
- `rate` utilise un accumulateur (indépendant du FPS)
- sans `rate` et sans `emit_interval` , il émet au maximum une fois par tick (tant que les triggers correspondent)

Résumé pratique :

- `rate` : "x particules par seconde"
- `emit_interval` : "une émission toutes les x secondes"
- sans les deux : "basé sur les ticks"

## Accessoires pris en charge (définitions/compat JSON) (1.21.11)

Vous trouverez ci-dessous la référence complète des accessoires pris en charge par l'API.

## 1) Cible d'apparition/émission

### `type`

- Type de particules ( `minecraft:smoke` , `minecraft:flame` , etc.)
- Par défaut : `minecraft:crit`

### `bone`

- Nom de la pièce de l'os/modèle de référence
- Si vide dans la compatibilité des articles génériques, plusieurs cas reviennent au centre des articles

### `target` / `emit_target`

Raccourci pour définir d'où la particule apparaît (principalement pour le rendu de définition/élément) :

-`bone`
-`item_center`
- `face:<direction>` (ex. : `face:north` )
- `faces:all` (visage aléatoire)

Exemples (définition/compatibilité JSON) :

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

Même idée que `target` , mais explicite/séparé.

Valeurs acceptées (y compris les alias) :

-`bone`
-`item_center` ( `center` , `item` )
-`face_center` (`face`)
-`all_faces` (`faces`)

### `target_face` / `face` / `direction` / `dir`

Visage utilisé lorsque `target_type=face_center` .

Itinéraires acceptés :

-`north` / `n`
-`south` / `s`
-`east` / `e`
-`west` / `w`
-`up` / `u` / `top`
-`down` / `d` / `bottom`

## 2) Compte et chance

### `count` / `burst`

- Montant de base par événement d'émission
- Par défaut : `1`
- Pince : `0..120`
- Remarque : la valeur finale suit le facteur `ease + t` (avec ajustement d'échelle en fonction du contexte visuel)

### `chance`

- Chance pour l'événement d'émettre
- Par défaut : `1.0`
- Pince : `0..1`

Exemple (définition/compatibilité JSON) :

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

## 3) Position / propagation / vitesse

### `offset`

- Décalage de l'origine du frai (vec3)
- Par défaut : `0:0:0`

### `spread`

- Répartition aléatoire appliquée au spawn (et partiellement à la vitesse)
- Par défaut : `0:0:0`

Note:

- `spread` affecte la position d'apparition complète
- et affecte également la vitesse avec un facteur `0.25`

### `velocity`

- Vitesse initiale (vec3)
- Multiplié par le facteur `eased` ( `ease + t` )
- Par défaut : `0:0:0`

Exemple (définition/compatibilité JSON) :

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

## 4) Assouplissement des émissions locales (échelle de l'événement)

### `ease`

- Courbe utilisée pour calculer le facteur `eased` à partir de `t`
- Par défaut : `linear`

Courbes mises en œuvre :

-`linear`
-`ease_in_quad`
-`ease_out_quad`
-`ease_in_out_cubic`

Tout autre nom :

- revient au comportement linéaire (pas d'erreur)

### `t`

- Paramètre `0..1` utilisé par `ease`
- Par défaut : `1.0`
- Pince : `0..1`

Utilisation pratique :

- contrôle l'intensité des événements (compte/vitesse/etc.) sans modifier la logique du système

## 5) Émission dans le temps (taux/intervalle/durée)

### `rate` / `rate_per_sec` / `pps`

- Taux d'émission par seconde
- Par défaut : `0`
- Pince : `0..120`

### `emit_interval` / `emit_every_seconds` / `interval_seconds` / `spawn_every_seconds`

- Intervalle fixe entre les émissions (secondes)
- Par défaut : `0`
- Pince : `0..60`

### `emit_for` / `duration`

- Durée maximale de l'émetteur (secondes)
- Par défaut : `0` (pas de limite supplémentaire)
- Pince : `0..30`

### `emit_ease`

- Courbe de rampe d'émission sur la durée de vie de l'émetteur
- Utilise les mêmes noms de courbes que `ease`
- Plus pertinent pour les émetteurs actifs (ex. : émission liée au temps d'animation)

### `emit_full_anim` / `emit_full_animation` / `full_anim` / `full_animation`

- Le cas échéant, étend l'émission à toute la durée de l'animation
- Très utile lorsque l'émission dépend du temps d'animation

Remarque (définition) :

- dans les émetteurs de définition passive, `emit_ease` / `emit_full_animation` ne sont pas le mécanisme principal
- le comportement continu est principalement piloté par `rate` , `emit_interval` , `triggers` , `emit_for`

## 6) Durée de vie des particules et visuels

### `life` / `lifetime`

- Durée de vie des particules en secondes
- Par défaut : `1.1`
- Pince : `0.05..60`

### `size`

- Taille initiale
- Par défaut : `0.028`
- Pince : `0.001..2.0`

### `size_end`

- Taille finale (interpolée sur la durée de vie à l'aide de `ease` )
- Par défaut : `0.006`
- Pince : `0..2.0`

### `alpha`

- Alpha initial
- Par défaut : `0.95`
- Accepte `0..1` (normal) et également `0..255` (auto-converti)
- Pince finale : `0..1`

### `alpha_end`

- Alpha final
- Par défaut : `0.0`
- Accepte `0..1` (normal) et également `0..255` (auto-converti)
- Pince finale : `0..1`

### `drag`

- Glissement par tick (ajusté en fonction du temps delta)
- Par défaut : `0.93`
- Pince : `0..1.2`

Règle pratique :

- `< 1.0` ralentit
- `= 1.0` pas de traînée
- `> 1.0` accélère (peut paraître explosif)

### `gravity`

- Simulation de gravité sur l'axe Y
- Par défaut : `0.0`
- Pince : `-2..2`

Note:

- la valeur positive monte (ajoute Y)
- la valeur négative descend

## 7) Éclairage / luminosité / émissif

### `fullbright` / `full_bright`

- Permet un éclairage à pleine luminosité
- Par défaut : `true`

### `full_day_light` / `fulldaylight` / `day_fullbright` / `daylight_fullbright`

- Force la pleine luminosité uniquement de jour (0..12000) dans les dimensions avec puits de lumière
- Par défaut : `false`

### `light_percent` / `light_pct` / `light` / `brightness_percent`

- Mélange un éclairage échantillonné dans le monde entier avec une luminosité totale
- Valeur par défaut interne : `-1` (non défini)
- Collier de serrage lorsqu'il est fourni : `0..100`

Exemples :

- `light_percent=0` -> éclairage mondial uniquement
- `light_percent=50` -> 50% de mélange
- `light_percent=100` -> pleine luminosité

### `emissive_strength` / `emission_strength` / `emissive` / `strength`

- Intensité de superposition émissive
- Par défaut : `100`
- Pince : `0..100`

### `emissive_blur` / `emission_blur` / `blur`

- Permet une lueur de flou émissive supplémentaire
- Par défaut : `false`

### `emissive_clamp` / `emission_clamp` / `clamp`

- Contrôle de serrage pour la couche de rendu émissive
- Par défaut : `true`

Note:

- la superposition émissive supplémentaire ne s'affiche que lorsque `fullbright` (ou `full_day_light` actif) est activé et que `light_percent` ne limite pas la luminosité en dessous de ~ 100

## 8) Couleur et texture

### `texture`

- Texture de particules personnalisée
- Accepte `namespace:path`
- Peut être un chemin direct ou un chemin partiel

Exemples :

-`minecraft:particle/flame`
-`minecraft:textures/particle/flame.png`
-`minecraft:punchy/particles/blue_glow`

### `tint` / `color` / `rgb`

- Couleur multiplicative (vec3 dans la gamme `0..1`)
- Pince par canal : `0..1`

Exemple (définition/compatibilité JSON) :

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

### Ordre de résolution des textures

Lorsque `texture` est fourni :

1. essayez le chemin direct ( `namespace:path(.png)` )
2. essayez `namespace:textures/<path>.png`
3. essayez `namespace:textures/particle/<path>.png`
4. compatibilité supplémentaire pour les chemins commençant par `particle/...` -> `textures/particle/...`

S'il n'en existe pas, il conserve l'identifiant explicite comme solution de secours (ajoute `.png` si nécessaire).

Lorsque `texture` n'est PAS fourni :

1. essayez `assets/<ns>/particles/<type>.json` et utilisez la première texture
2. essayez `textures/particle/<type>.png`
3. essayez `textures/particle/<type>_0.png`
4. solution de repli heuristique par nom ( `soul` , `smoke` , `campfire/ash` )
5. solution de secours finale : texture de flamme par défaut

### Teinte automatique (cas particulier)

Si `tint` n'est pas défini :

- certains types de particules de lave ( `falling_lava` , `landing_lava` , etc.) obtiennent une teinte automatique
- sinon il reste blanc ( `1,1,1` )

## 9) Mouvement orbital (orbite)

### `motion` / `movement` / `motion_mode`

Valeurs:

- `linear` (par défaut)
-`orbit`

Alias ​​acceptés :

-`default` , `drag` -> `linear`
-`orbital` , `circle` -> `orbit`

### `motion_space` / `orbit_space`

- Espace utilisé pour `orbit_axis` et `orbit_center`
- Par défaut : `bone`

### `orbit_radius` / `radius`

- Rayon d'orbite
- Pince : `0..4`

### `orbit_speed` / `angular_speed`

- Vitesse angulaire (appliquée en rad/tick)
- Pince : `-20..20`

### `orbit_axis` / `axis`

- Axe d'orbite (vec3)
- Par défaut : `0:1:0`

### `orbit_phase` / `phase`

- Phase initiale en degrés
- Pas de pince (flotteur)

### `orbit_center` / `center_offset` / `motion_center`

- Décalage du centre de l'orbite (vec3)
- Ajouté au centre d'émission

Exemple (définition/compatibilité JSON) :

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

## 10) Déclencheurs (champs de définition et de style jeton)

Vous pouvez configurer des déclencheurs en utilisant :

- champs directs ( `trigger_jump=true` , etc.) en JSON
- Objet `triggers` dans la définition JSON

### Déclencheurs pris en charge

- `jump` (impulsion)
- `landing` (impulsion)
- `walking` (continu)
- `sprinting` (continu)
- `swimming` (continu)
- `falling` (continu, facultatif `min_blocks` )
- `attacking` (impulsion)
- `useItem` (continu, par main qui utilise l'objet)
- `mining` (hybride : continu + impulsion)
- `biome` (filtre continu)

### Alias ​​de déclenchement courants (API)

-`trigger_jump` , `jump`
-`trigger_landing` , `landing`
- `trigger_walking` , `walking` , `walkgin` (alias de faute de frappe pris en charge)
-`trigger_sprinting` , `sprinting`
- `trigger_swimming` , `swimming` , `swiming` (alias de faute de frappe pris en charge)
-`trigger_falling` , `falling`
-`trigger_attacking`, `attacking`, `attack`
- `trigger_use_item` , `trigger_useitem` , `use_item` , `useitem`
-`trigger_mining` , `mining`

### `falling` avec un minimum de blocs

Dans l'objet `triggers`, accepté :

```json
"triggers": {
  "falling": { "min_blocks": 3 }
}
```

Alias ​​acceptés pour `min_blocks` dans l'objet :

-`min_blocks`
-`minBlocks`
-`min_height`
-`minHeight`
-`min`

### `biome` formats acceptés

Accepté:

- chaîne : `"minecraft:badlands"`
- tableau : `["minecraft:badlands", "#minecraft:is_overworld"]`
- objet à biome unique : `{ "name": "minecraft:badlands" }`
- objet liste : `{ "names": ["minecraft:badlands"] }`
- objet liste d'alias : `{ "biomes": ["minecraft:badlands"] }`

Les balises de biome avec `#` sont également prises en charge.

### `trigger_mode` / `trigger_logic` / `triggers_mode` / `triggers_logic`

Contrôle la façon dont les déclencheurs se combinent :

- par défaut : `ALL` (tous les déclencheurs configurés doivent correspondre)
- `any` / `or` : n'importe quel déclencheur configuré peut correspondre

Exemple (définition/compatibilité JSON) :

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

## 11) Déclencheur d'animation ( `on_animation` )

Prend en charge le déclenchement par nom d'animation + timecode.

### Formulaires JSON acceptés (recommandé)

Forme courte dans un champ de chaîne :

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

Ou divisé en champs directs :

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

Alias ​​acceptés :

-`on_animation_name` / `trigger_animation_name` / `animation_name`
-`on_animation_timecode` / `trigger_animation_timecode` / `animation_timecode` / `timecode`
-`on_animation` / `trigger_on_animation`

### Forme d'objet acceptée dans la définition

```json
"on_animation": {
  "name": "mining_forward",
  "timecode": 0.15
}
```

Remarques :

- compare le nom du clip d'animation actuel (insensible à la casse)
- prend en charge les clips en boucle (le système gère le time wrap)
- se comporte comme un déclencheur d'impulsion (non continu)

## 12) Accessoires avancés (généralement uniquement pour un réglage précis)

Ces accessoires existent et sont pris en charge, mais sont avancés :

### `ignore_model_rotation_for_emit` / `ignore_model_rotation` / `emit_ignore_model_rotation` / `no_model_rot_emit`

- Par défaut : `true`
- Affecte la façon dont l'orientation du centre de décalage/émission est appliquée dans le pipeline en main
- Peut aider lorsque la rotation d'un élément provoque une dérive visuelle

### `synthetic_world_local` / `fake_world_local` / `pseudo_world_local`

- Par défaut : `true`
- Mode spécial pour la stabilité visuelle de l'espace local (en particulier dans certains scénarios de caméra/shader)

### `lock_in_model` / `lock_model` / `pinned_in_model`

- Par défaut : `false`
- Lorsque `true` , la particule est verrouillée sur le modèle/objet (pas de dérive caméra/monde).
- La simulation dynamique est désactivée :
  - pas de mouvement `velocity` / `drag` / `gravity`
  - pas d'orbite
  - pas d'interpolation `size_end` / `alpha_end`
  - pas d'animation de texture basée sur des images
- `life` devient effectivement inutile (la particule reste persistante pendant toute la durée de vie de l'émetteur).
- Si ni `rate` ni `emit_interval` ne sont configurés, l'émetteur effectue une seule génération (pas de réapparition à chaque tick).

### `world_preview_behind_local` / `world_layer_behind_local` / `world_behind_local` / `release_preview_layer`

- Par défaut : `true`
- Contrôle l'aperçu du passage mondial derrière la couche locale (comportement visuel avancé)

### `world_preview_bias` / `world_layer_bias` / `behind_local_bias` / `release_preview_bias`

- Défaut interne : `0.0015`
- Pince : `0..0.05`

Note:

- ce groupe est en configuration avancée
- dans le pipeline `1.21.11` actuel, une partie du flux de version retardée/aperçu mondial a été simplifiée/désactivée pour éviter la dérive
- utilisez-les uniquement si vous réparez des artefacts visuels

## Paramètres par défaut importants (résumé rapide)

-`type = minecraft:crit`
-`count = 1`
-`chance = 1.0`
-`ease = linear`
-`t = 1.0`
-`life = 1.1`
-`size = 0.028`
-`size_end = 0.006`
-`alpha = 0.95`
-`alpha_end = 0.0`
-`drag = 0.93`
-`gravity = 0.0`
-`fullbright = true`
-`offset_space = bone`
-`velocity_space = world`
-`motion_mode = linear`
-`motion_space = bone`
-`orbit_axis = 0:1:0`

## Exemples

### Exemple 1 : simple fumée sur un os (définition/compat JSON)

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

Ce qu'il fait :

- émet de la fumée en continu
- chaque particule apparaît de manière aléatoire ( `spread` )
- les particules disparaissent et rétrécissent avec le temps

### Exemple 2 : lueur bleue personnalisée avec déclencheur de minage (objet de définition)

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

Ce qu'il fait :

- émet uniquement lorsque `mining` est actif
- utilise une texture personnalisée
- colore la particule en bleu

### Exemple 3 : poussière seulement après une chute plus importante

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

Ce qu'il fait :

- ne s'active pas sur les petites chutes
- commence à émettre après que la chute dépasse le seuil

### Exemple 4 : déclenchement au moment exact de l'animation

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

Ce qu'il fait :

- émet une rafale au moment/image de l'animation
- bon pour les étincelles d'impact, la poussière coupée, etc.

### Exemple 5 : orbite autour du centre de l'objet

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

## Conseils pratiques sur le flux de travail

1. Commencez simplement :
- `type` , `bone/target` , `rate` , `life` , `size` , `alpha`

2. Ajoutez ensuite du mouvement :
-`offset`, `spread`, `velocity`

3. Affinez ensuite les visuels :
-`texture`, `tint`, `fullbright`, `light_percent`

4. Ensuite seulement, utilisez les fonctionnalités avancées :
-`motion=orbit`
-`trigger_mode=any`
-`on_animation`
- accessoires avancés de compatibilité visuelle

## Dépannage

### "Rien n'apparaît"

Liste de contrôle:

- valide `type` ( `minecraft:smoke` , etc.)
-`count > 0`
-`chance > 0`
- `alpha > 0` et `size > 0`
- la condition de déclenchement se produit réellement
- recharger les packs avec `F3 + T`

### "La gâchette ne se déclenche pas"

- confirmez si vous utilisez `triggers` (objet) ou `trigger_*` (champs directs)
- si vous utilisez plusieurs déclencheurs, rappelez-vous que la valeur par défaut est `ALL`
- testez `trigger_mode=any`
- pour `attacking` , vous avez besoin d'une cible endommageable valide
- pour `useItem` , vous devez utiliser activement un objet (utilisation en attente)
- pour `mining` , vous avez besoin d'un état minier actif / visant un bloc

### "La texture personnalisée ne s'affiche pas"

- tester avec le chemin d'accès complet avec espace de noms
- vérifiez `.png`
- confirmer l'emplacement du fichier sous `assets/<namespace>/...`
- essayez explicite `textures/particle/...`

### "L'émission/la luminosité semble incorrecte"

- `fullbright` contrôle une grande partie du résultat final
- `light_percent` peut plafonner la luminosité (ex. : 50)
- Les champs d'objet `emissive_*` dans les définitions sont ignorés (préférer `fullbright` / `light_percent` en JSON pour réduire le bruit)