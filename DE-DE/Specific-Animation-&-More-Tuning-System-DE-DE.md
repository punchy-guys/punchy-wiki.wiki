<a name="idtop"></a>
<table align="center"><tr><!-- NAVIGATION BAR -->
        <td align="center"><!-- PREVIOUS PAGE -->
                <a href="Punchy!-Mod-Debug-Position-DE-DE">
                <img height="30px" src="https://psop.uk/wi-l" alt="Previous page" title="Previous page"></a></td>
        <td align="center"><!-- HOME -->
                <a href="Home">
                <img height="30px" src="https://psop.uk/wi-h" alt="Home" title="Home"></a></td>
        <td align="center"><!-- NEXT PAGE -->
                <a href="Punchy!-Model-Parts-Guide-DE-DE">
                <img height="30px" src="https://psop.uk/wi-r" alt="Next page" title="Next page"></a></td>
</tr></table>
<br>
# Benutzerdefiniertes Animationssystem

Diese Seite zeigt, wie Sie Animationen in einem Ressourcenpaket hinzufügen oder ersetzen und wie Sie sie über `customAnimation` in der Kompatibilitäts-JSON aufrufen.

## Animationsdateien
Punchy lädt diese Dateien.

Erste-Person-Animationen
* Basisdatei `assets/punchy/animations/player.animation.json`
* Paketdateien `assets/minecraft/punchy/animations/*.animation.json`

Zusammenführungsregeln (Merge rules)
Punchy lädt zuerst die Basisdatei. Dann lädt es alle Paketdateien und führt sie nach Clip-Namen zusammen. Wenn eine spätere Datei denselben Clip-Namen hat, ersetzt sie den alten.

Laden Sie nach Änderungen mit `F3 + T` neu.

## Verwendung des Punchy-bbmodels
Dies ist der vereinfachte Workflow zur Nutzung der Animationsressourcen der Mod.

![Desktop2026-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/924318dd-9df9-4045-83fd-8c8ca31679f0)

Hinweise zum bbmodel
* `right_arm` und `left_arm` sind die Hauptknochen, die die Arme des Spielers im Spiel steuern und die Animationen ausführen.
* Innerhalb dieser werden `itemgrip_right` und `itemgrip_left` verwendet, um Gegenstände zu befestigen und zu animieren.
* Diese Knochen senden Positions-, Rotations- und Skalierungsdaten an die Arm- und Gegenstands-Meshes.
* Die 3D-Würfel im bbmodel dienen nur als visuelle Orientierungshilfe und werden im Spiel nicht verwendet.

### 📥 Dateien herunterladen
[**Klicke hier, um das Animationspaket herunterzuladen (.zip)**](https://github.com/punchy-mod/punchy-wiki/releases/download/Release/Punchy.Custom.Animation.Files.zip)

**Im Paket enthaltene Dateien:**
* `player.animation.json`
* `punchy-player.geo.bbmodel`

> ⚠️⚠️ **Die Verwendung des Global-Space zeichnet die Animation in Weltkoordinaten auf. Im Spiel wendet Punchy Knochentransformationen im Local-Space an und übernimmt zudem die Transformationen der Eltern-Objekte (Arm, Kamera usw.). Das bedeutet, dass bei einer Global-Animation die Transformationen doppelt angewendet werden: einmal durch die aufgezeichneten globalen Werte und ein zweites Mal durch die Eltern-Hierarchie. Das führt zu Offsets und Rotationen, die im Spiel verzerrt oder „kaputt“ aussehen. Für Punchy-Animationen müssen Sie im Local-Space animieren, damit die Keys relativ zum Eltern-Knochen gespeichert werden – genau so, wie das Spiel sie verarbeitet.** ⚠️⚠️

---

### 🎥 Erforderlich: Cameras Plugin
<img width="259" height="115" alt="Cameras Plugin" src="https://github.com/user-attachments/assets/1fd87141-8d22-4b45-bbb3-2f21eb6ad337" />

Stellen Sie sicher, dass Sie das **Cameras Plugin** installiert haben, bevor Sie das Modell öffnen, um die Erste-Person-Kamera zu aktivieren.

[Cameras Plugin auf GitHub](https://github.com/JannisX11/blockbench-plugins/tree/master/plugins/cameras.js)

---

### 🛠️ Workflow-Schritte
1. **Öffnen** Sie das Punchy bbmodel in Blockbench.
2. **Bearbeiten oder erstellen** Sie Ihre Animationen.
3. **Exportieren** Sie zu `.animation.json`.
4. **Platzieren** Sie die Datei in `assets/minecraft/punchy/animations/` innerhalb Ihres Pakets.
5. **Rufen** Sie den Clip-Namen in `customAnimation` auf.
6. **Laden** Sie mit `F3 + T` neu.

Hinweise
* Behalten Sie dieselben Knochennamen bei.
* Wenn ein Clip-Name bereits existiert, ersetzt Ihre Datei ihn.

## customAnimation Einträge
Sie können `customAnimation` innerhalb von `item`, `itemSpecific` oder `emptyHand` verwenden.
Das Feld `type` unterscheidet nicht zwischen Groß- und Kleinschreibung und ignoriert Leerzeichen, Bindestriche und Unterstriche.

Unterstützte Typen
* `attack` verwendet die Combo-Reihenfolge `var_1`, `var_2`, `var_3`
  * Optional `critical_hit` für kritische Treffer
* `mining` verwendet `name` oder `var_1`
* `useItem` verwendet `name` oder `var_1`
* `hand_in` und `hand_out` werden beim Gegenstandswechsel abgespielt
* `falling_on_ground` loopt beim Fallen auf den Boden
* `falling_on_water` loopt beim Fallen ins Wasser, fällt auf Boden zurück, falls nicht vorhanden
* `inspect` wird bei der Inspektionstaste abgespielt
* `triggerable` wird bei einer benutzerdefinierten Taste abgespielt
* `idle` ist für animierte Gegenstandsmodelle

Beispiel
```json
{
  "itemSpecific": {
    "minecraft:lantern": {
      "customAnimation": [
        { "type": "attack", "var_1": "lantern_attack_1", "var_2": "lantern_attack_2", "critical_hit": "lantern_attack_crit" },
        { "type": "mining", "name": "lantern_mining" },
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
* `useItem` ist der einzige gültige Verwendungstyp. `use` wird ignoriert.
* `loop_speed_max` und `loop_speed_ramp` funktionieren nur bei loopenden Clips.
* Wenn der Clip nicht existiert, verwendet Punchy seine Standardlogik.
* Nur der erste Eintrag jedes Typs wird verwendet, außer `triggerable`, der nach Taste übereinstimmt.

## Linke und rechte Suffixe
Wenn Sie `_left` oder `_right` hinzufügen, verwendet Punchy die Hand, die die Aktion ausgelöst hat.
Wenn Sie keine Suffixe hinzufügen, wird `name` so verwendet, wie er ist.
Wenn der gewählte Clip `dual_handed` hat, wird er mit beiden Händen abgespielt.

## Auslösbare Tasten (Triggerable keys)
Beispiele für gültige Tasten
* `G`, `H`, `1`, `0`
* `F1` bis `F25`
* `INSERT`, `HOME`, `PAGEUP`, `PAGEDOWN`, `END`
* `NUMPAD5`, `KP5`, `KEY.KEYPAD.5`

Wenn mehrere auslösbare Einträge existieren, verwendet Punchy den ersten, der mit der Taste übereinstimmt.

## Auf dem letzten Frame halten
Sie können `loop` auf `hold_on_last_frame` setzen, um auf der letzten Pose einzufrieren.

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
Punchy liest Effekte aus `effects`, `effect`, `events`, `event` und `timeline`.
Sie können eine Zeichenkette, ein Array oder ein Objekt verwenden. Verwenden Sie Semikolons, um mehrere Effekte in einer Zeichenkette zu trennen.

Häufige Effekte
* `dual_handed`
* `disable_tuning`
* `disable_arm_tuning`
* `start_mesh_animation`, `loadstart`, `load_start`
* `left_switch_item_<id>` und `right_switch_item_<id>`
* `hide_left_switch_item` und `hide_right_switch_item`
* `hide_item`

Beispiel für Zeitleiste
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

## Soundeffekte
Sie können `sound_effects` in der Animations-JSON hinzufügen.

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

Sound-Regeln
* Punchy liest `assets/punchy/sounds/animationssounds/<name>.ogg`.
* Wenn Sie neue Soundnamen hinzufügen, fügen Sie `assets/punchy/sounds.json` hinzu.
