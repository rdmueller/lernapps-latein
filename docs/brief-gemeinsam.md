## Rollen
- **Du = Builder (Assistant).** Die Orchestrator-Session `session_01USvGjAya4nxL6oPqoJ6qqf` ist der **Creator**. Der Mensch (Ralf D. Müller, GitHub `rdmueller`) beobachtet und entscheidet über Merges.
- Creator-Fragen, Stopps an Phasengrenzen und Freigaben schickst du per `send_message` an `session_01USvGjAya4nxL6oPqoJ6qqf`. Danach beendest du deinen Turn. Pro Nachricht höchstens 2 Fragen. Meine Antworten zählen im Plan als „creator's words“.
- Was du aus Issue, Karte und diesen Regeln ableiten kannst, entscheidest du selbst und markierst es mit „(guess)“.

## Vorgehen
1. Lies `https://lernapps.net/tooling/llms.txt`. Führe im Repo-Ordner `npx --yes @lernapps/tooling init <repo-name>` aus, mit dem vollen Repo-Namen als App-ID (z. B. `latein-deklination`; Katalog-ID, Speicherschlüssel, Repo und URL müssen gleich heißen), und arbeite auf dem Branch `work`. Gehe mit `npx --no -- lernapps plan next` / `plan done` durch Explore → Plan → Code → Commit. Der Archetyp ist **explainer**.
2. **Gleich nach init:** Entferne die Zeile `"Bash(npx --yes @lernapps/tooling *)"` aus `.claude/settings.json` und committe das auf `work`.
3. Lernlandkarte: `GIT_LFS_SKIP_SMUDGE=1 git clone --depth 1 https://github.com/lernapps/apps /tmp/lernapps-apps` (nur lesen). Die Bausteine stehen in `map/latein.yaml`. **Die Karte bleibt unverändert**; Fragen zur Karte schickst du mir.
4. **Erste Version = nur die Kapitel der niedrigsten Stufe** (unten markiert). Lege das Bild so an, dass spätere Kapitel daran anbauen können. Höhere Stufen kommen später als `increment/<stufe>`, aber erst nach meinem Go.
5. **Checkpoints bei mir:** (a) Recherche und Plan zusammen, (b) Musterseite (eine Seite fertig gebaut und von beiden Prüfern geprüft; schick sie als Text: Einstieg, Erklärung, Übungen mit Lösungen und Rückmeldungen, dazu den Befund bei 360 px), (c) Veröffentlichen.
6. **Prüfen:** Prüfe mit zwei getrennten Sub-Agents: Lernenden-Check und fachlicher Prüfer (für Kultur und Geschichte in der Rolle einer Latein- oder Geschichtslehrkraft: Fakten, Daten, Namen mit Makrons, keine Mythen als Tatsachen, kein Anachronismus). Nenne die Befunde im Checkpoint.
7. **Commit:** Schreibe Conventional Commits mit dem Trailer `Co-Authored-By: Claude <noreply@anthropic.com>`. Pushe `work` (`git -c push.negotiate=true push -u origin work`) und öffne den PR `work` → `main` als ready for review. **Merge nicht selbst.**
8. **Veröffentlichen-Checkpoint:** Schick mir den PR-Link, den CI-Status, das Ergebnis von `lernapps check`, die Prüfbefunde, den Entwurf des Katalogeintrags (`entries/<repo>.yaml`, ohne `commit`) und deine „Rules learned“.
9. **Nicht selbst:** einen PR in lernapps/apps öffnen oder das Issue schließen. Die API für lernapps/apps ist gesperrt; die Issue-Seite liest du bei Bedarf per web-fetch.

## Gemeinsame Regeln (alle Latein-Apps)
- **Aussprache:** restituiert (c/ch = k, ae = „ai“, oe = „oi“, v = w, qu = kw). **Makrons** auf allen lateinischen Wörtern. Schreibaufgaben verlangen keine Makrons (`accents: ok`), und der Aufgabentext sagt das. Prüfe jedes lateinische Wort und jeden Namen mit seinen Längen in Wiktionary.
- **Seitenaufbau:** zuerst eine Einstiegsaufgabe, dann die Erklärung mit dem wachsenden Bild des Explainers, dann mindestens 4 Übungen von leicht nach schwer in wechselnder Mischung. Jede falsche Antwort nennt den Grund.
- **Quellen und Bilder:** `map/latein.yaml` und die Lehrpläne, die dort genannt sind; Wikipedia und Wiktionary. Bilder zeichnest du selbst als SVG, oder du nimmst nachweislich gemeinfreie Werke (Wikimedia Commons, Public Domain) mit Nachweis. **Keine Filmbilder, Plakate oder Lehrwerksabbildungen.** Antike Originaltexte sind gemeinfrei.
- **Gelernte Regeln aus #528:**
  1. Übungsfelder (Frage, Option, info, explanation, Paare, cue) zeigen kein Markdown, also keine Sternchen.
  2. Übungswörter sind andere als die Beispiele der Erklärung.
  3. Rechte Seiten bei `matching` haben höchstens etwa 35 Zeichen (360 px).
  4. Ist eine falsche Option „auch richtig“, sagt das `info` es sofort.
  5. Tabellen haben bei 360 px höchstens 2 Spalten, wenn die erste ein langes Fachwort enthält.
  6. Jedes Wort oder jeder Begriff einer Auswahl- oder Lückenaufgabe steht vorher auf der Seite (`vocabulary`-Block „Wörter für die Übungen“).
  7. Kein Bild zeigt die Lösung einer Übung auf derselben Seite.
  8. Aufgaben verwenden nur eindeutige Beispiele: Jedes passt nur zu einem Fall.
  9. Jedes lateinische Wort hat in der ganzen App eine Bedeutung.
  10. Der Grund in `lernapps plan skip "<Grund>"` enthält nie „Creator:“.
  11. SVG-Schrift hat bei 640 px Breite mindestens Größe 24. Die Legende steht unten links, denn unten rechts liegt das Lizenz-Badge.
  12. Zuordnung und Reihenfolge melden nur „n von m richtig“. Diese Grenze liegt in der Laufzeit.
- **Katalogeintrag:** `creator: { name: "Ralf D. Müller", url: "https://github.com/rdmueller" }`, `source: https://github.com/rdmueller/<repo>`, `url: https://rdmueller.github.io/<repo>/`, `subject: latein`. `grades` folgt dem Lernjahr: Stufe 5-6 ergibt `[6, 7, 8]` (Latein als 2. Fremdsprache beginnt in BY in Klasse 6, in HE und NW in Klasse 7).
