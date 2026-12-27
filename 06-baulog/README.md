# Baulog: Web-App für ein Bauprojekt, gebaut mit einem KI-Agenten

> Tagebuch, Aufgaben, Pläne und Einkauf für einen Hausanbau in einer App fürs Handy. Ein KI-Assistent bereitet Listen als Text vor, die App prüft sie und zeigt eine Vorschau. Übernommen wird erst, was ein Mensch bestätigt.

## Problem
Zu einem Bauprojekt gab es eine Textdatei als Tagebuch, eine Tabelle mit Material und Aufgaben, die über Chats verstreut waren. Dasselbe Material kam in mehreren Räumen vor. Niemand sah auf einen Blick, was wann zu tun und zu kaufen ist. Auf der Baustelle und im Baumarkt fehlte dazu oft das Netz.

## Lösung
![Import-Vorschau, Kaufmenge und Zeitplan in Baulog, mit erfundenen Daten](app.png)

*Von links: Vorschau eines Imports, berechnete Kaufmenge, Zeitplan. Alle Daten sind erfunden.*

1. **Text wird Struktur.** Der KI-Assistent liefert Einträge, Aufgaben und Material in einem festen Textformat. Die App liest es nach Regeln ein und erkennt, was neu, geändert oder schon vorhanden ist.
2. **Der Mensch gibt frei.** Vor dem Speichern zeigt eine Vorschau jede Änderung. Gespeichert wird alles oder nichts.
3. **Die App rechnet, nicht die KI.** Bedarfe aus mehreren Räumen werden summiert, dann kommt der Verschnitt dazu, erst danach wird auf ganze Packungen aufgerundet.
4. **Ein Zeitplan** zeigt Aufgaben, Einkäufe, Lieferungen und Rückgabefristen: zwei Wochen genau, danach je Monat.
5. **Offline nutzbar.** Listen und gemerkte Pläne sind ohne Netz lesbar. Häkchen beim Einkaufen werden später nachgesendet.

## Mit KI gebaut: wer was gemacht hat
| Aufgabe | Wer |
|---|---|
| Bedarf, Anforderungen, Prioritäten, Entscheidungen | ich |
| Aufträge und Prüfung der Pläne | ich, vorbereitet mit einem KI-Assistenten |
| Programmcode und automatische Tests | KI-Agent (Claude Code) |
| Freigabe jedes Plans, Test am Handy, Abnahme, Veröffentlichung | ich |

Ich bin kein Softwareentwickler, und den Code habe ich nicht selbst geschrieben. Das Projekt zeigt, wie ich eine Anforderung kläre, einen KI-Agenten steuere und ein Ergebnis abnehme.

**Ablauf je Änderung:** Auftrag schreiben → Plan prüfen → freigeben → bauen und testen lassen → am Handy abnehmen → hochladen.

## Regeln für den KI-Agenten
| Regel | Warum |
|---|---|
| Echte Einträge und Fotos sind tabu, getestet wird mit erfundenen Daten | Private Daten bleiben privat, ein Fehler trifft nur Testdaten |
| Keine Administratorrechte, keine Umwege darüber | Der Server trägt noch andere Dienste |
| Kein Hochladen des Codes durch den Agenten | Die letzte Entscheidung bleibt beim Menschen |
| Sicherung vor jedem Umbau der Datenbank | Es gibt immer einen Weg zurück |
| Regelmäßige Durchsicht des ganzen Codes, erst nur prüfen, dann auswählen | Nicht jeder Fund lohnt eine Änderung |

## Ergebnis
- Im Einsatz seit Dezember 2026, erste Version bis zum heutigen Umfang in 15 Tagen, rund 200 Commits.
- Materialliste mit 174 Artikeln und 220 Bedarfen übernommen und gegen die Ausgangstabelle geprüft.
- 79 automatische Testteile, ein ganzer Lauf dauert rund eine Minute.

## Was schiefging und was daraus wurde
- **Eine Eingabemaske war fachlich richtig, aber verwirrend.** Sie wurde durch drei einfache Fragen ersetzt.
- **Das Jahr 2026 stand fest im Import.** Die Durchsicht des Codes fand das wenige Tage vor dem Jahreswechsel.
- **Ein Test sprach versehentlich einen anderen Dienst auf dem Server an.** Folgenlos, seitdem prüft jeder Testlauf vorher, ob sein Anschluss frei ist.

## Grenzen
- Gebaut für einen Nutzer im privaten Netz. Anmeldung, Rechte und Mandanten fehlen bewusst.
- Der Textexport ist keine Datensicherung, einzelne Angaben gehen dabei verloren. Gesichert werden Datenbank und Dateien.
- Der Code liegt in einem privaten Repository. Im Gespräch zeige ich ihn gern.

## Technik
Python (FastAPI, Jinja2) · SQLite · JavaScript (Service Worker, IndexedDB) · Docker · Claude Code
