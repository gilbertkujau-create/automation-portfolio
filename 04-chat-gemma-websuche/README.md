# Chat mit lokaler KI und Websuche

> Ein KI-Agent in n8n: lokales Sprachmodell (Gemma über Ollama) mit einer eigenen Suchmaschine (SearXNG) als Werkzeug. Ziel war herauszufinden, wie weit man einem kleinen lokalen Modell bei Fakten trauen kann.

## Befund
- **Ohne Suche** erfindet das Modell seltene Fakten im selben sicheren Ton wie richtige. Beispiel: Als Gründer von n8n nannte es einen erfundenen Namen.
- **Mit der Anweisung** „sonst ‚Weiß ich nicht‘“ blieb es ehrlich, ohne bei bekannten Fakten zu verweigern.
- **Mit Suche** waren die Antworten richtig, aber nur so gut wie die Treffer. Beim Gründungsort von Zapier übernahm es den heutigen Firmensitz aus einem Treffer.
- **Stark** ist das Modell bei Text, den man mitgibt: zusammenfassen, umformulieren, als JSON auslesen. Eine unklare Menge („einige Packungen“) setzte es korrekt auf `null`.

Daraus entstand der Grundsatz für die anderen Projekte: **Das Modell liest und formuliert, Fakten und Entscheidungen kommen aus Daten und Regeln.**

## Aufbau
![Workflow Chat mit Websuche in n8n](workflow.png)


Chat Trigger → AI Agent (OpenAI-kompatibler Chat-Knoten auf Ollama, Temperatur 0,2) mit Werkzeug SearXNG (3 Treffer).
Systemanweisung: Bei Namen, Zahlen, Orten, Preisen und Aktuellem immer zuerst suchen, nur aus den Treffern antworten, Quelle nennen.

## Stolperfalle
Mit dem Ollama-Chat-Knoten kamen die Suchergebnisse nicht beim Modell an. Es antwortete trotz passender Treffer „nichts gefunden“. Über den OpenAI-kompatiblen Knoten funktionierte es. Regel: Agent mit Werkzeugen → OpenAI-kompatibler Knoten.

## Grenzen
- Kontext 4096 Tokens, deshalb ohne Gedächtnis zwischen den Fragen.
- Lernprojekt, kein Produkt.

## Technik
n8n AI Agent · Ollama mit Gemma 4 E4B (CPU) · SearXNG selbst gehostet
