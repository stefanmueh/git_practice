# BET Trainer

Brain-Endurance-Training als Web-App in einer einzigen Datei: `index.html` im Browser öffnen, kein Build nötig.

- Aufgaben: Stroop, Flanker, Go/No-Go, AX-CPT, Reaktion (Vigilanz), N-Back
- Programme: Aufbau (10 bis 30 Minuten) und Radstudie (30 Minuten nach dem Training)
- Standardtest unter festen Bedingungen, 6 Minuten
- Fachliche Grundlage und Quellen: [ANALYSE.md](ANALYSE.md)

## Was gespeichert wird

| Ebene | Inhalt | Ort |
|---|---|---|
| Reaktion | Block, Aufgabe, aktive Zeit, Uhrzeit, Reiz, Bedingung, erwartete und gegebene Antwort, richtig/falsch, Reaktionszeit, Ausgang | IndexedDB, im Artefakt auch Konto (`data/users/<id>/lists/raw`) |
| Ereignis | Blockstart und -ende, Pausen mit Grund, abgebrochene Reize, zusätzliche Antworten | wie Reaktion |
| Einheit | Zeiten, Parameter, Kennzahlen je Aufgabe, Müdigkeit, Motivation, Denkaufwand, Anstrengung, Frust, Fahrtdaten, Eingabeart, Bildrate | localStorage, im Artefakt auch Konto (`data/users/<id>`) |

Ungesicherte Daten bleiben markiert und werden wiederholt gesendet. Eine laufende Einheit wird alle 10 Sekunden zwischengespeichert. Probeläufe werden nicht gespeichert.
Export: Einheiten (CSV), Rohdaten (CSV), alles (JSON).
