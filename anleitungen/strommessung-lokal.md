# Strom von Waschmaschine und Trockner lokal messen

Die Verbrauchswerte kamen bei mir aus der Hersteller-Cloud. Der Zugang lief aus, ein neuer hätte Geld gekostet. Jetzt liefert die Integration LocalThings die Werte direkt aus dem Netzwerk.

## Umbau

1. Vorher ein Backup machen.
2. In den vorhandenen Verbrauchszählern (Tag und Monat) nur die Quelle tauschen. Keine neuen Zähler anlegen, dann bleibt der Verlauf erhalten und es gibt keinen Sprung. Die Kostensensoren hängen an den Zählern und laufen weiter.
3. Im Energie-Dashboard die neuen Sensoren eintragen. Deren Statistik beginnt von vorn.

## Leistung in Watt

Lokal gibt es keinen Watt-Wert. Ein Helfer vom Typ „Ableitung“ rechnet ihn aus der Energie:

- Zeitfenster: 5 Minuten
- Einheit: W

Die Energie kommt nur in Schritten von 0,1 kWh. Die Leistung ist deshalb grob und etwa fünf Minuten spät. Eine Anzeige „Wäsche läuft“ kann nach dem Ende noch bis zu fünf Minuten stehen bleiben.

## Fertig-Zeit

Die Endzeit kommt von LocalThings. Zusätzlich merke ich mir, wann die Wäsche wirklich fertig war. Die Automation dazu steht in [waesche-fertig-zeit.yaml](../automationen/waesche-fertig-zeit.yaml).

## Grenzen

Mein Fernseher liefert lokal keine Leistung, seine Anzeige habe ich entfernt. Das Verhalten über viele echte Waschgänge habe ich noch nicht geprüft.
