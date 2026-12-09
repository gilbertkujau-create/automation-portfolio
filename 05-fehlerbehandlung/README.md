# Fehlerbehandlung: zentraler Fehlermelder und Sensor-Wachhund

> Ein Error-Workflow meldet jeden gescheiterten Produktivlauf aller Workflows per Push, mit Drosselung gegen Meldungsfluten. Ein zweiter Workflow erkennt den Fall, den kein Fehler auslöst: Ein Sensor ist einfach still.

## Problem
Automatisierungen laufen unbeaufsichtigt. Scheitert ein Lauf, merkt das niemand, bis das Ergebnis fehlt. Gleichzeitig darf eine Überwachung nicht nerven: Ein Workflow, der jede Minute Daten bekommt, erzeugt bei einem Defekt 60 Fehler pro Stunde. Wer dann 60 Pushes bekommt, schaltet die Benachrichtigung ab.

## Lösung
**Fehlermelder** (`fehlermelder.json`), in jedem Workflow unter *Settings → Error workflow* eingetragen
1. **Error Trigger:** n8n startet ihn automatisch, wenn ein Produktivlauf eines verknüpften Workflows scheitert. Er liefert Workflow, letzten Knoten, Fehlertext und Link zur Ausführung.
2. **Meldung bauen + drosseln (Code):** Derselbe Fehler (Workflow + Knoten + Fehlertext) wird höchstens alle 30 Minuten gemeldet. Weitere Fehler werden gezählt und beim nächsten Push genannt („+12 gleiche Meldungen unterdrückt“). Zustand in den Static Data des Workflows, Einträge älter als 24 h werden aufgeräumt. Unterscheidet zwei Fälle: Fehler im Lauf (mit Link) und Fehler im Trigger selbst, z. B. Broker nicht erreichbar (ohne Link, weil es keinen gespeicherten Lauf gibt).
3. **Push an ntfy:** Titel, Priorität und Klick-Link als URL-Parameter, drei Versuche im Abstand von 5 s.

**Sensor-Wachhund** (`sensor-wachhund.json`)
Alle 5 Minuten wird der letzte Messwert je Sensor über den Webhook der Klima-Anzeige ([03-sensor-alarm](../03-sensor-alarm/)) abgefragt. Ist er älter als 10 Minuten, gilt der Sensor als still. Gemeldet werden nur **Zustandswechsel**: einmal „meldet nichts“, einmal „wieder da“.

**Testworkflow** (`test-fehlerkette.json`)
Webhook → *Stop and Error*. Löst per Aufruf einen echten Produktivfehler aus. Im Normalbetrieb nicht veröffentlicht.

## Getestet
| Test | Erwartet | Ergebnis |
|---|---|---|
| Testfehler per Webhook | Push mit Workflow, Knoten, Fehlertext und Link zur Ausführung | ok |
| Zwei weitere Fehler direkt danach | kein Push, Läufe enden im Code-Knoten | ok |
| Sperre kurz auf 1 Min., erneuter Fehler | Push mit „+2 gleiche Meldungen unterdrückt“ | ok |
| Sensor vom Strom getrennt | nach ca. 15 Min. „Sensor garage meldet nichts“, mit Alter und letztem Wert | ok |
| Sensor wieder eingesteckt | „Sensor garage wieder da“ | ok |

## Entscheidungen
| Entscheidung | Warum |
|---|---|
| Ein zentraler Error-Workflow statt Fehlerzweige in jedem Workflow | Einmal bauen, überall eintragen. Neue Workflows bekommen die Überwachung mit einer Einstellung |
| Drosselung nach Workflow + Knoten + Fehlertext | Ein Defekt erzeugt eine Meldung, ein **anderer** Fehler kommt trotzdem sofort durch |
| Unterdrückte Meldungen zählen statt verwerfen | Man sieht, ob es ein Ausreißer war oder ein Dauerproblem |
| Fehlgeschlagene Läufe speichern, erfolgreiche nicht | Erfolgreiche Läufe im Minutentakt füllen die Datenbank, die seltenen Fehler will man ansehen können |
| Wachhund als eigener Workflow | Ein stiller Sensor ist kein Fehler: Der Fehlermelder sieht ihn nie |
| Feste Liste überwachter Sensoren | Alte, stillgelegte Einträge sollen keinen Daueralarm auslösen |
| Titel als URL-Parameter statt HTTP-Header | Header vertragen keine Umlaute und Gedankenstriche in Workflow-Namen |
| Test über einen echten Webhook-Aufruf | Manuelle Läufe im Editor starten den Error-Workflow nicht |

## Überwachung im Zusammenspiel
| Ebene | Werkzeug | Erkennt |
|---|---|---|
| Server lebt | externer Totmannschalter (healthchecks.io) | Server, Strom oder Internet weg |
| Dienste laufen | Uptime Kuma | n8n oder ein anderer Dienst nicht erreichbar |
| Workflow scheitert | **Fehlermelder** | Fehler in einem Produktivlauf |
| Daten fehlen | **Sensor-Wachhund** | Alles läuft, aber ein Sensor schweigt |

## Grenzen und nächste Schritte
- Ein Workflow, der gar nicht erst startet (z. B. versehentlich deaktiviert), scheitert nicht und wird nicht gemeldet. Idee: Push-Monitor in Uptime Kuma, den der Workflow am Ende anpingt.
- Manuell gestartete Läufe (z. B. der Bestelleingang im Testbetrieb) lösen den Fehlermelder nicht aus. Das ist Absicht in n8n.
- Knoten mit *On Error: Continue* melden bewusst nichts, dort ist der Ausfall eingeplant (z. B. KI-Modell nicht erreichbar).
- Scheitert der Fehlermelder selbst (ntfy nicht erreichbar), gibt es keine Meldung. Die drei Versuche fangen kurze Aussetzer ab.
- Nach einem Import muss der Error workflow in den Settings neu ausgewählt werden, weil die Workflow-ID auf jeder Instanz anders ist. Der Fehlermelder muss veröffentlicht sein, sonst steht er nicht zur Auswahl.

## Technik
n8n (Error Trigger, Code, HTTP Request, Schedule Trigger, Webhook, Stop and Error, Static Data) · ntfy
