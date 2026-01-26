<a name="idtop"></a>
<table align="center"><tr><!-- NAVIGATION BAR -->
        <td align="center"><!-- PREVIOUS PAGE -->
                <a href="Home">
                <img height="30px" src="https://psop.uk/wi-l" alt="Previous page" title="Previous page"></a></td>
        <td align="center"><!-- HOME -->
                <a href="../Home">
                <img height="30px" src="https://psop.uk/wi-h" alt="Home" title="Home"></a></td>
        <td align="center"><!-- NEXT PAGE -->
                <a href="Punchy!-Mod-Debug-Position-DE-DE">
                <img height="30px" src="https://psop.uk/wi-r" alt="Next page" title="Next page"></a></td>
</tr></table>
<br>
# Ressourcenpaket-Kompatibilitätsleitfaden

Dieser Leitfaden zeigt, wie man Punchy-Abstimmungen (Tuning) in einem Ressourcenpaket mitliefert. Das Paket wird mit Punchy geladen und entladen, sodass Sie Gegenstands- und Armpositionen korrigieren können, ohne die Mod-Konfiguration zu berühren.

## Wo Kompatibilitätsdateien abgelegt werden
Innerhalb Ihres Ressourcenpakets:
```
your-resourcepack/
  pack.mcmeta
  assets/
    minecraft/
      punchy/
        compat/
          <beliebiger_name>.json
```
Punchy lädt jede JSON-Datei innerhalb von `assets/minecraft/punchy/compat/`.

## Ladereihenfolge
Punchy wendet Abstimmungen in dieser Reihenfolge an:
1. Mod-Standardwerte
2. Ihre lokale Konfiguration `config/punchy/punchy_tuning.json`
3. Kompatibilitätsdateien aus Ressourcenpaketen

Innerhalb jeder Datei ist die Reihenfolge:
1. `globalItem` und `globalArm`
2. `item`-Gruppen
3. `itemSpecific`

Spätere Ebenen überschreiben frühere.

## Schneller Workflow mit dem Abstimmungswerkzeug
1. Führen Sie `/punchy debugposition` aus.
2. Verwenden Sie die Abstimmungstasten, um Gegenstände und Arme zu bewegen.
3. Drücken Sie `F6` zum Speichern.
4. Kopieren Sie aus `config/punchy/creator_tuning_helper.json` in Ihre Kompatibilitätsdatei.

Hinweis
`creator_tuning_helper.json` exportiert nur `item` und `itemSpecific`.
Wenn Sie `armMesh` bearbeiten, kopieren Sie es aus `config/punchy/punchy_tuning.json`.

## Überblick über die JSON-Struktur
Schlüssel der obersten Ebene:
* `customGroups`
* `globalItem`, `globalArm`
* `item`
* `emptyHand`
* `itemSpecific`
* `armMesh`

### Benutzerdefinierte Gruppen (Custom groups)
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

### Globale Abstimmung (Global tuning)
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

### Gruppenabstimmung (Group tuning)
Gilt für eine `ToolKind` oder einen benutzerdefinierten Gruppennamen.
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

### Gegenstandsspezifische Abstimmung (Item specific tuning)
Gilt für eine spezifische Gegenstands-ID.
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

### Leere Hände (Empty hands)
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

### Arm-Mesh
Bewegt nur das Punchy-Arm-Mesh. Es bewegt den Gegenstand nicht.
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

## Posen-Felder
`transforms` und `armTransforms` verwenden diese Felder.

Gegenstandstransformationen
* `scale`, `offX`, `offY`, `offZ`
* `rotX`, `rotY`, `rotZ`
* `pivotX`, `pivotY`, `pivotZ`
* `physics` kann pro Seite eingestellt werden

Armtransformationen
* `scale`, `offX`, `offY`, `offZ`
* `rotX`, `rotY`, `rotZ`
* `pivot` wird für Arme ignoriert

## Physik-Optionen
Sie können Physik für eine Gruppe oder einen spezifischen Gegenstand einstellen.
Der Wert kann sein:
* Eine Zeichenkette wie `FULL_PENDULUM`
* Ein Objekt mit `name` und Abstimmungsfeldern
* Eine Liste von Objekten. Punchy verwendet das erste gültige

Physik-Felder
* `name` eines von `NONE`, `FULL_PENDULUM`, `FORWARD_PENDULUM`
* `limitDeg`, `limitDegUp`, `limitDegDown`, `force`, `speed`, `cameraSens`, `gravity`, `motionSens`, `invert`, `handSpace`, `enableCreaturePhysics`

Hinweise
* `limitDegUp` und `limitDegDown` ermöglichen es Ihnen, die Neigung nach oben und unten zu begrenzen.
* `handSpace: true` wendet das Pendel vor den Gegenstandsrotationen an.
* `enableCreaturePhysics: false` deaktiviert die Bewegung innerhalb von Kreatureneimern.

## ToolKind-Listen
Blockregeln
* Volle Blockwürfel verwenden immer `FULL_BLOCK`.
* Andere Blöcke können `BUILDING_BLOCKS`, `COLORED_BLOCKS`, `NATURAL_BLOCKS` oder `FUNCTIONAL_BLOCKS` verwenden, wenn der Vanilla-Tag übereinstimmt.
* Wenn nichts übereinstimmt, verwendet Punchy `BLOCK`.

Gegenstandsarten für `item` und `itemSpecific.kind`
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
* `armKind` ermöglicht es einem Gegenstand, eine andere Armlogik als seine Gegenstandsart zu verwenden.
* `armTransforms` bewegt den Arm und der Gegenstand folgt ihm.
* Verwenden Sie `F3 + T`, um Ressourcenpakete nach dem Bearbeiten von JSON neu zu laden.
* Benutzerdefinierte Animationen werden in `customAnimation` festgelegt und im Animationsleitfaden beschrieben.
* `customGroups` können in jeder Kompatibilitätsdatei definiert und in einer anderen verwendet werden.
