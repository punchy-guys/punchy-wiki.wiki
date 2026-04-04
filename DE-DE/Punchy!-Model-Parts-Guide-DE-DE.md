<a name="idtop"></a>

<div align="center">
<table>
<tr>
<td align="center"><a href="Home">🏠</a></td>
<td align="center"><a href="#idtop">⬆️</a></td>
<td align="center"><a href="Specific-Animation-&-More-Tuning-System-DE-DE">⬅️</a></td>
<td align="center"><a href="Punchy!-Resource-Pack-Models-and-Geo-Mapping-DE-DE">➡️</a></td>
</tr>
</table>
</div>

<a name="idtop"> </a>
# Leitfaden für Modellteile

Modellteile sind normale Element-JSON-Modelle, die Punchy rendert, wenn Sie ein Element halten. Sie können sie animieren, wenn die Knochennamen mit Ihren Animationsclips übereinstimmen.

## Schnelle Einrichtung
### 1. Erstellen Sie eine Zuordnungsdatei
Erstellen Sie eine JSON-Datei, die mit `rp_geo_map.json` endet:
 ```
assets/<namespace>/punchy/
```

### 2. Ordnen Sie das Element einem Modell zu
Verwenden Sie `model` im Mapping-Eintrag.

Zielformat
* `namespace:item/<item_id>`
* Beispiel `minecraft:item/end_crystal`

Modellformat
* Vollständige ID `mymod:models/item/end_crystal.json`
* Kurz-ID `mymod:item/end_crystal`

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

### 3. Erstellen Sie die Modelldatei
Stellen Sie das Modell hier ein:
 ```
assets/<namespace>/models/item/<model_name>.json
```

### 4. Texturen hinzufügen
Texturen verwenden den Artikelatlas. Platzieren Sie sie hier:
 ```
assets/<namespace>/textures/item/
```

### 5. Neu laden
Drücken Sie im Spiel `F3 + T`.

## Modellregeln
* Das Modell muss `elements` enthalten, sonst wird es ignoriert.
* `groups` werden zu Knochen. Wenn Sie keine Gruppen verwenden, werden Elementnamen zu Bones.
* `texture_size` wird für Nicht-16x16-Texturen unterstützt.
* Verwendet den Standardartikelatlas.

## Beleuchtungsoptionen
Fügen Sie diese gemäß `element` im Modell-JSON hinzu.

### Lichtemission
Bereich 0 bis 17. Je höher, desto heller.

### world_light
Wenn „true“, trägt das Element zum Handlicht für Shader bei.
Dadurch entsteht kein reales Licht.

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

## Shader-Notizen
* Handlicht hängt von Iris und einer Shader-Option wie Dynamic Handlight ab.
* Wenn die Shader ausgeschaltet sind, hat `world_light` keine Auswirkung.
* `light_emission` beeinflusst immer noch die Helligkeit.

## Fehlerbehebung
* Modell wird nicht angezeigt. Überprüfen Sie den Speicherort der Kartendatei und die Modell-ID.
* Keine Animation. Knochennamen müssen mit Ihren Animationsclips übereinstimmen.
* Kein Handlicht. Stellen Sie sicher, dass mindestens ein Element `world_light: true` hat und Shader aktiviert sind.