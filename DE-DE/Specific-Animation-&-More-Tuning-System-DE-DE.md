<a name="idtop"></a>

<div align="center">
<table>
<tr>
<td align="center"><a href="Home">🏠</a></td>
<td align="center"><a href="#idtop">⬆️</a></td>
<td align="center"><a href="Punchy!-Mod-Debug-Position-DE-DE">⬅️</a></td>
<td align="center"><a href="Punchy!-Model-Parts-Guide-DE-DE">➡️</a></td>
</tr>
</table>
</div>

<a name="idtop"> </a>
## Animationsdateien
Punchy lädt diese Dateien.

Animationen aus der ersten Person
* Basisdatei `assets/punchy/animations/player.animation.json`
* Packdateien `assets/minecraft/punchy/animations/*.animation.json`

Regeln zusammenführen
Punchy lädt zuerst die Basisdatei. Anschließend werden alle Paketdateien geladen und nach Clipnamen zusammengeführt. Wenn eine spätere Datei denselben Clipnamen hat, ersetzt sie den alten.

Nach Änderungen mit `F3 + T` neu laden.

## Verwendung des Punchy-BB-Modells
Das ist der einfache Ablauf. Sie erhalten das BB-Modell und die Standardanimation JSON von Punchy.

Downloads
 ```
https://github.com/punchy-mod/punchy-wiki/blob/main/player.animation.json
https://github.com/punchy-mod/punchy-wiki/blob/main/punchy-player.geo.bbmodel
```

BBModel-Notizen
* `right_arm` und `left_arm` sind die Hauptelemente, die die Arme des Spielers im Spiel steuern und die Animationen ausführen.
* In ihnen werden `itemgrip_right` und `itemgrip_left` verwendet, um Elemente anzuhängen und zu animieren.
* Diese Knochen senden Positions-, Rotations- und Skalierungsdaten an die Arm- und Gegenstandsnetze.
* Die 3D-Würfel im BB-Modell dienen nur zur visuellen Orientierung und werden im Spiel nicht verwendet.

1. Öffnen Sie das Punchy-BB-Modell in Blockbench.
2. Bearbeiten oder erstellen Sie Ihre Animationen.
3. Export nach `.animation.json` .
4. Legen Sie es unter `assets/minecraft/punchy/animations/` in Ihren Rucksack.
5. Rufen Sie den Clipnamen in `customAnimation` oder in `default_animations` auf.
6. Neu laden mit `F3 + T` .

Notizen
* Behalten Sie die gleichen Knochennamen bei.
* Wenn bereits ein Clipname vorhanden ist, wird dieser durch Ihre Datei ersetzt.

##customAnimation-Einträge
Sie können `customAnimation` innerhalb von `item` , `itemSpecific` oder `emptyHand` verwenden.
Das Feld `type` unterscheidet nicht zwischen Groß- und Kleinschreibung und ignoriert Leerzeichen, Bindestriche und Unterstriche.

Unterstützte Typen
* `attack` verwendet die Kombinationsreihenfolge `var_1`, `var_2`, `var_3`
  * Optional `critical_hit` für kritische Treffer
* `mining` verwendet `name` oder `var_1` (Legacy-Version)
* `mining_v2` verwendet `start`, `looping` und `end` für Animationsphasen
* `useItem` verwendet `name` oder `var_1`
* `eating` verwendet `start`, `looping` und `end` (optional `skip_blend_in`: wahr/falsch)
* `drinking` verwendet `start`, `looping` und `end` (optional `skip_blend_in`: wahr/falsch)
* `spear_charge` verwendet `stage_1`, `stage_2` und `stage_3`
* `hand_in` und `hand_out` spielen beim Gegenstandstausch
* `falling_on_ground` macht eine Schleife, während es zu Boden fällt
* `falling_on_water` macht eine Schleife, während es ins Wasser fällt, und fällt zurück auf den Boden
* `inspect` spielt auf der Prüftaste
* `triggerable` spielt auf einem benutzerdefinierten Schlüssel
* `idle` ist für animierte Artikelmodelle

Beispiel
 ```json
{
  "itemSpecific": {
    "minecraft:lantern": {
      "customAnimation": [
        { "type": "attack", "var_1": "lantern_attack_1", "var_2": "lantern_attack_2", "critical_hit": "lantern_attack_crit" },
        { "type": "mining_v2", "start": "lantern_mine_start", "looping": "lantern_mine_loop", "end": "lantern_mine_end" },
        { "type": "useItem", "name": "lantern_use" },
        { "type": "hand_in", "name": "lantern_hand_in" },
        { "type": "hand_out", "name": "lantern_hand_out" },
        { "type": "falling_on_ground", "name": "lantern_fall_ground" },
        { "type": "falling_on_water", "name": "lantern_fall_water" },
        { "type": "inspect", "name": "lantern_inspect" },
        { "type": "triggerable", "name": "lantern_trigger", "key": "G" }
      ]
    }
  }
}
```

Wichtige Hinweise
* `useItem` ist der einzig gültige Verwendungstyp.  `use` wird ignoriert.
* `loop_speed_max` und `loop_speed_ramp` funktionieren nur bei sich wiederholenden Clips.
* Wenn der Clip nicht existiert, verwendet Punchy seine Standardlogik.
* Es wird nur der erste Eintrag jedes Typs verwendet, mit Ausnahme von `triggerable`, der nach Schlüssel übereinstimmt.
* Für das Targeting umbenannter Elemente in `itemSpecific` verwenden Sie `renamed` und ein eindeutiges Schlüsselsuffix wie `minecraft:totem_of_undying#patrick`.

## Standardanimationen (default_animations)
Sie können globale Standardanimationen für den Player direkt im JSON definieren, ohne Element für Element anzugeben. Dies wird im Stammverzeichnis der Kompatibilitätsdatei abgelegt:

```json
{
  "default_animations": [
    {
      "type": "mining_v2",
      "start": "new_punch_start",
      "looping": "new_punch_loop",
      "end": "new_punch_end"
    },
    {
      "type": "attack",
      "var_1": "new_punch_attack"
    },
    {
      "type": "eating",
      "skip_blend_in": true,
      "start": "eat_start",
      "looping": "eat_loop",
      "end": "eat_end"
    },
    {
      "type": "drinking",
      "skip_blend_in": true,
      "start": "drink_start",
      "looping": "drink_loop",
      "end": "drink_end"
    }
  ]
}
```

## Linke und rechte Suffixe
Wenn Sie `_left` oder `_right` hinzufügen, verwendet Punchy die Hand, die die Aktion ausgelöst hat.
Wenn Sie keine Suffixe hinzufügen, wird `name` unverändert verwendet.
Wenn der ausgewählte Clip `dual_handed` hat, wird er mit beiden Händen abgespielt.

## Auslösbare Tasten
Beispiele für gültige Schlüssel
* `G`, `H`, `1`, `0`
* `F1` bis `F25`
* `INSERT`, `HOME`, `PAGEUP`, `PAGEDOWN`, `END`
* `NUMPAD5`, `KP5`, `KEY.KEYPAD.5`

Wenn mehrere auslösbare Einträge vorhanden sind, verwendet Punchy den ersten, der zum Schlüssel passt.

## Letztes Bild halten
Sie können `loop` auf `hold_on_last_frame` setzen, um bei der letzten Pose einzufrieren.

Beispiel
 ```json
{
  "animations": {
    "shield_hold": {
      "loop": "hold_on_last_frame",
      "bones": {}
    }
  }
}
```

## Effekte und Zeitleiste
Punchy liest Effekte von `effects` , `effect` , `events` , `event` und `timeline` .
Sie können eine Zeichenfolge, ein Array oder ein Objekt verwenden. Verwenden Sie Semikolons, um mehrere Effekte in einer Zeichenfolge zu trennen.

Häufige Auswirkungen
* `dual_handed`
* `sync_walk_arms` (mit `dual_handed` verwenden, um beide Arme beim Gehen/Sprint/kameragesteuerten Schwanken mit leichteren Bewegungen synchron zu halten)
* `disable_tuning`
* `disable_arm_tuning`
* `start_mesh_animation`, `loadstart`, `load_start`
* `left_switch_item_<id>` und `right_switch_item_<id>`
* `hide_left_switch_item` und `hide_right_switch_item`
* `hide_item`

Beispiel für eine Zeitleiste
 ```json
{
  "animations": {
    "swap_demo": {
      "timeline": {
        "0.2": "right_switch_item_minecraft:torch",
        "0.7": "hide_right_switch_item"
      }
    }
  }
}
```

Beispiel für einen Zweihand-Synchronlauf
 ```json
{
  "animations": {
    "inspect_dual_demo": {
      "timeline": {
        "0.0": "dual_handed;sync_walk_arms;"
      }
    }
  }
}
```

## Soundeffekte
Sie können `sound_effects` im Animations-JSON hinzufügen.

Beispiel
 ```json
{
  "animations": {
    "charge": {
      "sound_effects": {
        "0.0": "load_bow",
        "0.6": { "effect": "pancada_chaves" }
      }
    }
  }
}
```

Gute Regeln
* Punchy liest `assets/punchy/sounds/animationssounds/<name>.ogg` .
* Wenn Sie neue Soundnamen hinzufügen, schließen Sie `assets/punchy/sounds.json` .json `.son` ein.