# Home-Assistant-Automationen

Eine Auswahl aus meinen 45 Automationen, umgeschrieben mit neutralen Namen. Jede Datei ist eine einzelne Automation.

Stand: 24.12.2026. Die Originale laufen bei mir. Die neutralen Fassungen sind auf gültiges YAML geprüft, aber nicht einzeln in Home Assistant getestet.

## Inhalt

| Datei | Was sie macht |
|---|---|
| [luftreiniger-nachts.yaml](automationen/luftreiniger-nachts.yaml) | Schaltet den Luftreiniger nachts bei hohem Feinstaub ein und wieder aus, wenn die Luft gut ist |
| [muell-erinnerung.yaml](automationen/muell-erinnerung.yaml) | Meldet um 19 Uhr, welche Tonne morgen dran ist |
| [klingel-foto.yaml](automationen/klingel-foto.yaml) | Meldet Besuch sofort und schickt das Foto gleich hinterher |
| [klingel-neu-verbinden.yaml](automationen/klingel-neu-verbinden.yaml) | Lädt die Klingel neu, wenn sie zehn Minuten nicht erreichbar ist |
| [klingel-akku.yaml](automationen/klingel-akku.yaml) | Warnt einmal bei niedrigem Akku |
| [licht-sonnenuntergang.yaml](automationen/licht-sonnenuntergang.yaml) | Dimmt das Licht vor Sonnenuntergang langsam hoch |
| [frage-beim-wegfahren.yaml](automationen/frage-beim-wegfahren.yaml) | Fragt, ob alles aus soll, wenn niemand mehr da ist |

## So übernimmst du eine

1. In Home Assistant unter Einstellungen, Automationen eine neue Automation anlegen.
2. Oben rechts im Menü „In YAML bearbeiten“ wählen und den Inhalt der Datei einfügen.
3. Alle Namen mit `mein_` oder `meine_` durch deine eigenen ersetzen.
4. Helfer anlegen, die in der Datei oben als Kommentar stehen.

## Was sich bei mir bewährt hat

- **Merker:** Der Luftreiniger geht nur automatisch aus, wenn die Automation ihn auch eingeschaltet hat. Schalte ich ihn von Hand ein, bleibt er an.
- **Zwei Nachrichten mit demselben `tag`:** Die Klingel meldet sich sofort. Das Foto ersetzt danach die erste Nachricht, ohne noch einmal zu klingeln.
- **`continue_on_error`:** Ist ein Handy nicht erreichbar, bekommen die anderen Geräte die Meldung trotzdem.
- **Fragen statt schalten:** Beim Wegfahren geht erst etwas aus, wenn ich auf den Knopf drücke.

## Wo es hin soll

Weitere Automationen kommen dazu, zum Beispiel die Kaffeemaschine, die zwei Stunden vor dem ersten Termin angeht.

Verbesserungen und Fragen gern als Issue.