<a name="idtop"></a>
<table align="center"><tr><!-- NAVIGATION BAR -->
        <td align="center"><!-- PREVIOUS PAGE -->
                <a href="Punchy!-Model-Parts-Guide-DE-DE">
                <img height="30px" src="https://psop.uk/wi-l" alt="Previous page" title="Previous page"></a></td>
        <td align="center"><!-- HOME -->
                <a href="../Home">
                <img height="30px" src="https://psop.uk/wi-h" alt="Home" title="Home"></a></td>
        <td align="center"><!-- NEXT PAGE -->
                <a href="Home">
                <img height="30px" src="https://psop.uk/wi-r" alt="Next page" title="Next page"></a></td>
</tr></table>
<br>
# Ressourcenpaket-Modelle und Geo-Mapping

Diese Seite behandelt nur Geo-Mapping. Für Modellteile verwenden Sie den Modellteile-Leitfaden.

## Was dies tut
Punchy kann Gegenstände auf Bedrock-Geo-Modelle aus Ihrem Paket abbilden (mappen), damit sie gerendert und animiert werden können.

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

Hinweise
* Die Map-Datei kann jeden Namen haben, der auf `rp_geo_map.json` endet.
* Die Datei muss sich innerhalb von `assets/<namespace>/punchy/` befinden.

## Mapping-Format
Verwenden Sie `geo` innerhalb von `mappings`.

Zielformat
* `namespace:item/<item_id>`
* Beispiel `minecraft:item/diamond_sword`

Geo-Format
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

## Bedingtes Mapping durch Verzauberung
Sie können das Geo-Modell austauschen, wenn der Gegenstand eine Verzauberung hat.
Verwenden Sie `require_enchant` mit der vollständigen ID.

Die Reihenfolge ist wichtig. Setzen Sie den spezifischsten Eintrag zuerst.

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

## Animations-Tipp
Verwenden Sie `customAnimation` in der Kompatibilitäts-JSON, um Angriffs-, Abbau-, Verwendungs- und Ruheclips (Idle) auszuwählen.
Knochennamen im Modell müssen mit den Clip-Knochen übereinstimmen.
