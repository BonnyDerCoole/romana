# Română pentru Ron

Eine einzelne, offlinefähige Web-App zum Rumänischlernen für den Alltag – alles auf Deutsch, Fokus auf **Hören, Nachsprechen und Sprechen**.

## Direkt öffnen

**Online:** <https://bonnydercoole.github.io/romana/>

Die Online-Version läuft über HTTPS. Dort funktioniert die Spracherkennung mit Mikrofon in Chrome (nach Freigabe durch dich) – beim Öffnen per `file://` kann sie blockiert sein.

## Lokal öffnen

1. `index.html` herunterladen bzw. aufs Gerät kopieren.
2. Doppelt antippen/anklicken – die App öffnet sich im Browser (empfohlen: Chrome auf Android oder Windows).
3. Es werden keine Dateien aus dem Internet geladen, es gibt keine Anmeldung und keine API-Keys.

## Was drin ist

- **4 Lektionen mit 66 Einträgen** (16 / 16 / 16 / 18): „Schnell was zuraunen“, „Verliebtsein & Schwärmerei“, „Meinung sagen & über Situationen/Leute reden“, „Kurze Alltagssätze & Reaktionen“.
- **Drei-Zeilen-Darstellung** bei jedem Eintrag: Rumänisch (mit ă, â, î, ș, ț) → Deutsch → Lese-Aussprache mit Betonung und Tipp.
- **Lernkarten & Hören**, **Quiz** (4 Antworten, Bedeutung oder Hörverstehen), **Satzbau** (Bausteine antippen), **Mini-Grammatik** (5 Abschnitte, 7 Lautkarten) und **Sprech-Challenge** (5 Sätze, 60 Sekunden, Serie, Rekord).
- **Nachsprechen**: erkannten Text anzeigen, Wortvergleich farbig markieren, Prozent, 1–5 Sterne, Feedback. Wenn Spracherkennung fehlt, das Mikrofon blockiert ist oder ein Fehler auftritt, wechselt die App automatisch zur **Selbst-Bewertung**.
- **Fortschritt**: XP, 5 Stufen, Tages-Streak, Fortschritt pro Lektion und Karte, gespeichert im `localStorage` dieses Geräts (versioniert und gegen kaputte Daten abgesichert). Zurücksetzen in den Einstellungen.
- **Einstellungen**: Stimme (mit Testknopf), normales/langsames Tempo, Sound & Feedback an/aus, Browser-Hinweise.

## Stimme, Mikrofon und Offline-Hinweis

- Die Sprachausgabe nutzt die Stimmen des Geräts. Automatisch wählt die App zuerst die beste rumänische Stimme (natürliche/neuronale und Google-Stimmen vor alten lokalen Systemstimmen).
- Gibt es keine rumänische Stimme (`ro-RO`), liest eine deutsche Stimme die Lesehilfe „So sprichst du es“ vor – das klingt meist deutlich besser als eine fremdsprachige Stimme mit dem rumänischen Originaltext. Die App sagt es ehrlich an, auch im Startbildschirm. Fehlt auch eine deutsche Stimme, nimmt die App eine ähnliche Ersatzstimme (z. B. Italienisch).
- Andere Stimmen kannst du in den Einstellungen mit „Stimme testen“ ausprobieren. Dort stehen auch Tipps, wie du eine rumänische Stimme bekommst (Android, Windows/Edge, iPhone).
- Die Spracherkennung von Chrome braucht auf Android meist eine Internetverbindung und eine sichere Herkunft (HTTPS oder `localhost`). Beim Öffnen per `file://` kann sie blockiert sein. Die App bleibt dann voll nutzbar: Sie wechselt automatisch zur Selbst-Bewertung.
- Der Fortschritt bleibt auf dem jeweiligen Gerät gespeichert und übersteht das Neuladen. Auf einem anderen Gerät oder in einem anderen Browser beginnt er neu.

## Getestet

In Chromium per Playwright auf 390×844 (mobil) und 1280×900 (Desktop): alle Tabs, eine komplette Lektion, Quiz, Satzbau, Challenge bis zum Ergebnis, Drei-Zeilen-Darstellung, Speichern/Fortsetzen nach Neuladen, Reset, kaputte/veraltete Speicherdaten, Streak-Fälle sowie Sprachausgabe und Mikrofon mit Attrappen (inkl. Fallback-Stimme, `voiceschanged`, Fehlerfälle, Selbst-Bewertung und „nicht unterstützt“). Nicht auf einem echten Handy, mit echtem Mikrofon oder echten Gerätestimmen geprüft.
