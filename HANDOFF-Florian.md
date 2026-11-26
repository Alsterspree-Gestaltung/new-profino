# Handoff: profino Klickdummy

Hi Florian,

hier kurz alles, damit wir ab jetzt zu zweit am Klickdummy fürs profino-Redesign arbeiten können.

## Worum es geht

Ein klickbarer Dummy (kein echtes Produkt): Startseite, Registrierung und das eingeloggte Portal mit Profil, Kalender, Messehalle, Live, Kongressen, Mediathek, Nachrichten. Er dient dazu, Abläufe und Inhalte mit Stakeholdern abzustimmen. Was noch nicht gebaut werden soll, aber gezeigt wird, ist mit einem **„Vision“-Tag** markiert.

- Live: https://profino-redesign.netlify.app
- Repo: https://github.com/Alsterspree-Gestaltung/new-profino

## Einrichten (einmalig)

1. Das Repo gehört der GitHub-Organisation Alsterspree-Gestaltung. Du brauchst dort Zugriff (Einladung in die Organisation oder als Collaborator), bitte annehmen.
2. Repo klonen und in Claude Code (Desktop-App oder CLI) öffnen:

   ```bash
   git clone https://github.com/Alsterspree-Gestaltung/new-profino.git
   ```

3. Lokal ansehen: im Ordner `python3 -m http.server 8000` starten, dann http://localhost:8000 öffnen. Oder Claude bitten, die Seite im Browser-Pane zu öffnen.

Die Datei `CLAUDE.md` im Repo erklärt Claude (und dir) Aufbau, Konventionen und Regeln. Claude liest sie automatisch, du musst sie nicht jedes Mal erwähnen. Einmal selbst durchlesen lohnt sich trotzdem.

## So arbeiten wir

- **Mit Claude Code, in kleinen Schritten.** Eine Änderung beschreiben („Im Profil unter Themen soll …“), im Browser prüfen, committen, pushen. Lieber zehn kleine Commits als ein großer.
- **Vorher pullen, danach zügig pushen.** Jeder Push auf `main` ist nach ca. einer Minute live auf Netlify. Unfertiges oder größere Umbauten auf einem eigenen Branch, erst mergen, wenn es passt.
- **Absprechen, wer woran sitzt.** Fast alles liegt in einer großen Datei (`portal.html`). Wenn wir beide gleichzeitig im selben Bereich arbeiten, gibt es Konflikte. Kurze Nachricht reicht: „Ich mache gerade Profil > Berufsprofil.“
- **Wünsche nachvollziehbar halten.** An jede Änderung kommt ein kurzer Kommentar mit Datum und von wem der Wunsch kam, z. B. `/* 16.11. (Niels): … */`. Claude macht das automatisch, wenn du sagst, von wem das Feedback stammt.
- **Commit-Nachrichten auf Deutsch**, Format `Bereich: was sich ändert`. Siehe `git log` für Beispiele.

## Worauf achten

- Registrierung und Portal zeigen viele Dinge doppelt (Kategorien, Zulassungsarten, Register-IDs, Bildungswelten). Wenn sich etwas ändert, beide Stellen angleichen.
- Sprache: „Sie“, genderneutral („Ansprechperson“, „Teilnehmende“).
- Immer auch mobil und im Dark Mode anschauen (ab 19 Uhr schaltet der Dummy automatisch auf dunkel).
- Das Repo ist öffentlich: keine echten Kundendaten, Zugangsdaten oder internen Dokumente committen.
- Der Demo-Nutzer im Dummy heißt zufällig auch Florian H. 🙂

## Aktueller Stand (18.11.2026)

Zuletzt umgesetzt: Kategorien als flache Liste (Registrierung, erster Login, Profil), mehrere Register-IDs mit Art der Zulassung, Vision-Markierungen (Titelbild, Profil-Vorschau, Profil teilen, Berufsprofil, 2FA), Live-Anzeige ohne Teilnehmendenzahl, „Ansprechperson“ statt „Ansprechpartner“ im Portal. Details im `git log`.

Offene Punkte und nächste Feedbackrunde besprechen wir direkt. Bei Fragen einfach melden.

Niclas
