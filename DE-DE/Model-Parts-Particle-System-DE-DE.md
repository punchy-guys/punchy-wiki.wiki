<a name="idtop"></a>

<div align="center">
<table>
<tr>
<td align="center"><a href="Home">🏠</a></td>
<td align="center"><a href="#idtop">⬆️</a></td>
<td align="center"><a href="Model-Parts-Bedrock-Items-System-API-DE-DE">⬅️</a></td>
<td align="center"><a href="Home">➡️</a></td>
</tr>
</table>
</div>

Dokumentation für das von Punchy Model Parts / Bedrock Items verwendete Partikelsystem.

Dieses Dokument beschreibt die JSON-Partikel-API (Low-Code) für Punchy Model Parts/Bedrock Items.
Der Schwerpunkt liegt hier auf der Erstellung von Ressourcenpaketen (Requisiten, Formate, Beispiele und erwartetes Verhalten), wobei der Schwerpunkt auf dem Verhalten öffentlicher APIs und der JSON-Erstellung liegt.

## Wo konfigurieren

### Definition (Element JSON)

Typische Datei:

- `assets/.../model_parts_items/definitions/*.json`

Akzeptierte Felder in der JSON-Definition:

- `particle`
- `particles`
- `particle_effects`
- `particle_emission`
- `particleEmission`

Jedes Feld oben akzeptiert:

- vollständige Zeichenfolge: `"particle(type=minecraft:smoke, ...)"` ,
- Kurzzeichenfolge mit `=`: `"type=minecraft:smoke, bone=fogo"`,
- einfache Partikel-ID-Zeichenfolge: `"minecraft:smoke"`,
- JSON-Objekt,
- gemischtes Array mit einer der oben genannten Kombinationen.

## Akzeptierte Formate in der Definition (JSON-Objekt)

Beispielobjekt:

```json
{
  "type": "minecraft:flame",
  "bone": "fogo",
  "rate": 8,
  "count": 1,
  "triggers": { "mining": true }
}
```

Dieses Objekt wird direkt von der API akzeptiert (Sie müssen Zeichenfolgen nicht manuell schreiben).

### Wichtige Regeln für das Objektformat

- `enabled: false` deaktiviert den gesamten Eintrag (er wird ignoriert).
- Primitive Werte ( `string` , `number` , `boolean` ) werden direkt konvertiert.
- Akzeptierte Vektorformate:
- 3-Werte-Array `[x, y, z]`
- Objekt `{ "x": ..., "y": ..., "z": ... }`
- `triggers` (Objekt) erhält eine spezielle Behandlung und generiert `trigger_*`-Tokens.
- `on_animation` (Objekt) erhält eine spezielle Behandlung und generiert `on_animation_name` / `on_animation_timecode` .

### Ignorierte Felder im Objektformat (Definition)

Im Definitionsobjektformat werden diese Felder absichtlich ignoriert:

- `emissive_strength`
- `emission_strength`
- `emissive_blur`
- `emission_blur`
- `emissive_clamp`
- `emission_clamp`

Hinweise:

- Dies gilt für `JSON object`-Einträge in Definitionen
– Um das Authoring einfach und geräuscharm zu halten, bevorzugen Sie den JSON/Compat-Flow

## Wie Emission funktioniert (Definition)

Für in der Definition deklarierte Partikel:

- `triggers` steuert, wann Emission erlaubt ist
- `emit_for` / `duration` begrenzt die Gesamtlebensdauer des Emitters
- `emit_interval` hat Priorität vor `rate`
- `rate` verwendet einen Akkumulator (FPS-unabhängig)
- ohne `rate` und ohne `emit_interval` wird höchstens einmal pro Tick ausgegeben (während die Trigger übereinstimmen)

Praktische Zusammenfassung:

- `rate`: „x Partikel pro Sekunde“
- `emit_interval`: „Eine Emission alle x Sekunden“
- ohne beides: „tickbasiert“

## Unterstützte Requisiten (Definitionen/kompatibles JSON) (1.21.11)

Nachfolgend finden Sie die vollständige Referenz für von der API unterstützte Requisiten.

## 1) Spawn-/Emissionsziel

### `type`

- Partikeltyp ( `minecraft:smoke` , `minecraft:flame` usw.)
- Standard: `minecraft:crit`

### `bone`

- Name des Referenzknochens/Modellteils
- Wenn in der generischen Artikelkompatibilität leer, fallen mehrere Fälle auf die Artikelmitte zurück

### `target` / `emit_target`

Verknüpfung zum Definieren, woher das Partikel spawnt (hauptsächlich für Definition/Elementrendering):

- `bone`
- `item_center`
- `face:<direction>` (Bsp.: `face:north` )
- `faces:all` (zufälliges Gesicht)

Beispiele (Definition/kompatibles JSON):

```json
{
  "particles": [
    { "type": "minecraft:crit", "target": "item_center" },
    { "type": "minecraft:smoke", "target": "face:up" },
    { "type": "minecraft:flame", "target": "faces:all" }
  ]
}
```

### `target_type` / `emit_target_type`

Gleiche Idee wie `target` , aber explizit/separat.

Akzeptierte Werte (einschließlich Aliase):

- `bone`
- `item_center` ( `center` , `item` )
- `face_center` ( `face` )
- `all_faces` ( `faces` )

### `target_face` / `face` / `direction` / `dir`

Verwendetes Gesicht, wenn `target_type=face_center` .

Akzeptierte Wegbeschreibungen:

- `north` / `n`
- `south` / `s`
- `east` / `e`
- `west` / `w`
- `up` / `u` / `top`
- `down` / `d` / `bottom`

## 2) Zählen und Zufall

### `count` / `burst`

- Grundbetrag pro Emissionsereignis
- Standard: `1`
- Klemme: `0..120`
- Hinweis: Der Endwert folgt dem Faktor `ease + t` (mit Skalierungsanpassung je nach visuellem Kontext)

### `chance`

– Chance für die Aussendung des Ereignisses
- Standard: `1.0`
- Klemme: `0..1`

Beispiel (Definition/kompatibles JSON):

```json
{
  "particles": [
    {
      "type": "minecraft:crit",
      "count": 6,
      "chance": 0.25
    }
  ]
}
```

## 3) Position / Ausbreitung / Geschwindigkeit

### `offset`

- Spawn-Ursprungs-Offset (vec3)
- Standard: `0:0:0`

### `spread`

- Zufällige Ausbreitung auf Spawn (und teilweise auf Geschwindigkeit) angewendet
- Standard: `0:0:0`

Notiz:

- `spread` wirkt sich auf die vollständige Spawn-Position aus
- und beeinflusst auch die Geschwindigkeit mit einem `0.25`-Faktor

### `velocity`

- Anfangsgeschwindigkeit (vec3)
- Multipliziert mit dem Faktor `eased` ( `ease + t` )
- Standard: `0:0:0`

Beispiel (Definition/kompatibles JSON):

```json
{
  "particles": [
    {
      "type": "minecraft:smoke",
      "offset": [0, 0.05, 0],
      "spread": [0.01, 0.02, 0.01],
      "velocity": [0, 0.03, 0]
    }
  ]
}
```

## 4) Lokale Emissionsminderung (Ereignismaßstab)

### `ease`

– Kurve zur Berechnung des Faktors `eased` aus `t`
- Standard: `linear`

Implementierte Kurven:

- `linear`
- `ease_in_quad`
- `ease_out_quad`
- `ease_in_out_cubic`

Jeder andere Name:

- Fällt auf lineares Verhalten zurück (kein Fehler)

### `t`

- Parameter `0..1`, der von `ease` verwendet wird
- Standard: `1.0`
- Klemme: `0..1`

Praktischer Einsatz:

- steuert die Ereignisintensität (Anzahl/Geschwindigkeit usw.), ohne die Systemlogik zu ändern

## 5) Emission im Zeitverlauf (Rate/Intervall/Dauer)

### `rate` / `rate_per_sec` / `pps`

- Emissionsrate pro Sekunde
- Standard: `0`
- Klemme: `0..120`

### `emit_interval` / `emit_every_seconds` / `interval_seconds` / `spawn_every_seconds`

- Festes Intervall zwischen den Emissionen (Sekunden)
- Standard: `0`
- Klemme: `0..60`

### `emit_for` / `duration`

- Maximale Emitterdauer (Sekunden)
- Standard: `0` (kein zusätzliches Limit)
- Klemme: `0..30`

### `emit_ease`

- Emissionsrampenkurve über die Lebensdauer des Emitters
– Verwendet die gleichen Kurvennamen wie `ease`
– Relevanter für aktive Emitter (z. B. Emission gebunden an die Animationszeit)

### `emit_full_anim` / `emit_full_animation` / `full_anim` / `full_animation`

– Falls zutreffend, verlängert sich die Emission auf die gesamte Animationsdauer
– Am nützlichsten, wenn die Emission von der Animationszeit abhängt

Hinweis (Definition):

- Bei passiven Definitionsemittern sind `emit_ease` / `emit_full_animation` nicht der Hauptmechanismus
- Kontinuierliches Verhalten wird hauptsächlich durch `rate`, `emit_interval`, `triggers`, `emit_for` gesteuert

## 6) Partikellebensdauer und visuelle Darstellung

### `life` / `lifetime`

- Partikellebensdauer in Sekunden
- Standard: `1.1`
- Klemme: `0.05..60`

### `size`

- Anfangsgröße
- Standard: `0.028`
- Klemme: `0.001..2.0`

### `size_end`

- Endgültige Größe (interpoliert über die Lebensdauer mit `ease`)
- Standard: `0.006`
- Klemme: `0..2.0`

### `alpha`

- Erstes Alpha
- Standard: `0.95`
- Akzeptiert `0..1` (normal) und auch `0..255` (automatisch konvertiert)
- Endgültige Klemme: `0..1`

### `alpha_end`

- Endgültiges Alpha
- Standard: `0.0`
- Akzeptiert `0..1` (normal) und auch `0..255` (automatisch konvertiert)
- Endgültige Klemme: `0..1`

### `drag`

- Widerstand pro Tick (Delta-Zeit angepasst)
- Standard: `0.93`
- Klemme: `0..1.2`

Praktische Regel:

- `< 1.0` wird langsamer
- `= 1.0` kein Ziehen
- `> 1.0` beschleunigt (kann explosiv aussehen)

### `gravity`

- Simulation der Schwerkraft auf der Y-Achse
- Standard: `0.0`
- Klemme: `-2..2`

Notiz:

- positiver Wert bewegt sich nach oben (fügt Y hinzu)
- Negativer Wert bewegt sich nach unten

## 7) Beleuchtung / Helligkeit / emittierend

### `fullbright` / `full_bright`

- Ermöglicht eine Beleuchtung mit voller Helligkeit
- Standard: `true`

### `full_day_light` / `fulldaylight` / `day_fullbright` / `daylight_fullbright`

- Erzwingt volle Helligkeit nur tagsüber (0..12000) in Abmessungen mit Oberlicht
- Standard: `false`

### `light_percent` / `light_pct` / `light` / `brightness_percent`

- Kombiniert weltweit gesampelte Beleuchtung mit voller Helligkeit
- Interner Standard: `-1` (nicht gesetzt)
- Klemme, sofern vorhanden: `0..100`

Beispiele:

- `light_percent=0` -> nur Weltbeleuchtung
- `light_percent=50` -> 50 % Mischung
- `light_percent=100` -> Vollhelligkeit

### `emissive_strength` / `emission_strength` / `emissive` / `strength`

- Intensität der emittierenden Überlagerung
- Standard: `100`
- Klemme: `0..100`

### `emissive_blur` / `emission_blur` / `blur`

- Ermöglicht besonders emittierendes Unschärfeglühen
- Standard: `false`

### `emissive_clamp` / `emission_clamp` / `clamp`

- Klemmensteuerung für die emittierende Putzschicht
- Standard: `true`

Notiz:

– Das zusätzliche Emissions-Overlay wird nur angezeigt, wenn `fullbright` (oder aktives `full_day_light`) aktiviert ist und `light_percent` die Helligkeit nicht unter ~100 begrenzt

## 8) Farbe und Textur

### `texture`

- Benutzerdefinierte Partikeltextur
- Akzeptiert `namespace:path`
- Kann ein direkter Pfad oder ein Teilpfad sein

Beispiele:

- `minecraft:particle/flame`
- `minecraft:textures/particle/flame.png`
- `minecraft:punchy/particles/blue_glow`

### `tint` / `color` / `rgb`

- Multiplikative Farbe (vec3 im Bereich `0..1`)
- Klemme pro Kanal: `0..1`

Beispiel (Definition/kompatibles JSON):

```json
{
  "particles": [
    {
      "type": "minecraft:smoke",
      "tint": [0.2, 0.7, 1.0]
    }
  ]
}
```

### Reihenfolge der Texturauflösung

Wenn `texture` bereitgestellt wird:

1. Versuchen Sie es mit dem direkten Pfad ( `namespace:path(.png)` )
2. Versuchen Sie es mit `namespace:textures/<path>.png`
3. Versuchen Sie es mit `namespace:textures/particle/<path>.png`
4. Zusätzliche Kompatibilität für Pfade, die mit `particle/...` -> `textures/particle/...` beginnen

Wenn keine vorhanden sind, behält es die explizite ID als Fallback bei (fügt bei Bedarf `.png` hinzu).

Wenn `texture` NICHT bereitgestellt wird:

1. Probieren Sie `assets/<ns>/particles/<type>.json` aus und verwenden Sie die erste Textur
2. Versuchen Sie es mit `textures/particle/<type>.png`
3. Versuchen Sie es mit `textures/particle/<type>_0.png`
4. Heuristischer Fallback nach Namen ( `soul`, `smoke`, `campfire/ash`)
5. Letzter Fallback: Standardflammentextur

### Automatische Tönung (Sonderfall)

Wenn `tint` nicht definiert ist:

- Einige Lavapartikeltypen ( `falling_lava` , `landing_lava` usw.) erhalten eine automatische Tönung
- sonst bleibt es weiß ( `1,1,1` )

## 9) Orbitale Bewegung (Orbit)

### `motion` / `movement` / `motion_mode`

Werte:

- `linear` (Standard)
- `orbit`

Akzeptierte Aliase:

- `default`, `drag` -> `linear`
- `orbital`, `circle` -> `orbit`

### `motion_space` / `orbit_space`

– Platzbedarf für `orbit_axis` und `orbit_center`
- Standard: `bone`

### `orbit_radius` / `radius`

- Umlaufbahnradius
- Klemme: `0..4`

### `orbit_speed` / `angular_speed`

- Winkelgeschwindigkeit (angewendet als Rad/Tick)
- Klemme: `-20..20`

### `orbit_axis` / `axis`

- Orbitachse (vec3)
- Standard: `0:1:0`

### `orbit_phase` / `phase`

- Anfangsphase in Grad
- Keine Klemme (Schwimmer)

### `orbit_center` / `center_offset` / `motion_center`

- Versatz der Umlaufbahnmitte (vec3)
- Zum Emissionszentrum hinzugefügt

Beispiel (Definition/kompatibles JSON):

```json
{
  "particles": [
    {
      "type": "minecraft:end_rod",
      "bone": "fogo",
      "motion": "orbit",
      "orbit_radius": 0.05,
      "orbit_speed": 2.0,
      "orbit_axis": [0, 1, 0],
      "orbit_phase": 90,
      "rate": 10,
      "life": 0.8
    }
  ]
}
```

## 10) Trigger (Definitions- und Token-artige Felder)

Sie können Trigger wie folgt konfigurieren:

- Direkte Felder ( `trigger_jump=true` usw.) in JSON
- `triggers`-Objekt in der JSON-Definition

### Unterstützte Trigger

- `jump` (Impuls)
- `landing` (Impuls)
- `walking` (kontinuierlich)
- `sprinting` (kontinuierlich)
- `swimming` (kontinuierlich)
- `falling` (kontinuierlich, optional `min_blocks` )
- `attacking` (Impuls)
- `useItem` (kontinuierlich, pro Hand, die den Gegenstand verwendet)
- `mining` (Hybrid: kontinuierlich + Impuls)
- `biome` (kontinuierlicher Filter)

### Allgemeine Trigger-Aliase (API)

- `trigger_jump` , `jump`
- `trigger_landing` , `landing`
- `trigger_walking`, `walking`, `walkgin` (Tippfehler-Alias wird unterstützt)
- `trigger_sprinting`, `sprinting`
- `trigger_swimming`, `swimming`, `swiming` (Tippfehler-Alias wird unterstützt)
- `trigger_falling` , `falling`
- `trigger_attacking`, `attacking`, `attack`
- `trigger_use_item`, `trigger_useitem`, `use_item`, `useitem`
- `trigger_mining`, `mining`

### `falling` mit minimalen Blöcken

Im `triggers`-Objekt akzeptiert:

```json
"triggers": {
  "falling": { "min_blocks": 3 }
}
```

Akzeptierte Aliase für `min_blocks` im Objekt:

- `min_blocks`
- `minBlocks`
- `min_height`
- `minHeight`
- `min`

### `biome` akzeptierte Formate

Akzeptiert:

- Zeichenfolge: `"minecraft:badlands"`
- Array: `["minecraft:badlands", "#minecraft:is_overworld"]`
– Einzelbiomobjekt: `{ "name": "minecraft:badlands" }`
- Listenobjekt: `{ "names": ["minecraft:badlands"] }`
- Alias-Listenobjekt: `{ "biomes": ["minecraft:badlands"] }`

Biome-Tags mit `#` werden ebenfalls unterstützt.

### `trigger_mode` / `trigger_logic` / `triggers_mode` / `triggers_logic`

Steuert, wie Trigger kombiniert werden:

- Standard: `ALL` (alle konfigurierten Trigger müssen übereinstimmen)
- `any` / `or`: Jeder konfigurierte Trigger kann übereinstimmen

Beispiel (Definition/kompatibles JSON):

```json
{
  "particles": [
    {
      "type": "minecraft:crit",
      "trigger_walking": true,
      "trigger_sprinting": true,
      "trigger_mode": "any"
    }
  ]
}
```

## 11) Animationstrigger ( `on_animation` )

Unterstützt die Auslösung nach Animationsname + Timecode.

### Akzeptierte JSON-Formulare (empfohlen)

Kurzform in einem String-Feld:

```json
{
  "particles": [
    {
      "type": "minecraft:crit",
      "on_animation": "nome_da_animacao@0.25"
    }
  ]
}
```

Oder in direkte Felder aufteilen:

```json
{
  "particles": [
    {
      "type": "minecraft:crit",
      "on_animation_name": "nome_da_animacao",
      "on_animation_timecode": 0.25
    }
  ]
}
```

Akzeptierte Aliase:

- `on_animation_name` / `trigger_animation_name` / `animation_name`
- `on_animation_timecode` / `trigger_animation_timecode` / `animation_timecode` / `timecode`
- `on_animation` / `trigger_on_animation`

### Akzeptierte Objektform in der Definition

```json
"on_animation": {
  "name": "mining_forward",
  "timecode": 0.15
}
```

Hinweise:

- vergleicht den Namen des aktuellen Animationsclips (ohne Berücksichtigung der Groß-/Kleinschreibung)
- unterstützt Looping-Clips (das System übernimmt den Zeitumbruch)
- verhält sich wie ein Impulsauslöser (nicht kontinuierlich)

## 12) Fortgeschrittene Requisiten (normalerweise nur zur Feinabstimmung)

Diese Requisiten existieren und werden unterstützt, sind aber fortgeschritten:

### `ignore_model_rotation_for_emit` / `ignore_model_rotation` / `emit_ignore_model_rotation` / `no_model_rot_emit`

- Standard: `true`
– Beeinflusst die Anwendung der Offset-/Emissionszentrumsausrichtung in der In-Hand-Pipeline
- Kann hilfreich sein, wenn die Drehung von Gegenständen zu visuellen Abweichungen führt

### `synthetic_world_local` / `fake_world_local` / `pseudo_world_local`

- Standard: `true`
- Spezialmodus für visuelle Stabilität im lokalen Raum (insbesondere in einigen Kamera-/Shader-Szenarien)

### `lock_in_model` / `lock_model` / `pinned_in_model`

- Standard: `false`
- Bei `true` ist das Partikel an das Modell/den Gegenstand gebunden (keine Kamera-/Weltdrift).
- Dynamische Simulation ist deaktiviert:
  - keine `velocity` / `drag` / `gravity` Bewegung
  - keine Umlaufbahn
  - keine `size_end` / `alpha_end` Interpolation
  - keine rahmenbasierte Texturanimation
- `life` wird praktisch irrelevant (das Partikel bleibt für die Lebensdauer des Emitters bestehen).
– Wenn weder `rate` noch `emit_interval` konfiguriert sind, führt der Emitter einen einzelnen Spawn durch (keinen Respawn bei jedem Tick).

### `world_preview_behind_local` / `world_layer_behind_local` / `world_behind_local` / `release_preview_layer`

- Standard: `true`
- Steuert die World-Pass-Vorschau hinter der lokalen Ebene (erweitertes visuelles Verhalten)

### `world_preview_bias` / `world_layer_bias` / `behind_local_bias` / `release_preview_bias`

- Interner Standard: `0.0015`
- Klemme: `0..0.05`

Notiz:

- Bei dieser Gruppe handelt es sich um eine erweiterte Konfiguration
– In der aktuellen `1.21.11`-Pipeline wurde ein Teil des Ablaufs für verzögerte Veröffentlichung/Weltvorschau vereinfacht/deaktiviert, um Abweichungen zu vermeiden
– Verwenden Sie diese nur, wenn Sie visuelle Artefakte beheben

## Wichtige Standardeinstellungen (kurze Zusammenfassung)

- `type = minecraft:crit`
- `count = 1`
- `chance = 1.0`
- `ease = linear`
- `t = 1.0`
- `life = 1.1`
- `size = 0.028`
- `size_end = 0.006`
- `alpha = 0.95`
- `alpha_end = 0.0`
- `drag = 0.93`
- `gravity = 0.0`
- `fullbright = true`
- `offset_space = bone`
- `velocity_space = world`
- `motion_mode = linear`
- `motion_space = bone`
- `orbit_axis = 0:1:0`

## Beispiele

### Beispiel 1: einfacher Rauch auf einem Knochen (Definition/kompatibles JSON)

```json
{
  "particles": [
    {
      "type": "minecraft:smoke",
      "bone": "fogo",
      "rate": 18,
      "count": 1,
      "life": 1.2,
      "size": 0.03,
      "size_end": 0.01,
      "alpha": 0.95,
      "alpha_end": 0.0,
      "drag": 0.93,
      "gravity": -0.01,
      "offset": [0, 0, 0],
      "spread": [0.01, 0.01, 0.01]
    }
  ]
}
```

Was es tut:

- stößt ständig Rauch aus
- Jedes Partikel spawnt mit einer gewissen Zufälligkeit ( `spread` )
- Partikel verblassen und schrumpfen mit der Zeit

### Beispiel 2: Benutzerdefiniertes blaues Leuchten mit Mining-Trigger (Definitionsobjekt)

```json
{
  "particles": [
    {
      "type": "minecraft:falling_lava",
      "bone": "fogo",
      "rate": 10,
      "count": 1,
      "fullbright": true,
      "texture": "minecraft:punchy/particles/blue_glow",
      "tint": [0.25, 0.55, 1.0],
      "triggers": {
        "mining": true
      }
    }
  ]
}
```

Was es tut:

– wird nur ausgegeben, während `mining` aktiv ist
- Verwendet eine benutzerdefinierte Textur
- färbt das Teilchen blau

### Beispiel 3: Staub erst nach einem höheren Sturz

```json
{
  "particles": [
    {
      "type": "minecraft:campfire_cosy_smoke",
      "target": "item_center",
      "rate": 8,
      "count": 1,
      "triggers": {
        "falling": { "min_blocks": 3 }
      }
    }
  ]
}
```

Was es tut:

- Wird bei kleinen Stürzen nicht aktiviert
- beginnt zu emittieren, nachdem der Abfall den Schwellenwert überschreitet

### Beispiel 4: Auslösen im genauen Moment der Animation

```json
{
  "particles": [
    {
      "type": "minecraft:crit",
      "count": 8,
      "chance": 1.0,
      "on_animation": {
        "name": "attack_right",
        "timecode": 0.12
      }
    }
  ]
}
```

Was es tut:

- Gibt zur Animationszeit/zum Animationsbild einen Burst aus
- gut gegen Schlagfunken, Schnittstaub usw.

### Beispiel 5: Umlaufbahn um das Objektzentrum

```json
{
  "particles": [
    {
      "type": "minecraft:end_rod",
      "target": "item_center",
      "rate": 6,
      "life": 0.8,
      "motion": "orbit",
      "orbit_radius": 0.05,
      "orbit_speed": 3.0,
      "orbit_axis": [0, 1, 0],
      "orbit_phase": 45,
      "fullbright": true,
      "tint": [0.5, 1.0, 0.9]
    }
  ]
}
```

## Praktische Workflow-Tipps

1. Beginnen Sie einfach:
- `type`, `bone/target`, `rate`, `life`, `size`, `alpha`

2. Fügen Sie dann Bewegung hinzu:
- `offset`, `spread`, `velocity`

3. Verfeinern Sie dann die visuelle Darstellung:
- `texture`, `tint`, `fullbright`, `light_percent`

4. Erst dann erweiterte Funktionen nutzen:
- `motion=orbit`
- `trigger_mode=any`
- `on_animation`
- Erweiterte, visuell kompatible Requisiten

## Fehlerbehebung

### „Es erscheint nichts“

Checkliste:

- gültiges `type` ( `minecraft:smoke` usw.)
- `count > 0`
- `chance > 0`
- `alpha > 0` und `size > 0`
- Die Auslösebedingung tritt tatsächlich ein
- Pakete mit `F3 + T` neu laden

### „Trigger löst nicht aus“

- Bestätigen Sie, ob Sie `triggers` (Objekt) oder `trigger_*` (direkte Felder) verwenden.
– Wenn Sie mehrere Trigger verwenden, beachten Sie, dass der Standardwert `ALL` ist
- Testen Sie `trigger_mode=any`
- Für `attacking` benötigen Sie ein gültiges, beschädigbares Ziel
- Für `useItem` müssen Sie einen Artikel aktiv nutzen (Nutzung halten)
- Für `mining` benötigen Sie einen aktiven Mining-Status / das Zielen auf einen Block

### „Benutzerdefinierte Textur wird nicht angezeigt“

- Testen Sie mit vollständigem Namespace-Pfad
- Überprüfen Sie `.png`
- Bestätigen Sie den Dateispeicherort unter `assets/<namespace>/...`
- Versuchen Sie es mit explizitem `textures/particle/...`

### „Emission/Helligkeit sieht falsch aus“

- `fullbright` steuert einen Großteil des Endergebnisses
- `light_percent` kann die Helligkeit begrenzen (z. B.: 50)
- `emissive_*`-Objektfelder in Definitionen werden ignoriert (bevorzugen Sie `fullbright` / `light_percent` in JSON, um Rauschen zu reduzieren)