<a name="idtop"></a>

<div align="center">
<table>
<tr>
<td align="center"><a href="Home">🏠</a></td>
<td align="center"><a href="#idtop">⬆️</a></td>
<td align="center"><a href="Specific-Animation-&-More-Tuning-System-FR-FR">⬅️</a></td>
<td align="center"><a href="Punchy!-Resource-Pack-Models-and-Geo-Mapping-FR-FR">➡️</a></td>
</tr>
</table>
</div>

<a name="idtop"> </a>
# Guide des pièces du modèle

Les parties de modèle sont des modèles JSON d'éléments normaux que Punchy restitue lorsque vous tenez un élément. Vous pouvez les animer si les noms des os correspondent à vos clips d'animation.

## Configuration rapide
### 1. Créez un fichier de mappage
Créez un fichier JSON qui se termine par `rp_geo_map.json` à l'intérieur :
 ```
assets/<namespace>/punchy/
```

### 2. Mappez l'élément à un modèle
Utilisez `model` dans l'entrée de mappage.

Format cible
*`namespace:item/<item_id>`
* Exemple `minecraft:item/end_crystal`

Format du modèle
*Identifiant complet `mymod:models/item/end_crystal.json`
* Identifiant court `mymod:item/end_crystal`

Exemple `rp_geo_map.json` :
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

### 3. Créez le fichier modèle
Mettez le modèle ici :
 ```
assets/<namespace>/models/item/<model_name>.json
```

### 4. Ajouter des textures
Les textures utilisent l’atlas des éléments. Mettez-les ici :
 ```
assets/<namespace>/textures/item/
```

### 5. Recharger
Appuyez sur `F3 + T` dans le jeu.

## Règles du modèle
* Le modèle doit inclure `elements` sinon il est ignoré.
* `groups` deviennent des os. Si vous n'utilisez pas de groupes, les noms d'éléments deviennent des os.
* `texture_size` est pris en charge pour les textures non 16x16.
* Utilise l'atlas des éléments standard.

## Options d'éclairage
Ajoutez-les par `element` dans le modèle JSON.

### émission_de lumière
Plage de 0 à 17. Plus haut est plus lumineux.

### lumière_monde
Si c'est vrai, l'élément contribue à la lumière manuelle pour les shaders.
Cela ne crée pas de lumière réelle.

Exemple
 ```json
{
  "from": [1, 1, 1],
  "to": [3, 3, 3],
  "light_emission": 12,
  "world_light": true,
  "faces": { }
}
```

## Notes sur les shaders
* La lumière de la main dépend d'Iris et d'une option de shader comme Dynamic Handlight.
* Si les shaders sont désactivés, `world_light` n'a aucun effet.
* `light_emission` affecte toujours la luminosité.

## Dépannage
* Modèle non affiché. Vérifiez l'emplacement du fichier de carte et l'identifiant du modèle.
* Aucune animation. Les noms d'os doivent correspondre à vos clips d'animation.
* Pas de lumière manuelle. Assurez-vous qu'au moins un élément a `world_light: true` et que les shaders sont activés.