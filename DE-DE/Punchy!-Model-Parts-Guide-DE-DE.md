<a name="idtop"></a>
<table align="center"><tr><!-- NAVIGATION BAR -->
        <td align="center"><!-- PREVIOUS PAGE -->
                <a href="Specific-Animation-&-More-Tuning-System-DE-DE">
                <img height="30px" src="https://psop.uk/wi-l" alt="Previous page" title="Previous page"></a></td>
        <td align="center"><!-- HOME -->
                <a href="../Home">
                <img height="30px" src="https://psop.uk/wi-h" alt="Home" title="Home"></a></td>
        <td align="center"><!-- NEXT PAGE -->
                <a href="Punchy!-Resource-Pack-Models-and-Geo-Mapping-DE-DE">
                <img height="30px" src="https://psop.uk/wi-r" alt="Next page" title="Next page"></a></td>
</tr></table>
<br>
# Punchy Modellteile-Leitfaden

Modellteile (Model Parts) sind normale Gegenstands-JSON-Modelle, die Punchy rendert, wenn Sie einen Gegenstand halten. Sie können sie animieren, wenn die Knochennamen mit Ihren Animationsclips übereinstimmen.

## Schnelle Einrichtung
### 1. Eine Mapping-Datei erstellen
Erstellen Sie eine JSON-Datei, die auf `rp_geo_map.json` endet, innerhalb von:
```
assets/<namespace>/punchy/
```

### 2. Den Gegenstand einem Modell zuordnen
Verwenden Sie `model` im Mapping-Eintrag.

Zielformat
* `namespace:item/<item_id>`
* Beispiel `minecraft:item/end_crystal`

Modellformat
* Vollständige ID `mymod:models/item/end_crystal.json`
* Kurze ID `mymod:item/end_crystal`

Beispiel `rp_geo_map.json`:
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

### 3. Die Modelldatei erstellen
Legen Sie das Modell hier ab:
```
assets/<namespace>/models/item/<model_name>.json
```

### 4. Texturen hinzufügen
Texturen verwenden den Gegenstandsatlas. Legen Sie sie hier ab:
```
assets/<namespace>/textures/item/
```

### 5. Neu laden
Drücken Sie `F3 + T` im Spiel.

## Modellregeln
* Das Modell muss `elements` enthalten, sonst wird es ignoriert.
* `groups` werden zu Knochen. Wenn Sie keine Gruppen verwenden, werden Elementnamen zu Knochen.
* `texture_size` wird für nicht-16x16 Texturen unterstützt.
* Verwendet den Standard-Gegenstandsatlas.

## Beleuchtungsoptionen
Fügen Sie diese pro `element` in der Modell-JSON hinzu.

### light_emission
Bereich 0 bis 17. Höher ist heller.

### world_light
Wenn wahr (true), trägt das Element zum Handlicht für Shader bei.
Dies erzeugt kein echtes Weltlicht.

Beispiel
```json
{
  "from": [1, 1, 1],
  "to": [3, 3, 3],
  "light_emission": 12,
  "world_light": true,
  "faces": { }
}
```

## Shader-Hinweise
* Handlicht hängt von Iris und einer Shader-Option wie Dynamic Handlight ab.
* Wenn Shader ausgeschaltet sind, hat `world_light` keine Wirkung.
* `light_emission` beeinflusst immer noch die Helligkeit.

## Fehlerbehebung
* Modell wird nicht angezeigt. Überprüfen Sie den Speicherort der Map-Datei und die Modell-ID.
* Keine Animation. Knochennamen müssen mit Ihren Animationsclips übereinstimmen.
* Kein Handlicht. Stellen Sie sicher, dass mindestens ein Element `world_light: true` hat und Shader aktiviert sind.
