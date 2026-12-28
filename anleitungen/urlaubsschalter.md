# Urlaubsschalter

> Stand 28.12.2026: Der Schalter ist bei mir im Moment nicht richtig eingerichtet. Er schaltet auch Dinge ab, die an bleiben sollen. Bis zur Korrektur bleibt er aus. Die Anleitung beschreibt, wie er gedacht ist.

Ein einziger Schalter sorgt dafür, dass das Haus im Urlaub Ruhe gibt und nichts Großes unbeaufsichtigt passiert.

## Anlegen

Unter Einstellungen, Geräte & Dienste, Helfer einen Schalter `urlaub` anlegen. Er heißt dann `input_boolean.urlaub`.

## Was er bei mir bremst

- Die Erinnerung an die Mülltonne am Vorabend.
- Die tägliche Zusammenfassung zur Wartung.
- Die Kaffeemaschine vor dem ersten Termin. Sie braucht sonst auch mindestens eine Person zu Hause.
- Die Meldung zur Kaffeepflege.
- Die Meldung „Update von Hand nötig“ und den Knopf „Heute Nacht einspielen“.

## Updates im Urlaub

Der nächtliche Update-Lauf läuft weiter, lässt aber Core, Betriebssystem, Supervisor, Geräte-Firmware, Fernzugriff und DNS-Filter aus. Die übrigen Add-ons und die Karten aus dem Marktplatz laufen weiter. Geht ein großes Update schief, ist niemand da, der es richtet.

## So baust du die Sperre ein

In jeder Automation, die schweigen soll, eine Bedingung ergänzen:

```yaml
conditions:
  - condition: state
    entity_id: input_boolean.urlaub
    state: "off"
```

Brauchst du dieselbe Regel an mehreren Stellen, lege sie einmal als Vorlage unter `custom_templates` ab und rufe sie von dort auf. Dann änderst du sie nur an einer Stelle.
