<a name="idtop"></a>

<div align="center">
<table>
<tr>
<td align="center"><a href="Home">🏠</a></td>
<td align="center"><a href="#idtop">⬆️</a></td>
<td align="center"><a href="Punchy!-Model-Parts-Guide-FR-FR">⬅️</a></td>
<td align="center"><a href="Bucket-Creatures-Physics-Wiki-Model-Parts-FR-FR">➡️</a></td>
</tr>
</table>
</div>

<a name="idtop"> </a>
# Modèles de packs de ressources et cartographie géographique

Cette page couvre uniquement la géocartographie. Pour les pièces de modèle, utilisez le guide Pièces de modèle.

## Qu'est-ce que ça fait
Punchy peut mapper des éléments aux modèles géographiques Bedrock de votre pack afin qu'ils puissent être rendus et animés.

## Fichiers et dossiers
Placez les fichiers comme ceci :
 ```
your-resourcepack/
  assets/
    <namespace>/
      punchy/
        rp_geo_map.json
      geo/
        my_item.geo.json
```

Remarques
* Le fichier de carte peut avoir n'importe quel nom se terminant par `rp_geo_map.json` .
* Le fichier doit être dans `assets/<namespace>/punchy/` .

## Format de mappage
Utilisez `geo` dans `mappings` .

Format cible
*`namespace:item/<item_id>`
* Exemple `minecraft:item/diamond_sword`

Format géographique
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

## Mappage conditionnel par enchant
Vous pouvez échanger le modèle géographique lorsque l'objet a un enchantement.
Utilisez `require_enchant` avec l'identifiant complet.

L’ordre compte. Mettez l’entrée la plus spécifique en premier.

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
Utilisez `customAnimation` dans la compatibilité JSON pour choisir les clips d'attaque, d'exploitation minière, d'utilisation et inactifs.
Les noms d'os dans le modèle doivent correspondre à ceux des os de clip.