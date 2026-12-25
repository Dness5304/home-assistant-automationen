# Mein Dashboard für Handy, Tablet und Fernseher

Mein Home-Assistant-Dashboard sieht aus wie ein Spielmenü, mit gezeichnetem Hintergrund und Neonfarben. Es hat inzwischen 53 Seiten, unter anderem für Licht, Klima, Fernseher, Kaffeemaschine, Strom, NAS, Rezepte und Updates. Für den Fernseher gibt es ein eigenes, kleineres Dashboard mit großen Kacheln.

Die Werte auf den Bildern sind zum Teil erfunden oder ausgeblendet.

![Startseite](../bilder/dashboard-1-start.jpg)

![Strom](../bilder/dashboard-2-strom.jpg)

![Kaffeemaschine](../bilder/dashboard-3-kaffee.jpg)

![Fernseher](../bilder/dashboard-4-fernseher.jpg)

## Karten, die ich dafür installiert habe

Alle kommen aus HACS:

| Karte | Wofür sie gedacht ist |
|---|---|
| [button-card](https://github.com/custom-cards/button-card) | frei gestaltbare Kacheln |
| [card-mod](https://github.com/thomasloven/lovelace-card-mod) | eigenes Aussehen per CSS |
| [layout-card](https://github.com/thomasloven/lovelace-layout-card) | Raster und Spalten |
| [Mushroom](https://github.com/piitaya/lovelace-mushroom) | schlichte Schalter und Werte |
| [Bubble Card](https://github.com/Clooos/Bubble-Card) | Pop-ups und runde Bedienelemente |
| [Navbar Card](https://github.com/joseluis9595/lovelace-navbar-card) | Menüleiste |
| [Kiosk Mode](https://github.com/NemesisRE/kiosk-mode) | Kopfzeile und Seitenleiste ausblenden |
| [Power Flow Card Plus](https://github.com/flixlix/power-flow-card-plus) | Energiefluss |
| [Clock Weather Card](https://github.com/pkissling/clock-weather-card) | Uhr und Wetter |
| [Advanced Camera Card](https://github.com/dermotduffy/advanced-camera-card) | Kamera |

## So fängst du an

1. HACS installieren und die Karten laden, die du brauchst. Für den Anfang reichen button-card, card-mod und layout-card.
2. Unter Einstellungen, Dashboards ein neues Dashboard anlegen, damit dein altes bleibt.
3. Mit einer Startseite beginnen und die Unterseiten nach und nach bauen.
4. Am Ende die Adresse mit `?kiosk` öffnen. Dann sind Kopfzeile und Seitenleiste weg.

Für den Fire TV siehe [Fire TV Cube mit Home Assistant](https://github.com/Dness5304/fire-tv-cube-home-assistant).

Fragen oder Ideen? Gern als Issue.
