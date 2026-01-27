<a name="idtop"></a>
<table align="center"><tr><!-- NAVIGATION BAR -->
        <td align="center"><!-- PREVIOUS PAGE -->
                <a href="Punchy!-Mod-Debug-Position-FR-FR">
                <img height="30px" src="https://psop.uk/wi-l" alt="Previous page" title="Previous page"></a></td>
        <td align="center"><!-- HOME -->
                <a href="Home">
                <img height="30px" src="https://psop.uk/wi-h" alt="Home" title="Home"></a></td>
        <td align="center"><!-- NEXT PAGE -->
                <a href="Punchy!-Model-Parts-Guide-FR-FR">
                <img height="30px" src="https://psop.uk/wi-r" alt="Next page" title="Next page"></a></td>
</tr></table>
<br>
# Système d'Animation Personnalisée

Cette page montre comment ajouter ou remplacer des animations dans un pack de ressources et comment les appeler depuis `customAnimation` dans le JSON de compatibilité.

## Fichiers d'animation
Punchy charge ces fichiers.

Animations à la première personne
* Fichier de base `assets/punchy/animations/player.animation.json`
* Fichiers du pack `assets/minecraft/punchy/animations/*.animation.json`

Règles de fusion
Punchy charge le fichier de base en premier. Ensuite, il charge tous les fichiers du pack et les fusionne par nom de clip. Si un fichier ultérieur a le même nom de clip, il remplace l'ancien.

Rechargez avec `F3 + T` après les changements.

## Utilisation du bbmodel de Punchy
Voici le flux de travail simplifié pour utiliser les ressources d'animation du mod.

![Desktop2026-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/924318dd-9df9-4045-83fd-8c8ca31679f0)

Notes sur le bbmodel
* `right_arm` et `left_arm` sont les os principaux qui contrôlent les bras du joueur en jeu et exécutent les animations.
* À l'intérieur de ceux-ci, `itemgrip_right` et `itemgrip_left` sont utilisés pour attacher des objets et les animer.
* Ces os envoient des données de position, de rotation et d'échelle aux maillages des bras et des objets.
* Les cubes 3D dans le bbmodel ne sont que des guides visuels et ne sont pas utilisés en jeu.

### 📥 Télécharger les fichiers
[**Cliquez ici pour télécharger le pack d'animation (.zip)**](https://github.com/punchy-mod/punchy-wiki/releases/download/Release/Punchy.Custom.Animation.Files.zip)

**Fichiers inclus dans le pack :**
* `player.animation.json`
* `punchy-player.geo.bbmodel`

> ⚠️⚠️ **L'utilisation de l'espace Global enregistre l'animation dans les coordonnées du monde. En jeu, Punchy applique des transformations d'os dans l'espace local et applique également les transformations parentes (bras, caméra, etc.). Cela signifie qu'une animation globale voit ses transformations appliquées deux fois : une fois à partir des valeurs globales enregistrées et une autre fois à partir de la hiérarchie parente. Le résultat est des décalages et des rotations qui semblent déformés ou « cassés » en jeu. Pour les animations Punchy, vous devez animer dans l'espace Local, afin que les clés soient stockées par rapport à l'os parent, ce qui correspond exactement à la façon dont le jeu les évalue.** ⚠️⚠️

---

### 🎥 Requis : Plugin Cameras
<img width="259" height="115" alt="Cameras Plugin" src="https://github.com/user-attachments/assets/1fd87141-8d22-4b45-bbb3-2f21eb6ad337" />

Assurez-vous d'avoir le **plugin Cameras** installé avant d'ouvrir le modèle pour activer la caméra à la première personne.

[Plugin Cameras sur GitHub](https://github.com/JannisX11/blockbench-plugins/tree/master/plugins/cameras.js)

---

### 🛠️ Étapes du flux de travail
1. **Ouvrez** le modèle bbmodel Punchy dans Blockbench.
2. **Éditez ou créez** vos animations.
3. **Exportez** vers `.animation.json`.
4. **Placez** le fichier dans `assets/minecraft/punchy/animations/` à l'intérieur de votre pack.
5. **Appelez** le nom du clip dans `customAnimation`.
6. **Rechargez** avec `F3 + T`.

Notes
* Gardez les mêmes noms d'os.
* Si un nom de clip existe déjà, votre fichier le remplace.

## Entrées customAnimation
Vous pouvez utiliser `customAnimation` à l'intérieur de `item`, `itemSpecific`, ou `emptyHand`.
Le champ `type` est insensible à la casse et ignore les espaces, tirets et traits de soulignement.

Types supportés
* `attack` utilise l'ordre de combo `var_1`, `var_2`, `var_3`
  * Optionnel `critical_hit` pour les coups critiques
* `mining` utilise `name` ou `var_1`
* `useItem` utilise `name` ou `var_1`
* `hand_in` et `hand_out` jouent lors du changement d'objet
* `falling_on_ground` boucle pendant la chute vers le sol
* `falling_on_water` boucle pendant la chute vers l'eau, revient au sol si non défini
* `inspect` joue sur la touche d'inspection
* `triggerable` joue sur une touche personnalisée
* `idle` est pour les modèles d'objets animés

Exemple
```json
{
  "itemSpecific": {
    "minecraft:lantern": {
      "customAnimation": [
        { "type": "attack", "var_1": "lantern_attack_1", "var_2": "lantern_attack_2", "critical_hit": "lantern_attack_crit" },
        { "type": "mining", "name": "lantern_mining" },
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

Notes importantes
* `useItem` est le seul type d'utilisation valide. `use` est ignoré.
* `loop_speed_max` et `loop_speed_ramp` fonctionnent uniquement sur les clips en boucle.
* Si le clip n'existe pas, Punchy utilise sa logique par défaut.
* Seule la première entrée de chaque type est utilisée, sauf `triggerable` qui correspond par touche.

## Suffixes gauche et droit
Si vous ajoutez `_left` ou `_right`, Punchy utilise la main qui a déclenché l'action.
Si vous n'ajoutez pas de suffixes, il utilise `name` tel quel.
Si le clip choisi a `dual_handed`, il joue avec les deux mains.

## Touches déclenchables (Triggerable keys)
Exemples de touches valides
* `G`, `H`, `1`, `0`
* `F1` à `F25`
* `INSERT`, `HOME`, `PAGEUP`, `PAGEDOWN`, `END`
* `NUMPAD5`, `KP5`, `KEY.KEYPAD.5`

S'il existe plusieurs entrées déclenchables, Punchy utilise la première qui correspond à la touche.

## Maintenir sur la dernière image
Vous pouvez définir `loop` sur `hold_on_last_frame` pour figer sur la dernière pose.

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

## Effets et timeline
Punchy lit les effets depuis `effects`, `effect`, `events`, `event`, et `timeline`.
Vous pouvez utiliser une chaîne, un tableau ou un objet. Utilisez des points-virgules pour séparer plusieurs effets dans une chaîne.

Effets communs
* `dual_handed`
* `disable_tuning`
* `disable_arm_tuning`
* `start_mesh_animation`, `loadstart`, `load_start`
* `left_switch_item_<id>` et `right_switch_item_<id>`
* `hide_left_switch_item` et `hide_right_switch_item`
* `hide_item`

Exemple de timeline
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

## Effets sonores
Vous pouvez ajouter `sound_effects` dans le JSON d'animation.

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
* Punchy lit `assets/punchy/sounds/animationssounds/<name>.ogg`.
* Si vous ajoutez de nouveaux noms de sons, incluez `assets/punchy/sounds.json`.
