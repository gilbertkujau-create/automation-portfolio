# Sensor-Alarm: Frostwarnung und Klima-Anzeige

> Ein selbst gebauter Sensor (ESP32 mit DHT22) meldet jede Minute Temperatur und Feuchte per MQTT. Zwei n8n-Workflows machen daraus eine Push-Warnung bei Frost und eine Live-Anzeige im Dashboard.

## Problem
In einem unbeheizten Raum stehen Dinge, die keinen Frost vertragen. Ein Thermometer hilft nur, wenn jemand draufschaut.

## Lösung
**Frostwarnung** (`frostwarnung.json`)
MQTT Trigger → Code mit Hysterese → Push-Nachricht über ntfy.
Warnt **einmal** bei ≤ 1 °C und entwarnt erst ab 3 °C. Der Zustand wird zwischen den Läufen in den Static Data des Workflows gemerkt.

![Workflow Frostwarnung](frostwarnung.png)

**Klima-Anzeige** (`garagentemperatur.json`)
MQTT Trigger (alle Sensoren über Platzhalter `haus/+/klima`) → letzten Wert je Sensor merken. Ein Webhook liefert die Werte als JSON an eine Dashboard-Kachel. Das Alter des Werts wird mit angezeigt: Bleibt er stehen, hängt der Sensor.

![Workflow Klima-Anzeige](garagentemperatur.png)

## Entscheidungen
| Entscheidung | Warum |
|---|---|
| Hysterese (1 °C / 3 °C) | Ohne sie gäbe es bei 1,0 ↔ 1,1 °C im Minutentakt Alarm und Entwarnung |
| MQTT statt HTTP vom Sensor | Leichtgewichtig, „retained“ liefert nach Neustart sofort den letzten Wert |
| Ein Topic-Schema `haus/<raum>/klima` | Neue Sensoren erscheinen in der Anzeige ohne Änderung am Workflow |
| Plausibilitätsprüfung schon auf dem Sensor | Erster Wert nach Start verworfen, Sprünge über 3 °C erst nach Bestätigung |

## Grenzen und nächste Schritte
- Fällt der Sensor ganz aus, meldet das seit 12/2026 der [Sensor-Wachhund](../05-fehlerbehandlung/) (10 Minuten ohne Messwert → Push). Fehler in beiden Workflows meldet der zentrale Fehlermelder.
- Hobby-Projekt, kein Geschäftsprozess. Das Muster (Ereignis → Zustand → Schwelle mit Hysterese → Benachrichtigung) ist aber dasselbe wie bei Lager- oder Kühlketten-Überwachung.

## Technik
ESP32, DHT22, Arduino · Mosquitto (MQTT, mit Anmeldung) · n8n (MQTT Trigger, Code, HTTP Request, Webhook) · ntfy
