<a name="idtop"></a>

<div align="center">
<table>
<tr>
<td align="center"><a href="Home">🏠</a></td>
<td align="center"><a href="#idtop">⬆️</a></td>
<td align="center"><a href="Bucket-Creatures-Physics-Wiki-Model-Parts-DE-DE">⬅️</a></td>
<td align="center"><a href="Model-Parts-Particle-System-DE-DE">➡️</a></td>
</tr>
</table>
</div>

Ausführlicher Leitfaden für Punchys Model Parts API (Bedrock-ähnliche Elemente), mit Schwerpunkt auf:

- `definitions` (Haupt-JSON)
- `geo` (Bedrock-Modell)
- `animations` (Grundgesteinsclips)
- `modelPartsAnimation` (Clip-Auswahl nach Status/Trigger)
- Pro-Knochen-Texturen / Texturanimation
- pro Knochen emittierend
- Physikhaken / Spezialknochen
- Partikel deklariert in `definition` (JSON)
- Integration mit `compat`

Dieses Dokument beschreibt die öffentliche JSON-Authoring-API (Low-Code) für Modellteile/Grundgesteinselemente.
Der Schwerpunkt liegt hier auf der Konfiguration von Ressourcenpaketen (Requisiten, Formate, Beispiele und erwartetes Verhalten), wobei der Schwerpunkt auf dem Verhalten öffentlicher APIs und der JSON-Erstellung liegt.
Model Parts kann man sich einfacher als eine 4-schichtige Low-Code-JSON-API vorstellen:

1. `definition` wählt Artikel, Geo, Textur, Animationen und Verhalten aus
2. `geo` definiert Knochen/Würfel (Bedrock-Modell)
3. `animations` definiert Clips (Rotation/Position/Skalierung)
4. `modelPartsAnimation` entscheidet, welcher Clip in jedem Status abgespielt werden soll (Leerlauf, Nutzung, Abbau, Fallen usw.)

In der Praxis gilt das System:

- Transformation anzeigen
- Knochenanimation
- Pro-Knochen-Texturen
- pro Knochen emittierend
- Physik-Feedback (Axolotl/Puffer)
- Partikel von `definition`

## Wo der Mod nach Dateien sucht

Das System lädt `definitions` aus jedem Namespace, solange der Pfad lautet:

- `punchy/model_parts_items/definitions/*.json`

Beispiel für ein allgemeines Ressourcenpaket:

- `assets/minecraft/punchy/model_parts_items/definitions/bucket_milk.json`

`geo` und `animations` werden von `Identifier` innerhalb von `definition` referenziert.

## Nutzungsübersicht

Bei normalem Gebrauch beträgt der Durchfluss:

1. Das Ressourcenpaket stellt `definition`, `geo` und `animations` bereit
2. `definition` verweist auf die Dateien und konfiguriert das Verhalten
3. `modelPartsAnimation` wählt Clips nach Status/Trigger aus
4. Das System wendet Animationen, Texturen, Emissionsstoffe und Partikel aus der Konfiguration an

## Empfohlene Ordnerstruktur (Ressourcenpaket)

```txt
assets/<namespace>/punchy/model_parts_items/
  definitions/
    my_item.json
  geo/
    my_item.geo.json
  animations/
    my_item.animation.json
  textures/
    base.png
    water.png
    glow.png
```

## `definition` (Haupt-JSON)

`definition` ist die Hauptdatei der Model Parts API.

### Erforderliche Felder (in der Praxis)

Damit ein `definition` gültig ist, erfordert die API Folgendes:

- `items` (oder `item` )
- `geo`
- `texture`

Wenn eines davon fehlt, wird `definition` verworfen.

### Unterstützte Felder der obersten Ebene (1.21.11)

## Artikelidentifikation und -zuordnung

- `items`: Array von Elementen/Tags
- `item`: einzelne Zeichenfolge (einfacher Alias)
- `customName`: exakte benutzerdefinierte Namensübereinstimmung (ohne Berücksichtigung der Groß- und Kleinschreibung)
- `name`: Alias für `customName`

## Hauptdateiverweise

- `geo`: `.geo.json` Datei `Identifier`
- `texture`: Basistextur (automatisch normalisiert)
- `animations`: Array von `.animation.json`-Dateien
- `animation`: einzelne Zeichenfolge (Alias)

## Modellteileanimation (Clip-Auswahl)

- `modelPartsAnimation`: Array von Einträgen (`CustomAnimationEntry`)

## Anzeige / Rendern / Verhalten

- `display`: Transformationen pro Hand (Artikelanzeige-ähnliche Schlüssel)
- `physicsFeedback`: Physik-Feedback (Axolotl)
- `fallingFeedBack`: Legacy-Alias (Tippfehler werden unterstützt)
- `fallingFeedback`: Legacy-Alias
- `disable_sprint_lateral_tilt`
- `keep_arm_tuning`
- `keep_trigger_arm_tuning`
- `keep_arm_tuning_l`
- `keep_arm_tuning_r`

Vorrang bei der Armabstimmung:

- `keep_arm_tuning_l` steuert nur den linken Arm
- `keep_arm_tuning_r` steuert nur den rechten Arm
- `keep_trigger_arm_tuning` optimiert weiterhin nur den Arm, der die Animation ausgelöst hat
- `keep_arm_tuning` fungiert als allgemeiner Fallback, wenn seitenspezifische Felder nicht festgelegt sind

## Per-Knochen-Textur und emittierend

- `bone_textures`
- `texture_anim`
- `bone_texture_anim`
- `bone_emission`
- `bone_mirror`

## Spezielle Knochen-/Pipeline-Kontrollen

- `disable_physics_bones`
- `disable_pendulum_bones` (Alias)
- `camera_transparent_bones`
- `inside_visible_bones` (Alias)

## Partikel in Definition (JSON)

- `particle`
- `particles`
- `particle_effects`
- `particle_emission`
- `particleEmission`

## Minimaldefinitionsbeispiel

```json
{
  "items": ["minecraft:water_bucket"],
  "geo": "minecraft:punchy/model_parts_items/geo/bucket_water.geo.json",
  "texture": "minecraft:punchy/model_parts_items/textures/baldes"
}
```

## Artikelübereinstimmung ( `items` / `item` )

Ein `definition` kann angewendet werden durch:

- Direkte Artikel-ID: `"minecraft:water_bucket"`
- Tag: `"#c:bucket"` (oder ein beliebiges gültiges Tag)

Beispiel:

```json
{
  "items": [
    "minecraft:cod_bucket",
    "#minecraft:fishes"
  ],
  "geo": "minecraft:punchy/model_parts_items/geo/bucket_cod.geo.json",
  "texture": "minecraft:punchy/model_parts_items/textures/baldes"
}
```

### Wie das Matching funktioniert (wichtiges Detail)

– Wenn ein `definition` für dieses Element `customName` hat, priorisiert das System benannte Definitionen
– Wenn benannte Definitionen für das Element vorhanden sind und keine mit dem aktuellen benutzerdefinierten Namen übereinstimmt, wird das Rendern möglicherweise blockiert (auch wenn eine generische Definition vorhanden ist).

Dies ist nützlich für:

- Varianten mit benutzerdefinierten Namen
- Spezielle Skins ohne CMD

## `customName` / `name`

Vergleichsregeln:

- verwendet den Artikel `CUSTOM_NAME`
- Vergleich ohne Berücksichtigung der Groß- und Kleinschreibung
- schneidet umgebende Leerzeichen ab

Beispiel:

```json
{
  "items": ["minecraft:bucket"],
  "customName": "Bucket of Stars",
  "geo": "minecraft:meupack/punchy/model_parts_items/geo/bucket_stars.geo.json",
  "texture": "minecraft:meupack/punchy/model_parts_items/textures/bucket_stars"
}
```

## `texture` (Basistextur) und Normalisierung

Die API normalisiert `texture` automatisch:

- Wenn es mit `punchy/model_parts_items/textures/` beginnt, stellt es nur `.png` sicher
- andernfalls wird `textures/` vorangestellt und `.png` sichergestellt

Äquivalent in der Praxis:

- `minecraft:punchy/model_parts_items/textures/baldes`
- `minecraft:punchy/model_parts_items/textures/baldes.png`

## `animations` / `animation`

Akzeptiert:

- `animations`: Array von `.animation.json`-Dateien
- `animation`: einzelne Zeichenfolge

Geladene Clips werden mit 2 Tasten registriert:

- `name` (Bsp.: `idle_axo` )
- `namespace:name` (Bsp.: `minecraft:idle_axo` )

Dadurch kann `modelPartsAnimation` auf Clips mit oder ohne Namespace verweisen.

## `display` (Anzeigetransformation pro Hand)

Format:

```json
{
  "display": {
    "thirdperson_righthand": {
      "rotation": [70, 0, 0],
      "translation": [0, 1.5, -1.75],
      "scale": [0.6, 0.6, 0.6]
    },
    "thirdperson_lefthand": {
      "rotation": [70, 0, 0],
      "translation": [0, 1.5, -1.75],
      "scale": [0.6, 0.6, 0.6]
    }
  }
}
```

### Von der API akzeptierte Schlüssel

Für jede Hand versucht die Definition:

- `thirdperson_righthand` (Fallback auf `firstperson_righthand`)
- `thirdperson_lefthand` (Fallback auf `firstperson_lefthand`)

Notiz:

– Was für den Model Parts-Renderer tatsächlich wichtig ist, ist `definition.display`
- `item_display_transforms` in `.geo.json` (häufig bei Bedrock-Exporten) wird von diesem System nicht verwendet

Wenn `display` nicht definiert ist:

– Renderer greift auf Vanilla-Item-Transformation zurück (`FIRST_PERSON_LEFT/RIGHT_HAND`)

## `modelPartsAnimation` (Clip-Auswahl nach Bundesstaat)

Dies ist der Kern der Model Parts-Animations-API.

Jeder `modelPartsAnimation`-Eintrag verwendet dieselbe `CustomAnimationEntry`-Struktur (aus dem benutzerdefinierten Animationssystem), einschließlich:

- `type`
- `name` / `animation` / `var_1` (Clipname)
- `keep_looping`
- `skip_blend_in`
- `skip_blend_out`
- `loop_speed_max`
- `loop_speed_ramp`
- `isJavaBlock`
- `disable_swim_animation`
- `disable_walk_on_water_animation`
- `disable_rain_dry_out`
- `disable_physics_bones` / `disable_pendulum_bones`
- Weltauslöser ( `in_water` , `inside_water` , `block_detection` , `weather_detection` , `time_detection` , `biome_detection` )
- Lokaler `items`-Filter pro Eintrag

### Reales Beispiel (Refined Buckets – vereinfacht)

```json
{
  "modelPartsAnimation": [
    {
      "type": "idle",
      "name": "idle_axo"
    },
    {
      "type": "falling",
      "name": "falling_puffer",
      "keep_looping": "falling_puffer_loop",
      "in_water": false
    }
  ]
}
```

### So wird der Clipname aufgelöst (Reihenfolge)

Für jeden Eintrag:

1. `animation`
2. `name`
3. `var_1`

Dann versucht das System:

1. `clipName_<left|right>` (Bsp.: `idle_axo_left`)
2. `clipName`

### Allgemeine `type`-Werte, die vom System verwendet werden

Von Zustandsmaschinen/-systemen natürlich verwendete Typen:

- `idle`
- `useItem`
- `useDrink`
- `useEat`
- `mining`
- `falling`
- `hand_in`
- `hand_out`

Hinweise:

- `type` ist normalisiert (Kleinbuchstaben + entfernt `_`, `-` und Leerzeichen).
- `in_water` wird als `idle`-Variante behandelt (Kompatibilitätsverhalten)

Äquivalente Beispiele:

- `"useDrink"`
- `"use_drink"`
- `"use-drink"`

### `keep_looping` (Intro + Schleife)

Nützliches Muster für 2-Phasen-Animationen:

- `name` Clip wird einmal abgespielt (Intro)
- Wenn es endet, wechselt das System zur Clip-in-Schleife `keep_looping`

Beispiel:

```json
{
  "modelPartsAnimation": [
    {
      "type": "falling",
      "name": "falling_intro",
      "keep_looping": "falling_loop"
    }
  ]
}
```

Systemdetails:

- `keep_looping` verwendet ein kleines Trigger-Kulanzfenster ( `KEEP_LOOP_FALSE_GRACE_TICKS` ), um Flimmern zu vermeiden

### Blend-Flags

- `skip_blend_in`: Einblendung von Schnitten/Nullen
- `skip_blend_out`: Ausblenden von Schnitten/Nullen

Allgemeine Verwendung:

- sofortige Reaktionen ( `falling` , `useDrink` )
- Vermeidung von Geisterbildern zwischen sehr unterschiedlichen Clips

## Welt löst in `modelPartsAnimation` aus

`modelPartsAnimation`-Einträge unterstützen Weltauslöser (gleiche Form wie benutzerdefinierte Animationen).

### 1) Wasser

- `in_water`: Wasserkontakt (robuste Prüfung; Proben um den Spieler herum)
- `inside_water`: Augen im Wasser (mit Grace-Ticks, wenn `true`)

Beispiel:

```json
{
  "modelPartsAnimation": [
    {
      "type": "idle",
      "name": "idle_underwater",
      "inside_water": true
    }
  ]
}
```

### 2) Wetter ( `weather_detection` )

Felder:

- `raining`
- `thundering`
- `clear`

Beispiel:

```json
{
  "modelPartsAnimation": [
    {
      "type": "idle",
      "name": "idle_rain",
      "keep_looping": "idle_rain_loop",
      "weather_detection": {
        "raining": true
      }
    }
  ]
}
```

Systemdetails:

- `raining=true` verwendet Grace Ticks, um das Flimmern zu reduzieren, wenn der Regen aufhört/umschaltet

### 3) Zeit ( `time_detection` )

Felder:

- `min`
- `max`
- `range` ( `[min, max]` )

Unterstützt Bereiche, die Mitternacht überschreiten.

Beispiel:

```json
{
  "modelPartsAnimation": [
    {
      "type": "idle",
      "name": "idle_night",
      "time_detection": {
        "range": [13000, 23000]
      }
    }
  ]
}
```

### 4) Block ( `block_detection` )

Felder:

- `block` (einzelne Zeichenfolge)
- `blocks` (Liste)
- `radius`
- `offsetX`
- `offsetY`
- `offsetZ`

Akzeptiert Artikel-IDs und Tags ( `#tag` ).

Beispiel:

```json
{
  "modelPartsAnimation": [
    {
      "type": "idle",
      "name": "idle_on_sand",
      "block_detection": {
        "blocks": ["minecraft:sand", "#minecraft:sand"],
        "radius": 1,
        "offsetY": -1
      }
    }
  ]
}
```

### 5) Biom ( `biome_detection` )

Felder:

- `biome` (einzelne Zeichenfolge)
- `biomes` (Liste)
- `radius`
- `offsetX`
- `offsetY`
- `offsetZ`

Akzeptiert Biom-IDs und Tags ( `#tag` ).

Beispiel (ähnlich wie Refined Buckets):

```json
{
  "modelPartsAnimation": [
    {
      "type": "idle",
      "name": "idle_cold",
      "inside_water": false,
      "biome_detection": {
        "biomes": [
          "minecraft:snowy_plains",
          "minecraft:ice_spikes"
        ],
        "radius": 2,
        "offsetY": 0
      }
    }
  ]
}
```

### Priorität zwischen Einträgen

Wenn mehrere Einträge desselben `type` übereinstimmen:

- Das System priorisiert denjenigen mit höherer Weltauslöserspezifität
- Spezifität zählt, wie viele dieser Felder vorhanden sind:
- `in_water`
- `inside_water`
- `block_detection`
- `weather_detection`
- `time_detection`
- `biome_detection`

Bei einer Bindung kann die Array-Reihenfolge Einfluss darauf haben, welches Array als Fallback fungiert.

## `geo` (Grundgesteinsgeometrie) – echte Unterstützung in 1.21.11

Das System unterstützt eine praktische Teilmenge der Grundgesteinsgeometrie.

### Erwartete Struktur

- root mit `minecraft:geometry` (Array)
- Es wird nur das erste Element verwendet
- muss `bones` haben

### Texturabmessungen

Lesen Sie aus:

1. `description.texture_width` / `description.texture_height`
2. Legacy-Fallback: Root `texture_width` / `texture_height`

### Unterstützt `bones`

Verwendete Knochenfelder:

- `name`
- `parent`
- `pivot`
- `rotation`
- `cubes`

### Unterstützt `cubes`

Verwendete Cube-Felder:

- `origin`
- `size`
- `inflate`
- `mirror`
- `pivot` (Pivot pro Cube)
- `rotation` (Rotation pro Würfel)
- `uv`

### Unterstütztes UV (2 Formate)

1. Einfaches UV (klassisches Bedrock):

```json
"uv": [0, 0]
```

2. UV pro Fläche:

```json
"uv": {
  "north": { "uv": [0, 0], "uv_size": [4, 4] },
  "south": { "uv": [4, 0], "uv_size": [4, 4] },
  "up":    { "uv": [0, 4], "uv_size": [4, 4], "uv_rotation": 90 }
}
```

Im UV-Bereich pro Fläche verwendet das System:

- `uv`
- `uv_size`
- `uv_rotation` (oder Alias `rotation` )

### Grundgestein -> Schlagkräftige Kompatibilitätshinweise

System konvertiert/spiegelt Koordinaten/Rotationen in den Systemraum:

- X-Position wird gespiegelt
- X- und Y-Rotationen werden gespiegelt (beim Geo-/Animationsimport)

Praktische Zusammenfassung:

- Von Bedrock exportierte Dateien funktionieren normalerweise
- Für die Feinabstimmung sind jedoch aufgrund der Spiegelung bzw. des Linkshänder-Verhaltens möglicherweise noch Tests erforderlich

### Was normalerweise ignoriert/nicht verwendet wird

Häufige Bedrock-Dateifelder, die dieses System nicht direkt verwendet:

- `item_display_transforms` innerhalb von `.geo.json`
- Editor-Metadaten
- Erweiterte Bedrock-Funktionen außerhalb von `bones/cubes/uv`

Verwenden Sie `definition.display` für Elementanzeigetransformationen.

## `animations` ( `*.animation.json` ) – echte Unterstützung in 1.21.11

Das Animationssystem akzeptiert mit einigen Anpassungen das Bedrock-Format.

### Erwartete Struktur

```json
{
  "format_version": "1.8.0",
  "animations": {
    "idle_axo": {
      "animation_length": 2.0,
      "loop": true,
      "bones": { ... }
    }
  }
}
```

### Unterstützte Felder auf Clipebene

- `animation_length`
- `loop`

`loop` akzeptiert:

- boolean ( `true` / `false` )
- string ( `"true"` , `"false"` )
- Sonderzeichenfolge: `"hold_on_last_frame"`

Wenn `loop = "hold_on_last_frame"`:

- Clip führt keine Schleife durch
- Hält den letzten Frame fest

### Unterstützte Knochenspuren

In `animations.<clip>.bones.<bone>`:

- `rotation`
- `position`
- `scale`

Jeder kann sein:

1. festes Array (gilt bei `0.0`)
2. Keyframe-Objekt mit Zeitschlüsseln ( `"0.0"` , `"0.5"` usw.)

### Unterstützte Keyframe-Werte

System akzeptiert:

- einfaches Array: `[x, y, z]`
- Objekt mit `post`
- Objekt mit `vector`
- Objekt mit `pre`

Beispiel (funktioniert):

```json
"position": {
  "0.0": { "post": [0, 0, 0], "lerp_mode": "catmullrom" },
  "0.5": { "post": [0, 1, 0], "lerp_mode": "catmullrom" }
}
```

### Wichtige Einschränkung: `lerp_mode`

System:

- akzeptiert das Objekt
- ignoriert aber derzeit `lerp_mode`
- und erstellt Keyframes mit `"linear"`-Interpolation

Wenn Sie `catmullrom` exportieren, wird dies akzeptiert, das System verwendet diese Kurve jedoch nicht in `1.21.11`.

### Ausdrücke in Animationen (Strings)

`position` / `rotation` / `scale` Komponenten können sein:

- Nummer
- numerische Zeichenfolge ( `"1.25"` )
– Ausdruck kompilierbar durch `AnimationExpression`

Beispiel (abhängig von Ihrem Anwendungsfall):

```json
"rotation": {
  "0.0": ["0", "0", "0"],
  "0.5": ["query.anim_time * 10", 0, 0]
}
```

Hinweise:

– Wenn die Zeichenfolge nicht als Ausdruck kompiliert wird, versucht das System, die Zeichenfolge numerisch zu akzeptieren
– Wenn beides fehlschlägt, wird auf `0` zurückgegriffen

## Zeitleiste in Animationsdateien (Effekte)

Das System akzeptiert weiterhin `timeline` und erfasst String-Effekte nach Zeit.

Versionshinweis für `1.21.11`:

- Timeline-Partikel von `.animation` sind deaktiviert
- JSON `on_animation` in Definitionspartikeln ist die Hauptquelle

Praktische Zusammenfassung:

- Möglicherweise ist `timeline` in der Datei vorhanden
- aber für Partikel bevorzugen Sie `particles` in `definition` + `on_animation`

## `bone_textures` (Pro-Knochen-Textur)

Ermöglicht das Austauschen von Texturen pro Knochen, ohne die gesamte Basistextur zu ersetzen.

### Akzeptierte Formate

### 1) Objekt (Karte)

```json
{
  "bone_textures": {
    "water": "minecraft:punchy/model_parts_items/textures/water",
    "fish": "minecraft:punchy/model_parts_items/textures/axos"
  }
}
```

### 2) Array (wird häufig in Beispielen verwendet)

```json
{
  "bone_textures": [
    {
      "texture": "minecraft:punchy/model_parts_items/textures/water",
      "bones": ["water"]
    },
    {
      "texture": "minecraft:punchy/model_parts_items/textures/baldes",
      "bones": ["bucket", "handle"]
    }
  ]
}
```

### Wie es im Renderer aufgelöst wird

- Jeder Knochen verwendet seine zugeordnete Textur (falls definiert)
- andernfalls erbt/fällt es durch die Hierarchie auf die Basistextur zurück
- Der Renderer löst die Textur pro Knochen unter Berücksichtigung der Hierarchie auf

## `texture_anim` und `bone_texture_anim` (vertikale Streifentexturanimation)

Diese Felder animieren Texturen nach Frame (z. B. Wasser, Lava).

### `texture_anim` (globaler Standard)

Gilt standardmäßig für Knochen/Texturen (sofern gültig):

- `frames`
- `frametime`
- `frame_height`

### `bone_texture_anim` (Pro-Bone-Override)

Gleiches Format, aber pro Knochen:

```json
{
  "bone_texture_anim": {
    "water": {
      "frames": 32,
      "frametime": 2,
      "frame_height": 16
    }
  }
}
```

### Wichtige Systemregeln

Damit die Animation funktioniert, überprüft der Renderer Folgendes:

- `frames > 1`
- `frametime > 0`
- Echt geladene Texturgröße
- `texturePixelHeight == frame_height * frames`

Wenn die Höhe nicht übereinstimmt, wird die Texturanimation ignoriert.

Dadurch werden fehlerhafte UV-Animationen vermieden.

## `bone_emission` (pro Knochen emittierend)

Steuert das Leuchten/Emittieren pro Knochen (getrennt von Partikeln).

### Format

```json
{
  "bone_emission": {
    "lava": 100,
    "strength": 100,
    "blur": false,
    "clamp": true
  }
}
```

### Sondertasten

- `strength` (Aliase: `intensity`, `brightness`) -> globale Skala `0..100`
- `blur` -> emittierende Unschärfe
- `clamp` -> emittierende Render-Layer-Klemme

### Knochenschlüssel

Jeder andere numerische Schlüssel wird als Knochenintensität behandelt:

- `0..100`

Verhalten:

- `1..15`: Grundglühen
- `> 15`: zusätzlicher Glanz

## `bone_mirror` (Überschreibung der Spiegelung des Animationsimports)

Der Importer wendet bereits Bedrock -> Systemspiegelung an.

`bone_mirror` existiert, um Fälle zu beheben, in denen ein bestimmter Bone einen Teil dieser Spiegelung behalten/entfernen sollte.

### Akzeptierte Formate

### 1) Einfacher boolescher Wert

```json
{
  "bone_mirror": {
    "meu_bone": false
  }
}
```

### 2) Objekt pro Aspekt

```json
{
  "bone_mirror": {
    "meu_bone": {
      "position": false,
      "rotation": true
    }
  }
}
```

Notiz:

- `false` auf `position` / `rotation` bewirkt, dass das System einen Teil der beim Import angewendeten Spiegelung „rückgängig macht“.
- Dies ist ein Feinabstimmungstool. Verwenden Sie es nur, wenn ein Knochen falsch gespiegelt ist

## `disable_physics_bones` / `disable_pendulum_bones`

Liste der Knochen, die keinen Einfluss auf die Elementphysik haben sollten (Pendel/Physik-Delta).

Kann definiert werden:

- in `definition` (global für den Artikel)
- im aktiven `modelPartsAnimation`-Eintrag (dynamisch pro Status)

Beispiel:

```json
{
  "disable_pendulum_bones": ["fish"]
}
```

Systemdetails:

- Aktiver `modelPartsAnimation`-Eintrag kann dieses Verhalten über `disable_physics_bones` überschreiben

## `camera_transparent_bones` / `inside_visible_bones`

Liste der Knochen, die mit besonderem Transparenz-/Sichtbarkeitsverhalten gerendert werden, wenn die Kamera in das Modell hineingeht.

Beispiel:

```json
{
  "camera_transparent_bones": ["inside", "water"]
}
```

Systemdetails:

- Hierarchie wird berücksichtigt (wenn ein Vorfahre aufgeführt ist, können Nachkommen das Verhalten erben)

## `physicsFeedback` (und Aliase)

Akzeptierte Felder:

- `physicsFeedback`
- `fallingFeedBack` (älterer Tippfehler)
- `fallingFeedback`

In `1.21.11`:

– Dieses Flag wird verwendet, um physikalisches Feedback zu Axolotl-ähnlichen Modellen zu ermöglichen (`axolModel`).
- Puffer verfügt über eine eigene dedizierte Status-/Pipeline-Integration im Renderer

Echtes Beispiel ( `Refined Buckets` ):

```json
{
  "items": ["minecraft:pufferfish_bucket"],
  "physicsFeedback": true,
  "geo": "minecraft:punchy/model_parts_items/geo/bucket_puffer.geo.json",
  "texture": "minecraft:punchy/model_parts_items/textures/baldes"
}
```

## Partikel in Modellteilen `definition` (JSON) [empfohlen]

Model Parts unterstützt Partikel, die direkt im `definition` deklariert werden, wobei dieselben Felder verwendet werden, die im Partikeldokument dokumentiert sind.

Akzeptierte Partikelfelder der obersten Ebene:

- `particle`
- `particles`
- `particle_effects`
- `particle_emission`
- `particleEmission`

### Aktuelle Empfehlung (1.21.11)

Verwenden Sie Partikel über `definition` + `on_animation` (JSON), weil:

– Timeline-Partikel in `.animation` sind im aktuellen System deaktiviert

### Beispiel: Wasserglühen auf `water` Knochen

```json
{
  "items": ["minecraft:water_bucket"],
  "geo": "minecraft:punchy/model_parts_items/geo/bucket_water.geo.json",
  "texture": "minecraft:punchy/model_parts_items/textures/baldes",
  "bone_textures": [
    {
      "texture": "minecraft:punchy/model_parts_items/textures/water",
      "bones": ["water"]
    }
  ],
  "particles": [
    {
      "type": "minecraft:end_rod",
      "bone": "water",
      "rate": 6,
      "life": 0.8,
      "size": 0.02,
      "size_end": 0.0,
      "alpha": 0.8,
      "alpha_end": 0.0,
      "fullbright": true,
      "tint": [0.45, 0.85, 1.0]
    }
  ]
}
```

### Beispiel: Burst zum Zeitpunkt der Animation ( `on_animation` )

```json
{
  "items": ["minecraft:milk_bucket"],
  "geo": "minecraft:punchy/model_parts_items/geo/bucket_milk.geo.json",
  "texture": "minecraft:punchy/model_parts_items/textures/baldes",
  "animations": [
    "minecraft:punchy/model_parts_items/animations/bucket_milk.animation.json"
  ],
  "particles": [
    {
      "type": "minecraft:crit",
      "bone": "milk",
      "count": 10,
      "chance": 1.0,
      "spread": [0.03, 0.03, 0.03],
      "on_animation": {
        "name": "drink_milk",
        "timecode": 1.58
      }
    }
  ]
}
```

### Beispiel: Partikel mit Weltauslöser

```json
{
  "particles": [
    {
      "type": "minecraft:splash",
      "bone": "water",
      "rate": 8,
      "triggers": {
        "swimming": true
      }
    }
  ]
}
```

Notiz:

- Partikel `triggers` werden vom Partikelsystem ausgewertet
– Dies ist unabhängig von den `modelPartsAnimation`-Triggern

## `compat` + Modellteile (wie sie zusammenarbeiten)

Model Parts ersetzt nicht `compat`; sie ergänzen sich.

Typische Verwendung (wie in `Refined Buckets` ):

- `compat.json` behandelt:
- Gegenstands-/Armtransformationen
- Physik (Pendel-/Kreaturenphysik)
- Benutzerdefinierte Armanimation (nicht Bedrock-Modellclip-Auswahl)

- `definition` behandelt:
- Geo/Textur/Animationen für Modellteile
- `modelPartsAnimation` (Modellclips)
- Texturen pro Knochen / emittierend / Partikel

### Praktische Regel

Verwenden Sie `compat` für „wie die Hand den Gegenstand hält“.

Verwenden Sie `definition` für „wie sich das 3D-Artikelmodell verhält“.

## Vollständiges Beispiel (vereinfacht)

```json
{
  "items": ["minecraft:milk_bucket"],
  "geo": "minecraft:punchy/model_parts_items/geo/bucket_milk.geo.json",
  "texture": "minecraft:punchy/model_parts_items/textures/baldes",
  "animations": [
    "minecraft:punchy/model_parts_items/animations/bucket_milk.animation.json"
  ],

  "bone_textures": [
    {
      "texture": "minecraft:punchy/model_parts_items/textures/baldes",
      "bones": ["handle", "outside", "bottom", "inside", "top"]
    },
    {
      "texture": "minecraft:punchy/model_parts_items/textures/milk",
      "bones": ["milk"]
    }
  ],

  "bone_texture_anim": {
    "milk": {
      "frames": 32,
      "frametime": 2,
      "frame_height": 16
    }
  },

  "modelPartsAnimation": [
    {
      "type": "idle",
      "name": "idle_axo",
      "disable_walk_on_water_animation": true,
      "disable_rain_dry_out": true
    },
    {
      "type": "useDrink",
      "name": "drink_milk",
      "skip_blend_in": true,
      "skip_blend_out": true
    }
  ],

  "particles": [
    {
      "type": "minecraft:cloud",
      "bone": "milk",
      "on_animation": {
        "name": "drink_milk",
        "timecode": 1.4
      },
      "count": 4,
      "spread": [0.02, 0.02, 0.02],
      "alpha": 0.8,
      "alpha_end": 0.0
    }
  ]
}
```

## Fehlerbehebung (Modellteile)

### „Nichts wird gerendert“

Checkliste:

- `items` / `item` vorhanden
- gültiges `geo`
- gültig `texture`
- Datei befindet sich unter `assets/<ns>/punchy/model_parts_items/definitions/*.json`
- Paket neu geladen ( `F3 + T` )

### „Modell erscheint, aber keine Animation“

- `animations` verweist auf die richtige Datei
- Clip ist in der Animationsdatei vorhanden
- `modelPartsAnimation` hat ein `type`-System, das tatsächlich verwendet wird (`idle`, `useItem`, `useDrink`, `mining`, `falling` usw.)
– Clipname existiert in `name` / `animation` / `var_1`

### „Animation vorhanden, aber Clip wird nicht abgespielt“

- Testen Sie für die linke Hand sowohl das Suffix `_left` als auch den Clip ohne Suffix
- Eintragsauslöser prüfen ( `inside_water` , `weather_detection` usw.)
- Überprüfen Sie den lokalen Filter `items` im Eintrag (falls verwendet).

### „Animierte Textur wird nicht animiert“

- Überprüfen Sie `frames`, `frametime`, `frame_height`
- Überprüfen Sie die tatsächliche Texturhöhe: muss mit `frame_height * frames` übereinstimmen
- Überprüfen Sie, ob der Knochen in `bone_textures` / `bone_texture_anim` zugeordnet ist

### „Animationsgesteuertes Partikel wird nicht ausgelöst“

- `particles` in `definition` verwenden, nicht Timeline in `.animation` (Timeline-Partikel deaktiviert in `1.21.11`)
- Vergleichen Sie `on_animation.name` mit dem tatsächlichen Clipnamen
- Überprüfen Sie `timecode`
- Zuerst ohne Auslöser testen ( `rate` ), um Spawn/Basis zu validieren

### „Geo-Anzeigetransformation wird nicht angewendet“

- `item_display_transforms` in `.geo` ist bei Exporteuren üblich, aber dieses System verwendet `definition.display`
– Wenn `display` fehlt, verwendet der Renderer die Vanilla-Transformation

## Einschränkungen und wichtiges Verhalten (1.21.11)

– Timeline-Partikel in `.animation` sind im aktuellen System deaktiviert.
– `lerp_mode` in Bedrock-Keyframes wird ignoriert (das System verwendet linear für importierte Keyframes).
– `definition.display` ist der offizielle Anzeigetransformationspfad für den Model Parts-Renderer.
– Ungültiges `definition` (`items`, `geo` oder `texture` fehlen) wird stillschweigend verworfen.
- Unbekannte Schlüssel werden oft stillschweigend ignoriert.
