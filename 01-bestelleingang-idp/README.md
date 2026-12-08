# Bestelleingang: Faxbestellungen automatisch erfassen (IDP)

> n8n liest gefaxte Bestellformulare mit Ankreuzfeldern und handschriftlichen Mengen, prüft sie mit festen Regeln und legt einen Auftragsvorschlag an. Was nicht eindeutig ist, landet auf einer Prüfliste für einen Menschen. Alles läuft lokal, kein Dokument verlässt das Haus.

## Problem
Im medizinischen Großhandel bestellen Arztpraxen und Labore noch oft per Fax: ein vorgedrucktes Formular, Artikel angekreuzt, Menge von Hand daneben. Bisher tippen Sachbearbeiter jede Bestellung ab. Das kostet Zeit und erzeugt Tippfehler. Ein Fehler bei der Menge (100 Stück statt 1 Packung) bedeutet eine falsche Lieferung.

Das Projekt baut einen Pilot nach, den ich bei meinem früheren Arbeitgeber mit einem kommerziellen Tool begleitet habe. Dort lagen die Fehler vor allem bei handschriftlichen Mengen. Firmen, Kunden und Artikel sind hier erfunden.

## Lösung
![Workflow Bestelleingang in n8n](workflow.png)


1. Zeitplan holt neue Faxe aus dem Eingangsordner, ein SHA-256-Fingerabdruck verhindert doppelte Verarbeitung.
2. Ein eigener Formularleser (Python, OpenCV) findet die Seite über QR-Code und Passermarken, richtet sie aus und misst jedes Ankreuzfeld.
3. Für jede angekreuzte Zeile schneidet er das Mengenfeld aus.
4. Ein lokales Sprachmodell (Gemma 4 über Ollama) liest jede Menge **zweimal** aus zwei verschiedenen Bildausschnitten. Eine Menge gilt nur, wenn beide Lesungen übereinstimmen.
5. Artikelstamm anhängen (wie ein SVERWEIS), dann feste Prüfregeln.
6. Eindeutige Bestellungen werden zum Auftragsvorschlag, alles andere kommt mit Begründung auf die Prüfliste.

Das Modell **liest nur**. Ob eine Bestellung durchgeht, entscheiden ausschließlich die Regeln im Workflow.

## Prüfregeln (jede setzt nur *auf* die Prüfliste, nie herunter)
Strich oder Korrektur im Feld · Kreuz ohne Menge · Menge ohne Kreuz · Kästchen ausgemalt · Lesungen uneinig oder unsicher · Höchstmenge überschritten · Stück statt Packungen · gesperrter Artikel · gelesene 7 (siehe unten) · Bemerkung · keine Position · kein Bestellformular · mögliche Dublette (gleicher Kunde, gleiche Artikel, 24 h)

## Entscheidungen und verworfene Alternativen
| Entscheidung | Warum | Verworfen |
|---|---|---|
| Zwei Lesungen mit demselben Modell, aber verschiedenen Bildausschnitten | Uneinigkeit ist ein gutes Signal für „unsicher“ | GLM-OCR als zweiter Leser: hat den Server zweimal zum Absturz gebracht |
| Denkmodus des Modells aus | 3,8 statt ~30 s pro Feld | Mit Denkmodus meldet das Modell öfter „unsicher“, aber zu langsam |
| Regel „gelesene 7 zur Prüfung“ | Im Testsatz stand 18-mal eine 1 und einmal eine 7. Das Modell las 7-mal eine 7, nur einmal richtig | Rahmen aus dem Bild entfernen: machte die deutsche 1 zur selbstbewussten 7 |
| Schwelle „ausgemalt“ näher an normalen Kreuzen | Ein Fehlalarm kostet einen Klick, ein Fehlgriff eine falsche Lieferung | – |
| n8n Data Tables als Register | Reicht für den Pilot | Im Firmenumfeld würde ich eine SQL-Datenbank nehmen |
| Lokales Modell statt Cloud-API | Gesundheitsnahe Kundendaten sollen das Haus nicht verlassen | – |

## Ergebnis (gemessen)
**Testsatz:** 17 selbst ausgefüllte und gefaxte Formulare (T01–T16, T10b)
- 0 Durchrutscher: keine falsche Menge ohne Prüfung übernommen
- 39 von 61 Mengen ohne Einwand übernommen, alle richtig
- 11 von 11 Problemfällen erkannt, Dublette erkannt
- 33 s pro Fax auf einem Mini-PC ohne Grafikkarte, mit Temperatur 0 wiederholbar
- Ausfalltest: Sprachmodell gestoppt → Fax landet mit „Menge nicht sicher lesbar“ auf der Prüfliste statt durchzurutschen

**Kontrollsatz:** 5 Formulare, von einer anderen Person mit anderem Drucker und Scanner ausgefüllt
- Erster Lauf: alle 5 auf der Prüfliste, 0 Durchrutscher. Ursache: drei Toleranzen waren unbemerkt auf *meinen* Drucker kalibriert (Papierformat, Lage der Kästchen, Größe der Passermarken)
- Ein Fall wäre gegen den Kundenwillen durchgegangen (Kästchen ausgemalt als Storno). Daraus entstand eine neue Regel
- Nach der Reparatur: Scheinzeilen 39 → 0, Testsatz unverändert (Regressionstest)

## Fehlerbehandlung
- Fällt das Sprachmodell aus, laufen die Knoten mit „On Error: Continue“ weiter, und die Bestellung kommt auf die Prüfliste
- Healthcheck des Formularlesers alle 5 Minuten nach dem Totmannschalter-Prinzip (Uptime Kuma)
- Fremde Faxe (Werbung) werden erkannt und landen ebenfalls auf der Prüfliste

## Grenzen und nächste Schritte
- Die Regeln sind an einem kleinen Datensatz entwickelt (22 Formulare). Für eine belastbare Aussage braucht es einen neuen Blindsatz.
- Das Prüfformular für den Menschen ist noch nicht fertig.
- Keine echte ERP-Anbindung: Aufträge landen als JSON im Ordner. Im echten Einsatz ginge das per Schnittstelle ins ERP (z. B. SAP).
- Nur ein festes Formular. Freie Bestellungen (Brief, Mail-Text) kann es nicht.
- Läuft noch von Hand gestartet, der Zeitplan ist vorbereitet.

## Technik
n8n (selbst gehostet, Docker) · Ollama mit Gemma 4 E4B (Q4, CPU) · Formularleser: Python 3.12, OpenCV, pdftoppm, als eigener Container · n8n Data Tables

Import: `workflow.json` in n8n importieren. Zugangsdaten, Formularleser und Modell sind nicht enthalten.

## Mit KI-Unterstützung gebaut
Den Code des Formularlesers und Teile der Code-Knoten habe ich mit Claude bzw. Claude Code geschrieben. Selbst gemacht habe ich: Prozess und Formular (nach eigener Praxiserfahrung), Testformulare von Hand ausgefüllt, Soll-Werte festgelegt, Prüfregeln und Schwellen entschieden, alle Messungen ausgewertet, Vorschläge der KI abgelehnt, wenn sie Fehler versteckt hätten.
