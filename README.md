# Semester 3 Quiz

Lernspiel mit zwei Fächern, umschaltbar oben auf der Startseite:

**Betriebssysteme** (*Operating Systems and Distributed Systems*): 358 Multiple-Choice-Fragen in 12 Kapiteln, mit Schwerpunkt auf Verständnisfragen und Definitionen statt Folien-Details (Prozesse, Threads, Scheduling, Deadlocks, Memory Management, File Systems, I/O & RAID, Virtualisierung, HTTP/3 & QUIC …).

**New Public Management:** 162 Multiple-Choice-Fragen in 13 Themen mit 24 Schemata (Verwaltungsreform, Bürokratie, NSM, Doppik, Privatisierung, Aktivierender Staat, Länderreformen, Change Management, E-Akte).

Optimiert fürs Smartphone, funktioniert aber auch am Desktop.

## Starten
- **Lokal:** `index.html` im Browser öffnen.
- **Am Handy:** GitHub Pages aktivieren (*Settings → Pages → Branch `main` / root*), die URL im Handy-Browser öffnen und „Zum Home-Bildschirm hinzufügen“ – dann startet das Quiz wie eine App im Vollbild.

## Features
- Zwei Fächer mit getrenntem Bestwert, Lernstand und Zurücksetzen
- Themenauswahl mit Lernstand pro Kapitel
- Modi: Klassisch, Zeitdruck (20 s), Schwächen üben
- Serien-Multiplikator, Auswertung pro Thema
- Bei falscher Antwort: Erklärung, warum genau diese Antwort falsch ist, plus die richtige Lösung
- „Falsche wiederholen“ nach jeder Runde
- 20 selbst gezeichnete Schemata (Zustandsmodelle, Paging, RAID, i-node, Hypervisor, HoL-Blocking …) bei 36 Fragen
- Fortschritt wird lokal im Browser gespeichert (`localStorage`)

## Fragen bearbeiten
Alle Fragen stehen in `questions.js`, die Erklärungen zu den falschen Optionen in `why.js` (gleiche Reihenfolge). Format:
```js
{t:"mem", q:"Frage?", o:["richtig","falsch","falsch","falsch"], a:0, e:"Erklärung"}
```
`a` ist der Index der richtigen Antwort – die Optionen werden beim Spielen gemischt.

Die NPM-Fragen, ihre Erklärungen und Schemata stehen zusammen in `npm.js`:
```js
N("n_ref","Frage?",["richtig","falsch1","falsch2","falsch3"],"Erklärung",["warum falsch1","warum falsch2","warum falsch3"],"Schema (optional)");
```
Neue NPM-Fragen immer ans Ende eines Themas hängen, sonst verrutscht der gespeicherte Lernstand.
