# Allgemein: Apps für alle Jahrgänge

Der Ordner enthält Apps, die zu keinem bestimmten Jahrgang gehören, zum Beispiel für den Tag der offenen Tür. Jede App liegt in einem eigenen Unterordner. Es gibt keinen Build-Schritt und keine Abhängigkeiten. Nur die Schriftarten werden von Google Fonts geladen. Ohne Internet werden Ersatzschriften verwendet.

Mit GitHub Pages sind die Apps hier erreichbar:

| App | Ordner | Adresse |
|---|---|---|
| Dein Geburtstag in π | `Pi-Geburtstag/` | `https://frauotb.github.io/Mathe/Allgemein/Pi-Geburtstag/` |

---

## Dein Geburtstag in π (`Pi-Geburtstag/`)

Man gibt sein Geburtsdatum ein und sieht, an welcher Nachkommastelle von π die Ziffernfolge steht.

### Funktionen

- **Suche in drei Schreibweisen:** TTMMJJJJ, TTMMJJ und TTMM. Groß angezeigt wird die längste Schreibweise, die gefunden wurde.
- **Ziffernstreifen:** ein Ausschnitt aus π, in dem das Datum markiert ist.
- **Zwei Spiralen:** die π-Spirale vom Plakat (die ersten 1777 Nachkommastellen) und eine logarithmische Spirale über alle 5 Millionen Stellen mit der Fundstelle und allen weiteren Vorkommen.
- **Tabelle** mit erster Fundstelle und Anzahl der Vorkommen je Schreibweise.
- **Beispiel-Knopf:** π-Tag 14.03.2015 („14032015“ steht ab Stelle 309 269).
- Das zuletzt gesuchte Datum bleibt auf dem Gerät gespeichert (localStorage).

### Dateien

- `index.html`: die App (HTML, CSS und JavaScript in einer Datei)
- `pi.txt`: die ersten 5 000 000 Nachkommastellen von π (ohne „3,“), etwa 5 MB. Die App lädt die Datei beim Öffnen. Deshalb funktioniert sie nur über GitHub Pages oder einen lokalen Webserver, nicht per Doppelklick auf die Datei.

Die Ziffern wurden mit der Chudnovsky-Formel berechnet und an bekannten Stellen geprüft (Stellen 999 991 bis 1 000 000: `5779458151`, Feynman-Punkt `999999` ab Stelle 762).

### Hinweis

Ein 6-stelliges Datum (TTMMJJ) findet man in 5 Millionen Stellen fast immer. Das volle 8-stellige Datum kommt nur bei etwa jedem Zwanzigsten vor. Die App erklärt das auch selbst.
