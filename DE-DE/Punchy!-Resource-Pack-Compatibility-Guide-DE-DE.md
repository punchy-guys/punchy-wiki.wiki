<a name="idtop"></a>

<div align="center">
<table>
<tr>
<td align="center"><a href="Home">🏠</a></td>
<td align="center"><a href="#idtop">⬆️</a></td>
<td align="center"><a href="Home">⬅️</a></td>
<td align="center"><a href="Punchy!-Mod-Debug-Position-DE-DE">➡️</a></td>
</tr>
</table>
</div>

<a name="idtop"> </a>
# Leitfaden zur Kompatibilität von Ressourcenpaketen

Diese Anleitung zeigt, wie man Punchy-Tuning in einem Ressourcenpaket versendet. Das Pack wird mit Punchy geladen und entladen, sodass Sie die Position von Gegenständen und Armen festlegen können, ohne die Mod-Konfiguration zu berühren.

## Wo werden kompatible Dateien abgelegt?
In Ihrem Ressourcenpaket:
 ```
your-resourcepack/
  pack.mcmeta
  assets/
    minecraft/
      punchy/
        compat/
          <any_name>.json
```
Punchy lädt jeden JSON in `assets/minecraft/punchy/compat/` .

## Auftrag laden
Punchy wendet das Tuning in dieser Reihenfolge an:
1. Mod-Standardeinstellungen
2. Ihre lokale Konfiguration `config/punchy/punchy_tuning.json`
3. Kompatible Dateien aus Ressourcenpaketen

In jeder Datei lautet die Reihenfolge:
1. `globalItem` und `globalArm`
2. `item` Gruppen
3. `itemSpecific`

Spätere Ebenen überschreiben frühere.

## Schneller Workflow mit dem Tuning-Tool
1. Führen Sie `/punchy debugposition` aus.
2. Verwenden Sie die Stimmtasten, um Gegenstände und Arme zu bewegen.
3. Drücken Sie zum Speichern `F6`.
4. Kopieren Sie von `config/punchy/creator_tuning_helper.json` in Ihre Kompatibilitätsdatei.

Hinweis
 `creator_tuning_helper.json` exportiert nur `item` und `itemSpecific` .
Wenn Sie `armMesh` bearbeiten, kopieren Sie es von `config/punchy/punchy_tuning.json` .

## Übersicht über die JSON-Struktur
Schlüssel der obersten Ebene:
* `customGroups`
* `globalItem` , `globalArm`
* `item`
* `emptyHand`
* `itemSpecific`
* `armMesh`

### Benutzerdefinierte Gruppen
Verwenden Sie Aliase, die Sie in `item` wiederverwenden können.
 ```json
{
  "customGroups": [
    {
      "name": "daggers",
      "items": [
        "bettercombat:iron_dagger",
        "bettercombat:gold_dagger"
      ]
    }
  ]
}
```

### Globale Abstimmung
 ```json
{
  "globalItem": {
    "right": { "offY": -0.02 },
    "left": { "offY": -0.02 }
  },
  "globalArm": {
    "right": { "rotZ": 2.0 },
    "left": { "rotZ": -2.0 }
  }
}
```

### Gruppen-Tuning
Gilt für ein ToolKind oder einen benutzerdefinierten Gruppennamen.
 ```json
{
  "item": {
    "SWORD": {
      "transforms": {
        "right": { "offY": -0.05, "rotZ": 8.0 },
        "left":  { "offY": -0.05, "rotZ": -8.0 }
      },
      "armTransforms": {
        "right": { "offX": 0.06 },
        "left":  { "offX": -0.06 }
      },
      "physics": {
        "name": "FORWARD_PENDULUM",
        "limitDeg": 25.0,
        "speed": 1.0
      }
    },
    "daggers": {
      "transforms": {
        "right": { "scale": 0.9 }
      }
    }
  }
}
```

### Artikelspezifische Abstimmung
Gilt für eine Artikel-ID.
 ```json
{
  "itemSpecific": {
    "minecraft:diamond_sword": {
      "kind": "SWORD",
      "armKind": "TRIDENT",
      "transforms": {
        "right": { "offY": -0.1 }
      },
      "armTransforms": {
        "right": { "rotZ": 35.0 }
      }
    }
  }
}
```

### Leere Hände
Wird verwendet, wenn eine Hand leer ist.
 ```json
{
  "emptyHand": {
    "armTransforms": {
      "right": { "rotZ": 3.0 },
      "left": { "rotZ": -3.0 }
    },
    "customAnimation": [
      { "type": "attack", "var_1": "punch_air_1", "var_2": "punch_air_2" }
    ]
  }
}
```

### Armnetz
Verschiebt nur das Punchy-Armnetz. Das Element wird nicht verschoben.
 ```json
{
  "armMesh": {
    "global": {
      "right": { "offX": 0.02 },
      "left": { "offX": -0.02 }
    }
  }
}
```

## Pose-Felder
 `transforms` und `armTransforms` verwenden diese Felder.

Gegenstand verwandelt sich
* `scale`, `offX`, `offY`, `offZ`
* `rotX`, `rotY`, `rotZ`
* `pivotX`, `pivotY`, `pivotZ`
* `physics` kann pro Seite eingestellt werden

Arm verwandelt sich
* `scale`, `offX`, `offY`, `offZ`
* `rotX`, `rotY`, `rotZ`
* `pivot` wird für Waffen ignoriert

## Physikoptionen
Sie können die Physik für eine Gruppe oder ein bestimmtes Element festlegen.
Der Wert kann sein:
* Eine Zeichenfolge wie `FULL_PENDULUM`
* Ein Objekt mit `name` und Tuning-Feldern
* Eine Liste von Objekten. Punchy verwendet das erste gültige

Physikbereiche
* `name` einer von `NONE`, `FULL_PENDULUM`, `FORWARD_PENDULUM`
* `limitDeg`, `limitDegUp`, `limitDegDown`, `force`, `speed`, `cameraSens`, `gravity`, `motionSens`, `invert`, `handSpace` , `enableCreaturePhysics`

Notizen
* Mit `limitDegUp` und `limitDegDown` können Sie die Tonhöhe nach oben und unten festlegen.
* `handSpace: true` wendet Pendel an, bevor Gegenstände rotiert werden.
* `enableCreaturePhysics: false` deaktiviert die Bewegung innerhalb von Kreatureneimern.

## ToolKind-Listen
Blockregeln
* Vollständige Würfelblöcke verwenden immer `FULL_BLOCK`.
* Andere Blöcke können `BUILDING_BLOCKS`, `COLORED_BLOCKS`, `NATURAL_BLOCKS` oder `FUNCTIONAL_BLOCKS` verwenden, wenn das Vanilla-Tag übereinstimmt.
* Wenn nichts übereinstimmt, verwendet Punchy `BLOCK` .

Artikelarten für `item` und `itemSpecific.kind`
 ```
AXE, PICKAXE, HOE, SWORD, SHOVEL, SHIELD, BLOCK, FULL_BLOCK, BUILDING_BLOCKS,
COLORED_BLOCKS, NATURAL_BLOCKS, FUNCTIONAL_BLOCKS, CHEST, TORCH, LANTERN,
FLOWER_PENDULUM, CREATURE_BUCKET, MINECART, BOAT, BUTTON_PLATE, TRAPDOOR,
BUCKET, CARPET, BED, BOW, ARROW, CROSSBOW, SPYGLASS, FLINT, FOOD, SHUBBA_DUCK,
MACE, SPEAR, TRIDENT, FISHING_ROD, REDSTONE, INGREDIENT
```

Armarten für `armKind`
 ```
AXE, PICKAXE, HOE, SWORD, SHOVEL, SHIELD, BLOCK, FULL_BLOCK, BUILDING_BLOCKS,
COLORED_BLOCKS, NATURAL_BLOCKS, FUNCTIONAL_BLOCKS, BLOCK_DOUBLE, FOOD, BOW,
BOW_DOUBLE, CROSSBOW, CROSSBOW_DOUBLE, SHUBBA_DUCK, MACE, SPEAR, TRIDENT,
TORCH, LANTERN, BOAT, BUTTON_PLATE, TRAPDOOR, CARPET, BED, ARROW, SPYGLASS,
FLINT, FISHING_ROD, REDSTONE, INGREDIENT, MINECART, CREATURE_BUCKET,
BUCKET, FLOWER_PENDULUM
```

## Allgemeine Hinweise
* `armKind` ermöglicht einem Gegenstand, eine andere Armlogik als seine Gegenstandsart zu verwenden.
* `armTransforms` bewegt den Arm und das Objekt folgt ihm.
* Verwenden Sie `F3 + T`, um Ressourcenpakete nach der Bearbeitung von JSON neu zu laden.
* Benutzerdefinierte Animationen werden in `customAnimation` festgelegt und im Animationshandbuch beschrieben.
* `customGroups` kann in jeder Kompatibilitätsdatei definiert und in einer anderen verwendet werden.