# Ausflugskarte

Routen für eine uMap-Karte. Jede Ebene der Karte lädt eine Datei hier als externe Daten:

| Datei | Ebene |
|---|---|
| `wandern.geojson` | Wandern |
| `fahrrad.geojson` | Fahrrad |
| `klettern.geojson` | Klettern (Punkte) |

URL für uMap: `https://raw.githubusercontent.com/kroec21/ausflugskarte/HEAD/<datei>.geojson`

Eigenschaften je Route: `name`, `km`, `description` (Popup-Text), optional `datum`, `hm`, `strava_id`, `link`, `color`.
Bestand aus Google My Maps „Ausflüge“ (Export 30.12.2026). Bei Touren ab der Haustür sind die ersten und letzten 500 m abgeschnitten.
Neue Tour = ein Feature an die passende Datei anhängen. Kein Start/Ziel an der eigenen Haustür.

## GPX

Bereinigte Tracks (nur lat/lon/ele, ohne Zeit, Puls, Haustür) unter `gpx/JJJJ-MM-TT-slug.gpx`.
Download-Link für Blogartikel: `https://github.com/kroec21/ausflugskarte/blob/HEAD/gpx/<datei>.gpx`
