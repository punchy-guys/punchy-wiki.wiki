<a name="idtop"></a>
<table align="center"><tr><!-- NAVIGATION BAR -->
        <td align="center"><!-- PREVIOUS PAGE -->
                <a href="Specific-Animation-&-More-Tuning-System-FR-FR">
                <img height="30px" src="https://psop.uk/wi-l" alt="Previous page" title="Previous page"></a></td>
        <td align="center"><!-- HOME -->
                <a href="../Home">
                <img height="30px" src="https://psop.uk/wi-h" alt="Home" title="Home"></a></td>
        <td align="center"><!-- NEXT PAGE -->
                <a href="Punchy!-Resource-Pack-Models-and-Geo-Mapping-FR-FR">
                <img height="30px" src="https://psop.uk/wi-r" alt="Next page" title="Next page"></a></td>
</tr></table>
<br>
# Guide des Parties de Modèle Punchy

Les Parties de Modèle (Model Parts) sont des modèles JSON d'objets normaux que Punchy rend lorsque vous tenez un objet. Vous pouvez les animer si les noms des os correspondent à vos clips d'animation.

## Configuration rapide
### 1. Créer un fichier de mappage
Créez un fichier JSON qui se termine par `rp_geo_map.json` à l'intérieur de :
```
assets/<namespace>/punchy/
```

### 2. Mapper l'objet à un modèle
Utilisez `model` dans l'entrée de mappage.

Format cible
* `namespace:item/<item_id>`
* Exemple `minecraft:item/end_crystal`

Format du modèle
* ID complet `mymod:models/item/end_crystal.json`
* ID court `mymod:item/end_crystal`

Exemple `rp_geo_map.json`:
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

### 3. Créer le fichier modèle
Placez le modèle ici :
```
assets/<namespace>/models/item/<model_name>.json
```

### 4. Ajouter des textures
Les textures utilisent l'atlas d'objets. Placez-les ici :
```
assets/<namespace>/textures/item/
```

### 5. Recharger
Appuyez sur `F3 + T` en jeu.

## Règles des modèles
* Le modèle doit inclure `elements` ou il est ignoré.
* Les `groups` deviennent des os. Si vous n'utilisez pas de groupes, les noms des éléments deviennent des os.
* `texture_size` est supporté pour les textures non 16x16.
* Utilise l'atlas d'objets standard.

## Options d'éclairage
Ajoutez ceci par `element` dans le JSON du modèle.

### light_emission
Plage 0 à 17. Plus élevé est plus brillant.

### world_light
Si vrai, l'élément contribue à la lumière de la main pour les shaders.
Cela ne crée pas de vraie lumière dans le monde.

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
* Modèle ne s'affiche pas. Vérifiez l'emplacement du fichier de mappage et l'ID du modèle.
* Pas d'animation. Les noms des os doivent correspondre à vos clips d'animation.
* Pas de lumière de main. Assurez-vous qu'au moins un élément a `world_light: true` et que les shaders sont activés.
