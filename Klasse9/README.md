# Klasse 9: Lern-Apps (Chemie)

Der Ordner enthält Lern-Apps für den Browser. Jede App ist eine einzige HTML-Datei mit HTML, CSS und JavaScript. Es gibt keinen Build-Schritt und keine Abhängigkeiten. Nur die Schriftart Inter wird von Google Fonts geladen. Ohne Internet wird eine Ersatzschrift verwendet.

Mit GitHub Pages sind die Apps hier erreichbar:

| App | Datei | Adresse |
|---|---|---|
| Lernpfad Elektrolyse | `LernpfadElektrolyse.html` | `https://frauotb.github.io/Mathe/Klasse9/LernpfadElektrolyse.html` |

Lokal kann man jede Datei auch einfach per Doppelklick im Browser öffnen.

---

## Lernpfad Elektrolyse (`LernpfadElektrolyse.html`)

Ein Selbstlernpfad mit vier Stationen, einem Fachsprachentrainer und einem Lernprodukt:

0. Start: Startklar?
1. Was ist eine Elektrolyse? (Kathode und Anode, bewegliche Grafik zur Zinkiodid-Elektrolyse)
2. Metallgewinnung durch Elektrolyse (Exkurs, Kupfer-Raffination)
3. Korrosion von Eisen (Versuch „Rost-Detektive“ mit Eisenwolle als Zeitraffer-Animation über 48 Stunden)
4. Korrosionsschutz durch Elektrolyse (Eisenwolle verzinken)
5. Ziel: Erklär-Reel (60–90 s, 9:16, Gruppen mit 3–4 Personen), alternativ Karussell-Post

### Funktionen

- **Freischalten.** Jede Station öffnet sich, wenn in der Station davor zwei Freischalt-Aufgaben richtig gelöst sind.
- **Zeitraffer Rostversuch.** Die vier Gläser der Rost-Detektive rosten in 24 Sekunden durch 48 Stunden, mit Tag und Nacht, Zeitregler, Haltepunkten (0, 6, 24, 48 h) und Rost-Anzeige je Glas. Der Versuch muss nicht mehr angesetzt werden.
- **Interaktive Übungen.** Beschriften und Sortieren durch Ziehen oder Antippen, Selbstcheck-Fragen und Häkchen-Listen.
- **Fachsprachentrainer.** Fachwörter zum Umdrehen, Lückentexte und Satzbausteine.
- **Speichercode.** Der Fortschritt wird im Browser gespeichert. Mit dem Speichercode (z. B. `36J2-S222-2222-2K`) geht es auf jedem Gerät an der richtigen Station weiter. Storyboard-Texte sind nicht im Code enthalten.
- **Lehrkraft-Bereich.** Zeitplan, Materialliste und Sicherheitshinweise sind verschlüsselt in der Datei. Sie öffnen sich nur mit dem Lehrkraft-Code. Dort lassen sich auch alle Stationen auf einem Gerät auf einmal freischalten.

### Begleitmaterial (nicht im Repository)

- Lernjournal (PDF) mit Feld für den Speichercode
- Bewertungsbogen Erklär-Reel (PDF)
- Übersichtspräsentation zum Lernpfad
