<a name="idtop"></a>

<div align="center">
<table>
<tr>
<td align="center"><a href="Home">🏠</a></td>
<td align="center"><a href="#idtop">⬆️</a></td>
<td align="center"><a href="Punchy!-Resource-Pack-Compatibility-Guide-DE-DE">⬅️</a></td>
<td align="center"><a href="Specific-Animation-&-More-Tuning-System-DE-DE">➡️</a></td>
</tr>
</table>
</div>

<a name="idtop"> </a>
# Mod-Debug-Position

Auf dieser Seite erfahren Sie, wie Sie die Debug-Position aktivieren und Gegenstände und Waffen im Spiel anpassen.

## 1. Aktivieren Sie die Debug-Position
Führen Sie diesen Befehl im Chat aus:
 ```
/punchy debugposition
```
Wenn die Debug-Position ausgeschaltet ist, haben die Stimmtasten keine Funktion.

## 2. Was Sie bearbeiten können
Sie können drei Kontexte bearbeiten:
* Gegenstand verwandelt sich
* Armtransformationen
* Armnetz verwandelt sich

Sie können auch die Spezifität auswählen:
* Nach ToolArt gruppieren
* Spezifische Artikel-ID
* Globale Werte

Der Text auf dem Bildschirm zeigt das aktuelle Ziel, die Hand, den Modus und die Achse an.

## 3. Standard-Tastenkombinationen
Sie können diese in den Steuerelementen unter „Punchy Tuning“ ändern.

Navigation
* Kontext umschalten: `INSERT`
* Spezifität umschalten: `PAGE UP`
* Zyklusart oder -typ: `HOME`
* Hand umschalten: `PAGE DOWN`

Anpassungsmodus
* Zyklusmodus: `DELETE`
* Zyklusachse: `END`
* Achse direkt setzen: `NUMPAD 4`, `NUMPAD 5`, `NUMPAD 6`

Änderungen übernehmen
* Wert erhöhen: `UP ARROW`
* Wert verringern: `DOWN ARROW`
* Halten Sie Sprint für 5x Schritt gedrückt
* Halten Sie die Umschalttaste für einen 0,2-fachen Schritt gedrückt

Speichern und zurücksetzen
* Tuning speichern: `F6`
* Aktuelles Ziel zurücksetzen: `R`
* Aktuelles Ziel spiegeln: `F8`

## 4. Wie die Kontexte funktionieren
* ITEM verschiebt das Element.
* ARM bewegt den Arm und das Objekt folgt ihm.
* ARM MESH bewegt nur das Punchy-Armnetz und nicht das Element.

## 5. Wie Spezifität funktioniert
* GROUP gilt für ein ganzes ToolKind oder eine benutzerdefinierte Gruppe.
* SPEZIFISCH gilt nur für den Artikel, den Sie besitzen.
* GLOBAL gilt für alles.

Im ARM SPECIFIC-Modus ändert das Drücken von `HOME` den armKind für das gehaltene Element.

## 6. Speichern und exportieren
Drücken Sie `F6`, um zu speichern in:
 `config/punchy/punchy_tuning.json`

Punchy erstellt außerdem:
 `config/punchy/creator_tuning_helper.json`

Diese Hilfsdatei enthält nur die Änderungen `item` und `itemSpecific`. Sie können es in eine Ressourcenpaket-Kompatibilitätsdatei einfügen.

Wenn Sie das Armnetz bearbeitet haben, kopieren Sie diese Teile aus `punchy_tuning.json` .

## 7. Tipps
* Verwenden Sie `F3 + T`, um Ressourcenpakete nach der Bearbeitung von JSON neu zu laden.
* Der Pivot-Modus wirkt sich nur auf Elementtransformationen aus.
* Der Text auf dem Bildschirm ist der beste Weg, um zu bestätigen, was Sie bearbeiten.