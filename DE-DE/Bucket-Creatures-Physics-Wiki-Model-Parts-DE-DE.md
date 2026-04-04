<a name="idtop"></a>

<div align="center">
<table>
<tr>
<td align="center"><a href="Home">🏠</a></td>
<td align="center"><a href="#idtop">⬆️</a></td>
<td align="center"><a href="Punchy!-Resource-Pack-Models-and-Geo-Mapping-DE-DE">⬅️</a></td>
<td align="center"><a href="Model-Parts-Bedrock-Items-System-API-DE-DE">➡️</a></td>
</tr>
</table>
</div>

In dieser Anleitung wird erläutert, wie die Physik für Eimerkreaturen in der aktuellen Punchy-Pipeline korrekt funktioniert.

Aktueller Codestatus:
- Axolotl: verwendet `BedrockAxolPhysicsStateMachine` und erfordert eine Axolotl-Modellerkennung.
- Pufferfish: verwendet `BedrockPufferPhysicsStateMachine` und erfordert eine Puffermodellerkennung.
- Andere Kreaturen: haben noch keine dedizierte Zustandsmaschine (muss implementiert werden).

## 1. Definitionen (JSON)

Legen Sie in `model_parts_items/definitions/<your_model>.json` Folgendes fest:

```json
{
  "physicsFeedback": true
}
```

Vom Parser akzeptierte Schlüsselkompatibilität:
- `physicsFeedback` (empfohlen)
- `fallingFeedBack` (alt)
- `fallingFeedback` (alt)

Hinweis:
- Für Axolotl ist `physicsFeedback: true` erforderlich, um die Physik anzuwenden.
– Bei Kugelfischen ist die Erkennung derzeit an das aufgelöste Kugelfischmodell gebunden, aber `physicsFeedback: true` bleibt aus Gründen der zukünftigen Konsistenz erhalten.

## 2. Knochenstruktur – Axolotl

Erwartete Namen (Groß-/Kleinschreibung beachten):
- `fish`
- `head`
- `top_gills`
- `left_gills`
- `right_gills`
- `body`
- `legs_front`
- `legs_rear`
- `leg1`
- `leg2`
- `leg4`
- `leg5`
- `tail`

Wichtiger Vertrag:
- `head` muss das übergeordnete Element der Kiemen-/visuellen Kopfstruktur sein, um Drift zu vermeiden.
- `body` muss das übergeordnete Element der Hauptrumpf- und Beinstruktur sein.
- `leg1` / `leg2` / `leg4` / `leg5` sind die Arme/Beine, die für die angehobene Pose bei hohen Stürzen verwendet werden.
- `tail` sollte keine aggressive isolierte Physik erhalten; es sollte dem Körper durch Hierarchie folgen.

## 3. Knochenstruktur – Kugelfisch

Erwartete Basisnamen für die Puffererkennung:
- `fish` (Wurzel des Fischkörpers)
- `body`
- `left_fin` oder `fin_left`
- `right_fin` oder `fin_right`

Empfohlen:
- Verwenden Sie `fish` als Wurzel des Puffers (Körper + Flossen + zusätzliche Teile als untergeordnete Elemente).
- Halten Sie die Flossen in getrennten Knochen, damit sie eine Rückmeldung im Stil eines „kleinen Arms“ erhalten können.

## 4. Korrekte Hierarchie (lose Knochen vermeiden)

Praktische Regel:
- Alles, was „kleben“ muss, muss ein Kind des beweglichen Knochens sein.

Beispiele:
- Axolotl: Kiemen sollten Kinder von `head` sein.
- Axolotl: Beine und Schwanz sollten `body` / der Körperkette folgen.
- Kugelfisch: Flossen sollten entsprechend Ihrer geografischen Lage untergeordnete Elemente der Fischkette (`fish` / `body`) sein.

Wenn ein Kind wie eingefroren aussieht, während sich das Elternteil bewegt:
- Überprüfen Sie das übergeordnete Element im `.geo.json`
- Überprüfen Sie, ob Sie einen parallelen Knochen anstelle des echten Elternknochens animieren

## 5. Getrennte Kreatur vs. Eimer

Der Eimer darf nicht die Physik der Kreatur erben.

Best Practices:
- Bucket-Bones sollten ihre eigenen Namen verwenden (`bucket`, `water`, `handle` usw.).
- Kreaturenknochen sollten getrennt bleiben ( `fish` , `head` , `body` , `legs` usw.).
- Deklarieren Sie in `bone_textures` Kreaturenknochen und Eimerknochen separat.

## 6. Schnelle Debug-Checkliste

1. `definitions` hat `physicsFeedback: true` .
2. Das Element wird zu dieser Definition aufgelöst (richtiges Element / CMD).
3. Knochennamen stimmen zu 100 % überein (Groß- und Kleinschreibung zählt).
4. Die Hierarchie ist korrekt (Kinder sind dem richtigen Elternteil zugeordnet).
5. Der Knochen, den Sie verschieben möchten, hat tatsächlich Würfel oder untergeordnete Elemente mit gerenderten Würfeln.
6. Es besteht kein Konflikt mit `disable_physics_bones` in der aktiven Animation.
7. Für Axolotl: Bestätigen Sie, dass `head` / `body` / `legs` in der aktuellen Region vorhanden sind.
8. Für Kugelfische: Erkennbare `fish` + `body` + Flossen bestätigen.

## 7. Erwartetes Verhalten pro Kreatur

Axolotl:
- Sprung-/Fall-/Landungs-Feedback.
- Bei hohen Stürzen heben sich die Arme allmählich an.
- Kamerareaktion und Gehverhalten sind in der Zustandsmaschine integriert.

Kugelfisch:
- Mehr „geleeartiges/federndes“ Feedback.
- Flossen reagieren wie Gliedmaßen.
- Sprung-/Sturz-/Landungs- und Kamera-/Gehreaktionen werden in der Zustandsmaschine verwaltet.