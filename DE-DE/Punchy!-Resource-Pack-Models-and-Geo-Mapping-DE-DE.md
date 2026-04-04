<a name="idtop"></a>

<div align="center">
<table>
<tr>
<td align="center"><a href="Home">🏠</a></td>
<td align="center"><a href="#idtop">⬆️</a></td>
<td align="center"><a href="Punchy!-Model-Parts-Guide-DE-DE">⬅️</a></td>
<td align="center"><a href="Bucket-Creatures-Physics-Wiki-Model-Parts-DE-DE">➡️</a></td>
</tr>
</table>
</div>

<a name="idtop"> </a>
# Ressourcenpaketmodelle und Geokartierung

Auf dieser Seite wird nur die Geokartierung behandelt. Für Modellteile verwenden Sie die Anleitung zu Modellteilen.

## Was das bewirkt
Punchy kann Elemente Bedrock-Geomodellen aus Ihrem Paket zuordnen, sodass sie gerendert und animiert werden können.

## Dateien und Ordner
Platzieren Sie Dateien wie folgt:
 ```
your-resourcepack/
  assets/
    <namespace>/
      punchy/
        rp_geo_map.json
      geo/
        my_item.geo.json
```

Notizen
* Die Map-Datei kann einen beliebigen Namen haben, der mit `rp_geo_map.json` endet.
* Die Datei muss sich in `assets/<namespace>/punchy/` befinden.

## Zuordnungsformat
Verwenden Sie `geo` innerhalb von `mappings` .

Zielformat
* `namespace:item/<item_id>`
* Beispiel `minecraft:item/diamond_sword`

Geoformat
* Beispiel `mymod:geo/diamond_sword.geo.json`

Beispiel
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

## Bedingte Zuordnung durch Enchant
Sie können das Geomodell austauschen, wenn der Gegenstand verzaubert ist.
Verwenden Sie `require_enchant` mit der vollständigen ID.

Ordnung ist wichtig. Geben Sie den spezifischsten Eintrag zuerst ein.

Beispiel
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

## Animationstipp
Verwenden Sie `customAnimation` in kompatiblem JSON, um Angriffs-, Mining-, Verwendungs- und Leerlaufclips auszuwählen.
Die Bone-Namen im Modell müssen mit den Clip-Bones übereinstimmen.