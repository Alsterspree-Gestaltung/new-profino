# profino Klickdummy (Redesign)

Statischer Klickdummy für das profino-Redesign. Kein Build, keine Abhängigkeiten, kein Backend: drei HTML-Seiten mit eingebettetem CSS und JS. Alles, was „gespeichert“ wird, landet im `localStorage` des Browsers.

- Live: https://profino-redesign.netlify.app (Netlify baut automatisch bei jedem Push auf `main`)
- Repo: https://github.com/Alsterspree-Gestaltung/new-profino (öffentlich, also nichts Vertrauliches committen)
- Zwei Leute arbeiten parallel daran (Niclas und Florian), jeweils mit Claude Code. Siehe „Zusammenarbeit“ unten.

## Dateien

| Datei | Inhalt |
|---|---|
| `index.html` | Startseite / Landingpage, Rechtstexte als eigene Seiten |
| `registrierung.html` | Mehrstufige Registrierung (Rolle, Bildungswelt, Themen, Register-IDs, Übersicht) |
| `portal.html` | Eingeloggtes Portal, Routing über Hash: `#home`, `#profil`, `#kalender`, `#messehalle`, `#live`, `#kongresse`, `#tagungen`, `#mediathek`, `#nachrichten`, `#stand`, `#detail`, … |
| `finn/finn3.js` | Assistent „Finn“ (Feder-Figur, Panel). Modus pro Seite über `window.FINN_MODE` (`landing`, `reg`, `portal`) |
| `fonts/` | Public Sans, selbst gehostet |
| `media/` | Videos (mp4 + webm) und Fotos |
| `_headers` | Netlify-Header inkl. Content-Security-Policy |

Die HTML-Dateien sind aus Claude-Artifacts entstanden: Sie beginnen mit zwei verschachtelten `<!doctype html>`-Köpfen und haben einzelne sehr lange Zeilen (bis ~30.000 Zeichen). Das ist so gewollt, nicht „aufräumen“.

## Lokal ansehen

```bash
python3 -m http.server 8000
```

Dann http://localhost:8000 öffnen. Nützliche URL-Parameter im Portal:

- `?welt=vers|inv|beide` setzt die Bildungswelt (Versicherung, Investment, beide)
- `?live=1` / `?live=0` erzwingt den Live-Zustand (laufendes Webinar)
- `?intro` zeigt das Onboarding / den ersten Login erneut

Zurücksetzen: in der Konsole `Object.keys(localStorage).filter(k=>k.startsWith('pf-')||k.startsWith('finn')).forEach(k=>localStorage.removeItem(k))`. Hell/Dunkel wechselt automatisch nach Uhrzeit (19–7 Uhr dunkel), Schlüssel `pf-theme`.

## Regeln beim Bearbeiten

- **Kleine, gezielte Änderungen.** Mit Grep die Stelle finden (`grep -o '.\{120\}Suchbegriff.\{120\}' portal.html`), dann mit Edit einen eindeutigen Ausschnitt ersetzen. Dateien nie komplett neu schreiben, nicht formatieren, nicht in Module aufteilen.
- **Änderungs-Kommentar an jede inhaltliche Änderung:** `/* TT.MM. (Name): was und warum */` im CSS/JS bzw. `<!-- TT.MM. (Name): … -->` im Markup. Der Name ist die Person, von der der Wunsch kommt. Beispiel: `<!-- 16.11. (Niels): 2FA als Vision markiert (Schalter gesperrt) -->`.
- **Gleiche Dinge sind an mehreren Stellen gebaut.** Kategorien, Zulassungsarten, Register-IDs, Bildungswelten gibt es in `registrierung.html` *und* in `portal.html` (Profil, erster Login). Bei Änderungen beide Stellen prüfen und angleichen.
- **Vision-Markierung** für Funktionen, die gezeigt, aber noch nicht gebaut werden: `${visionBadge()}` hinter das Label, `data-vision` an das Element (Klick zeigt dann den Hinweis-Toast), Bedienelement ggf. `disabled`. Text: „Vision. Wird in der nächsten Ausbaustufe implementiert.“
- **Content-Security-Policy** (`_headers`) erlaubt nur eigene Quellen: keine CDNs, keine externen Fonts/Bilder/Skripte. Neue Medien nach `media/`, Fonts nach `fonts/`.
- **Design-Tokens** stehen pro Datei in `:root` (`--ink`, `--action`, `--accent`, `--line`, …). Neue Farben/Radien als Token, keine Hex-Werte im Code verstreuen. Dark Mode immer mitprüfen.
- Neue `localStorage`-Schlüssel mit Präfix `pf-` und immer in `try/catch`.

## Sprache und Ton

- Oberfläche auf Deutsch, Anrede „Sie“.
- Genderneutral: „Ansprechperson(en)“, „Teilnehmende“, „Jemand ist online“. Nicht „Ansprechpartner“, „Teilnehmer“.
- Demo-Nutzer im Dummy heißt Florian H. (Kürzel FH). Hat nichts mit dem Kollegen Florian zu tun.

## Prüfen vor dem Commit

- Seite lokal im Browser öffnen, geänderte Stelle durchklicken, Konsole auf Fehler prüfen.
- Desktop und mobil (375 px) ansehen, hell und dunkel.
- Wenn die Änderung Registrierung und Portal betrifft: beide Flows einmal durchgehen.

## Zusammenarbeit (Git)

- Vor jeder Arbeit: `git pull --rebase origin main`.
- Ein Thema pro Commit. Commit-Nachricht auf Deutsch im Format `Bereich: was sich für Nutzende ändert`, z. B. `Registrierung: Weiter-Button reagiert sofort auf ausgefüllte Register-ID`.
- Kurz nach dem Commit pushen, damit der andere nicht auf altem Stand weiterarbeitet. Vor dem Push nochmal `git pull --rebase origin main`.
- Ein Push auf `main` geht sofort live. Größere oder unfertige Umbauten auf einem eigenen Branch machen und erst mergen, wenn sie fertig sind.
- `portal.html` ist eine einzige große Datei: Konflikte sind wahrscheinlich, wenn beide gleichzeitig daran arbeiten. Kurz absprechen, wer an welchem Bereich sitzt. Bei einem Rebase-Konflikt beide Änderungen erhalten, nicht einfach eine Seite übernehmen.
- Niemals `git push --force` auf `main`.
