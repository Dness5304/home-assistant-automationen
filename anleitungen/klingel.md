# Videoklingel mit Push, Fernseher und Ansage

Wenn jemand klingelt, passiert bei mir nacheinander:

1. Sofort eine Push-Nachricht aufs Handy.
2. Eine Sekunde später speichert Home Assistant ein Foto und schickt es in derselben Nachricht nach.
3. Auf dem Fernseher erscheint das Foto oben rechts.
4. Alexa sagt an, dass es geklingelt hat.

Bei mir werden Fotos, die älter als 14 Tage sind, zusätzlich nachts gelöscht. Dafür nutze ich einen Shell-Befehl, der hier nicht dabei ist.

![Klingelkarte im Dashboard](../bilder/klingel-1.jpg)

Die Person auf dem Bild ist gezeichnet, es ist kein Kamerabild.

## Was du brauchst

- eine Videoklingel, die in Home Assistant einen Besucher-Sensor und eine Kamera liefert
- die Home-Assistant-App auf dem Handy
- für das Bild auf dem Fernseher die Integration Android TV Notifications und die passende Benachrichtigungs-App auf dem Gerät
- für die Ansage die Integration Alexa Media Player

## Die Automationen

| Datei | Was sie macht |
|---|---|
| [klingel-foto.yaml](../automationen/klingel-foto.yaml) | Push und Foto |
| [klingel-fernseher.yaml](../automationen/klingel-fernseher.yaml) | Bild auf dem Fernseher und Ansage |
| [klingel-neu-verbinden.yaml](../automationen/klingel-neu-verbinden.yaml) | lädt die Klingel neu, wenn sie nicht mehr erreichbar ist |
| [klingel-akku.yaml](../automationen/klingel-akku.yaml) | warnt bei schwachem Akku |

Alle Namen darin sind neutral. Trage deine eigenen Geräte ein.

## Gut zu wissen

- Die erste Nachricht kommt ohne Bild, damit sie nicht auf das Foto warten muss.
- Jeder Schritt hat `continue_on_error: true`. Fällt der Fernseher oder Alexa aus, kommt die Push trotzdem.

Fragen oder Ideen? Gern als Issue.
