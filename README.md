# Ausflugskarte

Routen für eine uMap-Karte. Jede Ebene der Karte lädt eine Datei hier als externe Daten:

| Datei | Ebene |
|---|---|
| `wandern.geojson` | Wandern |
| `fahrrad.geojson` | Fahrrad |

URL für uMap: `https://raw.githubusercontent.com/kroec21/ausflugskarte/HEAD/<datei>.geojson`

Eigenschaften je Route: `name`, `datum`, `km`, `hm`, `strava_id`, `description`.
Neue Tour = ein Feature an die passende Datei anhängen. Kein Start/Ziel an der eigenen Haustür.
