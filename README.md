# Home-Assistant-Automationen

Eine Auswahl aus meinen 45 Automationen, umgeschrieben mit neutralen Namen. Jede Datei ist eine einzelne Automation.

Stand: 30.12.2026. Die Originale laufen bei mir. Die neutralen Fassungen sind geprüft, aber nicht einzeln im Betrieb getestet. Zwei davon habe ich vereinfacht, das steht dabei.

Alle meine Projekte auf einen Blick: [PROJEKTE.md im Repo KI-Gehirn](https://github.com/Dness5304/ki-gehirn-nas/blob/main/PROJEKTE.md)

## Inhalt

| Datei | Was sie macht |
|---|---|
| [luftreiniger-nachts.yaml](automationen/luftreiniger-nachts.yaml) | Schaltet den Luftreiniger nachts bei hohem Feinstaub ein und wieder aus, wenn die Luft gut ist |
| [muell-erinnerung.yaml](automationen/muell-erinnerung.yaml) | Meldet um 19 Uhr, welche Tonne morgen dran ist |
| [klingel-foto.yaml](automationen/klingel-foto.yaml) | Meldet Besuch sofort und schickt das Foto gleich hinterher |
| [klingel-neu-verbinden.yaml](automationen/klingel-neu-verbinden.yaml) | Lädt die Klingel neu, wenn sie zehn Minuten nicht erreichbar ist |
| [klingel-akku.yaml](automationen/klingel-akku.yaml) | Warnt einmal bei niedrigem Akku |
| [klingel-fernseher.yaml](automationen/klingel-fernseher.yaml) | Zeigt das Kamerabild auf dem Fernseher und sagt an |
| [licht-sonnenuntergang.yaml](automationen/licht-sonnenuntergang.yaml) | Dimmt das Licht vor Sonnenuntergang langsam hoch |
| [frage-beim-wegfahren.yaml](automationen/frage-beim-wegfahren.yaml) | Nennt beim Wegfahren die Geräte, die noch an sind, und schaltet nach Bestätigung nur diese aus |
| [fernseher-wake-on-lan.yaml](automationen/fernseher-wake-on-lan.yaml) | Weckt den Fernseher über das Netzwerk |
| [receiver-nachtlimit.yaml](automationen/receiver-nachtlimit.yaml) | Begrenzt nachts die Lautstärke des Receivers |
| [waschmaschine-problem.yaml](automationen/waschmaschine-problem.yaml) | Meldet, wenn die Waschmaschine ein Problem hat |
| [waesche-fertig-zeit.yaml](automationen/waesche-fertig-zeit.yaml) | Merkt sich, wann die Wäsche fertig ist |
| [kaffeemaschine-startzeit.yaml](automationen/kaffeemaschine-startzeit.yaml) | Rechnet aus dem ersten Termin die Startzeit aus (vereinfacht) |
| [kaffeemaschine-einschalten.yaml](automationen/kaffeemaschine-einschalten.yaml) | Schaltet die Kaffeemaschine zur berechneten Zeit ein |
| [updates-nachts.yaml](automationen/updates-nachts.yaml) | Installiert nachts Updates, wenn ein aktuelles Backup da ist (vereinfacht) |

## So übernimmst du eine

1. In Home Assistant unter Einstellungen, Automationen eine neue Automation anlegen.
2. Oben rechts im Menü „In YAML bearbeiten“ wählen und den Inhalt der Datei einfügen.
3. Alle Namen mit `mein_` oder `meine_` durch deine eigenen ersetzen.
4. Helfer anlegen, die in der Datei oben als Kommentar stehen.

## Was sich bei mir bewährt hat

- **Merker:** Der Luftreiniger geht nur automatisch aus, wenn die Automation ihn auch eingeschaltet hat. Schalte ich ihn von Hand ein, bleibt er an.
- **Zwei Nachrichten mit demselben `tag`:** Die Klingel meldet sich sofort. Das Foto ersetzt danach die erste Nachricht, ohne noch einmal zu klingeln.
- **`continue_on_error`:** Ist ein Handy nicht erreichbar, bekommen die anderen Geräte die Meldung trotzdem.
- **Fragen statt schalten:** Beim Wegfahren geht erst etwas aus, wenn ich auf den Knopf drücke, und dann nur das, was in der Meldung steht.

## Anleitungen

- [Urlaubsschalter](anleitungen/urlaubsschalter.md)
- [Strom von Waschmaschine und Trockner lokal messen](anleitungen/strommessung-lokal.md)
- [Fahrtenbuch mit dem Handy](anleitungen/fahrtenbuch.md)
- [Dashboard für Handy, Tablet und Fernseher](anleitungen/dashboard.md), mit Bildern
- [Videoklingel mit Push, Fernseher und Ansage](anleitungen/klingel.md)

## Wo es hin soll

Weitere Automationen kommen dazu, sobald sie bei mir zuverlässig laufen und keine privaten Daten mehr enthalten.

Hast du eine davon nachgebaut oder besser gelöst? Schreib es gern als Issue.