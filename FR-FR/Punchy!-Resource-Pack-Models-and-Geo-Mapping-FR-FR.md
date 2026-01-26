<a name="idtop"></a>
<table align="center"><tr><!-- NAVIGATION BAR -->
        <td align="center"><!-- PREVIOUS PAGE -->
                <a href="Punchy!-Model-Parts-Guide-FR-FR">
                <img height="30px" src="https://psop.uk/wi-l" alt="Previous page" title="Previous page"></a></td>
        <td align="center"><!-- HOME -->
                <a href="../Home">
                <img height="30px" src="https://psop.uk/wi-h" alt="Home" title="Home"></a></td>
        <td align="center"><!-- NEXT PAGE -->
                <a href="Home">
                <img height="30px" src="https://psop.uk/wi-r" alt="Next page" title="Next page"></a></td>
</tr></table>
<br>
# Modèles de Packs de Ressources et Mappage Geo

Cette page couvre uniquement le mappage Geo. Pour les Parties de Modèle, utilisez le guide des Parties de Modèle.

## Ce que cela fait
Punchy peut mapper des objets vers des modèles geo Bedrock de votre pack afin qu'ils puissent être rendus et animés.

## Fichiers et dossiers
Placez les fichiers comme ceci :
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
* Le fichier de mappage peut avoir n'importe quel nom se terminant par `rp_geo_map.json`.
* Le fichier doit être à l'intérieur de `assets/<namespace>/punchy/`.

## Format de mappage
Utilisez `geo` à l'intérieur de `mappings`.

Format cible
* `namespace:item/<item_id>`
* Exemple `minecraft:item/diamond_sword`

Format Geo
* Exemple `mymod:geo/diamond_sword.geo.json`

Exemple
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

## Mappage conditionnel par enchantement
Vous pouvez changer le modèle geo lorsque l'objet a un enchantement.
Utilisez `require_enchant` avec l'ID complet.

L'ordre compte. Mettez l'entrée la plus spécifique en premier.

Exemple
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

## Astuce d'animation
Utilisez `customAnimation` dans le JSON de compatibilité pour choisir les clips d'attaque, de minage, d'utilisation et de repos (idle).
Les noms des os dans le modèle doivent correspondre aux os du clip.
