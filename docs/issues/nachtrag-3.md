Nachtrag 3 (gesammelt ab #533), noch nicht gepostet:

Für lernapps/tooling#357:
- [ ] **`lernapps plan done` hat kein Undo**: Ein versehentlich abgehakter Task bleibt abgehakt; `plan undo` oder `plan reopen` fehlt (lernapps/apps#533).
- [ ] **`language-tasks.md`** sagt nicht, dass verschachtelte Varianten `(a|(b|c))` verboten sind; erst der Build meldet es (lernapps/apps#533).
- [ ] **Die Konvention „Abschnitt `woerter` + vocabulary-Überschrift ‚Wörter für die Übungen‘“** ergibt dieselbe Überschrift zweimal hintereinander (lernapps/apps#533).
- [ ] **Ein Grund mit „: “ in `lernapps plan skip "<Grund>"`** ergibt eine Zeile, die der eigene Pre-Commit-Check `plan-file` als „reworded or removed“ ablehnt; ohne Doppelpunkt geht es (lernapps/apps#533). Verwandt mit dem Fund zu „ Creator:“ (lernapps/apps#528).
- [ ] **`accepted` in `language-task` write expandiert keine Varianten `(a|b)`** (lernapps/apps#534). Richtige Übersetzungen wurden abgelehnt, bis alle Varianten ausgeschrieben waren. Entweder expandieren wie bei `answer`, oder Skill und Build sagen es.

Für lernapps/app-templates#262:
- [ ] **Der Lesefortschrittsbalken** läuft beim Scrollen über Inhalte wie Knöpfe und Karten (lernapps/apps#533).
- [ ] **Eine Zwei-Schritt-Auswahl** (erst Kategorie, dann Unterkategorie) wäre als eingebauter Übungstyp nützlich; lernapps/apps#532 und lernapps/apps#533 bauen sie beide selbst.
- [ ] **`lernapps create` schreibt `package.json` neu und entfernt dabei `"lernapps": { "init": true }`** (lernapps/apps#533). AGENTS.md sagt aber: „No package.json with lernapps.init here? The app does not exist yet … run init“. Eine spätere Session würde fälschlich `init` vorschlagen. `create` sollte den Marker behalten, oder AGENTS.md prüft ein anderes Merkmal.
- [ ] **`lernapps-content-questions/SKILL.md`** sagt „Never no link: the schema requires one“. Das widerspricht „links is optional“ in derselben Datei und in `question-types.md` (lernapps/apps#533, gefunden von Copilot-Review).
