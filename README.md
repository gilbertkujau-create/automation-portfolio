# Automation-Portfolio

Praxisprojekte zur Prozessautomatisierung mit **n8n**, lokaler KI und klaren Prüfregeln. Alles läuft selbst gehostet auf einem Mini-PC (Ubuntu Server, Docker).

Mein Hintergrund: über 15 Jahre Führung in Vertrieb und Operations, Weiterbildung zum Process Automation Specialist (Abschluss 09/2026). Mich interessiert, wie man Prozesse so automatisiert, dass der Mensch die Ausnahmen bekommt und nicht die Routine.

| # | Projekt | Was es zeigt |
|---|---|---|
| 01 | [Bestelleingang: Faxbestellungen (IDP)](01-bestelleingang-idp/) | Dokumentenverarbeitung, Human-in-the-Loop, Messung mit Test- und Kontrollsatz |
| 02 | [Server-Wochenbericht](02-server-wochenbericht/) | Daten sammeln, Regeln, KI-Zusammenfassung mit Gegenprüfung, Versand |
| 03 | [Sensor-Alarm](03-sensor-alarm/) | MQTT-Ereignisse, Hysterese gegen Fehlalarme, Push-Benachrichtigung |
| 04 | [Chat mit lokaler KI und Websuche](04-chat-gemma-websuche/) | KI-Agent mit Werkzeug, Umgang mit Halluzinationen |
| 05 | [Fehlerbehandlung](05-fehlerbehandlung/) | Zentraler Error-Workflow mit Drosselung, Wachhund für ausbleibende Daten, Testkonzept |
| 06 | [Baulog: Web-App mit KI-Agent gebaut](06-baulog/) | Anforderungen klären, KI-Agenten steuern, Import mit Vorschau und Freigabe, Tests und Abnahme |

## Grundsätze
- **Das Modell liest, die Regeln entscheiden.** KI liefert Vorschläge, feste Regeln im Workflow entscheiden über Freigabe oder Prüfung.
- **Messen statt schätzen.** Ergebnisse mit Testdaten, Sollwerten und Regressionstest.
- **Daten bleiben im Haus.** Lokale Modelle, keine Cloud-KI für Dokumente.

Zugangsdaten, Adressen und Benachrichtigungs-Kanäle sind aus allen Exporten entfernt und durch Platzhalter wie `<NTFY-TOPIC>` ersetzt.
