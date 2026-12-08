# Server-Wochenbericht

> Jeden Sonntag eine Mail mit dem Zustand des Servers: Festplatten, SSD, Updates, Backups, Anmeldungen. Feste Regeln entscheiden, ob es einen Hinweis gibt. Ein lokales Sprachmodell schreibt eine kurze Einschätzung, die vor dem Versand auf erfundene Zahlen geprüft wird.

## Problem
Ein Server, der ohne Bildschirm in der Ecke steht, fällt erst auf, wenn etwas kaputt ist. Täglich in fünf Oberflächen nachzusehen, macht niemand lange. Gebraucht wird ein Bericht, der in zehn Sekunden sagt: „alles ruhig“ oder „hier schauen“.

## Lösung
![Workflow Wochenbericht in n8n](workflow.png)


1. Ein Sammel-Skript auf dem Server (läuft als root, sonntags 7:00) schreibt alle Werte in eine JSON-Datei.
2. n8n liest **nur diese Datei**. Der Workflow bekommt keinen Zugriff auf den Server selbst (Trennung der Rechte).
3. Code-Knoten „Mail bauen“ wendet die Hinweis-Regeln an und baut die HTML-Mail.
4. Lokales Modell (Gemma über Ollama, Temperatur 0,1) schreibt 2–3 Sätze Einschätzung, nur zu den Hinweisen.
5. Knoten „KI prüfen“ verwirft die Einschätzung, wenn sie eine Zahl enthält, die nicht in den Daten steht.
6. Versand per Mail, Betreff „alles ruhig“ oder mit Hinweis.

## Hinweis-Regeln
Pending Sectors gestiegen · ersetzte Sektoren · Platte ab 50 °C oder 99 % voll · SSD ab 80 % verschlissen · Sicherheitsupdates offen · Neustart nötig · letztes Backup älter als 26 Stunden · unbekannter SSH-Schlüssel

## Entscheidungen
| Entscheidung | Warum |
|---|---|
| Regeln im Code, KI nur für den Text | Ob es einen Hinweis gibt, muss nachvollziehbar sein, nicht „gefühlt“ |
| Zahlenprüfung nach der KI | Kleine Modelle erfinden Zahlen im selben sicheren Ton wie richtige |
| Austausch über eine Datei statt SSH aus n8n | n8n hat keinen Zugriff auf den Server |
| Keine Hinweise für neue Container-Versionen | Sonst stünde fast jede Woche „Hinweis“ im Betreff, und niemand liest mehr hin |

## Fehlerbehandlung
- Fällt das Sprachmodell aus, kommt die Mail trotzdem, nur ohne Einschätzung (On Error: Continue, getestet mit gestopptem Container).
- Jeder Abschnitt im Sammel-Skript fängt seine Fehler selbst ab, die Mail kommt dann mit Fehlervermerk statt gar nicht.

## Grenzen
- Die Zahlenprüfung erkennt erfundene Zahlen, aber keine vertauschten.
- Das Sammel-Skript ist (noch) nicht in diesem Repo.
- Ein Bericht pro Woche ersetzt keine Echtzeit-Überwachung. Dafür läuft zusätzlich Uptime Kuma.

## Technik
n8n (Schedule, Read File, Code, Basic LLM Chain, Ollama Chat Model, Send Email) · Python-Sammelskript mit smartctl, apt, restic · Gemma 4 E4B lokal
