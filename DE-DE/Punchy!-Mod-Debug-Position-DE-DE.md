<a name="idtop"></a>
<table align="center"><tr><!-- NAVIGATION BAR -->
        <td align="center"><!-- PREVIOUS PAGE -->
                <a href="Punchy!-Resource-Pack-Compatibility-Guide-DE-DE">
                <img height="30px" src="https://psop.uk/wi-l" alt="Previous page" title="Previous page"></a></td>
        <td align="center"><!-- HOME -->
                <a href="../Home">
                <img height="30px" src="https://psop.uk/wi-h" alt="Home" title="Home"></a></td>
        <td align="center"><!-- NEXT PAGE -->
                <a href="Specific-Animation-&-More-Tuning-System-DE-DE">
                <img height="30px" src="https://psop.uk/wi-r" alt="Next page" title="Next page"></a></td>
</tr></table>
<br>
# Punchy Debug-Position und Abstimmungsleitfaden

Diese Seite zeigt, wie Sie die Debug-Position aktivieren und Gegenstände sowie Arme im Spiel anpassen können.

## 1. Debug-Position einschalten
Führen Sie diesen Befehl im Chat aus:
```
/punchy debugposition
```
Wenn die Debug-Position ausgeschaltet ist, bewirken die Abstimmungstasten nichts.

## 2. Was Sie bearbeiten können
Sie können drei Kontexte bearbeiten:
* Gegenstandstransformationen (Item transforms)
* Armtransformationen (Arm transforms)
* Arm-Mesh-Transformationen (Arm mesh transforms)

Sie können auch die Spezifität wählen:
* Gruppe nach ToolKind
* Spezifische Gegenstands-ID
* Globale Werte

Der Text auf dem Bildschirm zeigt das aktuelle Ziel, die Hand, den Modus und die Achse an.

## 3. Standard-Tastenbelegung
Sie können diese in den Steuerungen unter Punchy Tuning ändern.

Navigation
* Kontext umschalten: `INSERT` (Einfügen)
* Spezifität umschalten: `PAGE UP` (Bild auf)
* Art oder Gruppe durchschalten: `HOME` (Pos 1)
* Hand umschalten: `PAGE DOWN` (Bild ab)

Anpassungsmodus
* Modus durchschalten: `DELETE` (Entf)
* Achse durchschalten: `END` (Ende)
* Achse direkt setzen: `NUMPAD 4`, `NUMPAD 5`, `NUMPAD 6`

Änderungen anwenden
* Wert erhöhen: `UP ARROW` (Pfeil nach oben)
* Wert verringern: `DOWN ARROW` (Pfeil nach unten)
* `Sprint` halten für 5x Schrittweite
* `Shift` halten für 0,2x Schrittweite

Speichern und Zurücksetzen
* Abstimmung speichern: `F6`
* Aktuelles Ziel zurücksetzen: `R`
* Aktuelles Ziel spiegeln: `F8`

## 4. Wie die Kontexte funktionieren
* ITEM bewegt den Gegenstand.
* ARM bewegt den Arm und der Gegenstand folgt.
* ARM MESH bewegt nur das Punchy-Arm-Mesh und bewegt den Gegenstand nicht.

## 5. Wie Spezifität funktioniert
* GROUP gilt für eine ganze ToolKind oder benutzerdefinierte Gruppe.
* SPECIFIC gilt nur für den Gegenstand, den Sie halten.
* GLOBAL gilt für alles.

Im Modus ARM SPECIFIC ändert das Drücken von `HOME` die `armKind` für den gehaltenen Gegenstand.

## 6. Speichern und Exportieren
Drücken Sie `F6`, um zu speichern in:
`config/punchy/punchy_tuning.json`

Punchy erstellt auch:
`config/punchy/creator_tuning_helper.json`

Diese Hilfsdatei enthält nur `item` und `itemSpecific` Änderungen. Sie können sie in eine Ressourcenpaket-Kompatibilitätsdatei einfügen.

Wenn Sie Arm-Mesh bearbeitet haben, kopieren Sie diese Teile aus `punchy_tuning.json`.

## 7. Tipps
* Verwenden Sie `F3 + T`, um Ressourcenpakete nach dem Bearbeiten von JSON neu zu laden.
* Der Pivot-Modus wirkt sich nur auf Gegenstandstransformationen aus.
* Der Text auf dem Bildschirm ist der beste Weg, um zu bestätigen, was Sie bearbeiten.
