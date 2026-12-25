# Fahrtenbuch mit dem Handy

Home Assistant schreibt Abfahrt und Ankunft selbst ins Logbuch. Alles liegt lokal. Nur die Straßennamen kommen von Google. Das Projekt ist noch in Arbeit.

## Aufbau

Ein Paket mit den Automationen und eine Datei mit den gemeinsamen Vorlagen. Die Automation läuft im Modus `queued`, damit kurz aufeinander folgende Ereignisse nacheinander abgearbeitet werden.

## Auslöser

- Die Person ist drei Minuten lang `not_home`: Abfahrt.
- Die Person ist drei Minuten lang in einer Zone: Ankunft.
- Der Straßen-Sensor (Geocoding) ändert sich.
- Die Position des Trackers ändert sich.
- Android Auto ist verbunden.

## Was nötig war, damit die Fahrten stimmen

- GPS springt und erfindet Fahrten. Eine Abfahrt zählt deshalb nur, wenn die GPS-Genauigkeit unter 100 m liegt, oder das Handy nicht mehr im Heimnetz ist, oder Android Auto läuft.
- Fehlt die Abfahrt zu einer Ankunft, wird sie geschätzt und als „geschätzt“ markiert.
- Die Dauer wird nie negativ.
- Zwei Ankünfte gelten nur dann als gemeinsam, wenn sie höchstens fünf Minuten auseinander liegen.
- „Weg“ für weniger als 15 Sekunden wird ignoriert.

Ein Fahrtenbuch zeigt, wann niemand zu Hause ist. Gib die Einträge nie weiter.
