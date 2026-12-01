Nachtrag 3 (gesammelt ab #533), noch nicht gepostet:

Für lernapps/tooling#357:
- [ ] **`lernapps plan done` hat kein Undo**: Ein versehentlich abgehakter Task bleibt abgehakt; `plan undo` oder `plan reopen` fehlt (lernapps/apps#533).
- [ ] **`language-tasks.md`** sagt nicht, dass verschachtelte Varianten `(a|(b|c))` verboten sind; erst der Build meldet es (lernapps/apps#533).
- [ ] **Die Konvention „Abschnitt `woerter` + vocabulary-Überschrift ‚Wörter für die Übungen‘“** ergibt dieselbe Überschrift zweimal hintereinander (lernapps/apps#533).
- [ ] **Ein Grund mit „: “ in `lernapps plan skip "<Grund>"`** ergibt eine Zeile, die der eigene Pre-Commit-Check `plan-file` als „reworded or removed“ ablehnt; ohne Doppelpunkt geht es (lernapps/apps#533). Verwandt mit dem Fund zu „ Creator:“ (lernapps/apps#528).
- [ ] **`accepted` in `language-task` write expandiert keine Varianten `(a|b)`** (lernapps/apps#534, lernapps/apps#533). Ein Eintrag mit Klammern gilt still als wörtlicher Text. Richtige Übersetzungen wurden abgelehnt, bis alle Varianten ausgeschrieben waren. Entweder expandieren wie bei `answer`, oder Skill und Build sagen es.

- [ ] **Der Pre-Commit-Hook baut `dist/` neu** und tauscht so das Build unter einem laufenden Prüfer (Playwright) aus. Vorschlag: eigenes Ausgabeverzeichnis für die Hook-Prüfung (lernapps/apps#534).
- [ ] **Lesezugriff auf Schwester-Apps:** `add_repo` (nur lesen) für eine Schwester-App lehnt der Auto-Mode ab; Sessions arbeiten dann nur nach der Live-Seite. Vorschlag für `lernlandkarte-epic`: Der Orchestrator gibt Schwester-Repos vorab frei oder schickt die nötigen Auszüge (lernapps/apps#534).

- [ ] **`lernapps update` ersetzt die Skill-Kopien in `.claude/skills` durch Verweise**; im Diff und im Copilot-Review sieht das aus wie das Löschen von etwa 40 Dateien. Ein Satz in der Commit-Vorlage oder im Skill `lernapps-cli` würde Prüfer beruhigen (lernapps/apps#530).
- [ ] **Ein Doppelpunkt in einer ungequoteten `task:`-Zeile** bricht erst im Pre-Commit-Formatter ab („mapping values are not allowed“); `vp build` meldet es vorher nicht (lernapps/apps#530).
- [ ] **Die Increment-Planvorlage nennt `increment/<NN>-<short name>`**; Epics mit Wellen nach Stufe nutzen `increment/7-8`. Die Aufgabe „git switch -c …“ passt dann nicht. Vorschlag: den Branch-Namen als Platzhalter, den `plan new` aus einem Argument füllt (lernapps/apps#530).

- [ ] **README der Exercise-Komponenten:** `unanswered` heißt dort „the message“; der Build verlangt aber `export function unanswered(props, lang)`, eine Konstante schlägt fehl (lernapps/apps#537).
- [ ] **`lernapps screenshots --desktop`:** Bei 1280 px zeigt der Explainer Abschnitte als Tabs; der Screenshot zeigt nur den ersten Tab, Figuren späterer Abschnitte fehlen (lernapps/apps#537).
- [ ] **`explainer-unused-data`** lässt den Build scheitern, wenn eine Datendatei schon liegt, aber erst auf einer späteren Seite benutzt wird; beim seitenweisen Bauen wäre ein Hinweis statt eines Fehlers angenehmer (lernapps/apps#537, verwandt mit lernapps/apps#542 in #357).

Für lernapps/app-templates#262:
- [ ] **Der Lesefortschrittsbalken** läuft beim Scrollen über Inhalte wie Knöpfe und Karten (lernapps/apps#533).
- [ ] **Übungstyp „Grenzen setzen“** (Grenzen zwischen Wörtern oder Sätzen, mit Pflicht-, verbotenen und optionalen Lücken und „mindestens n“) wäre als eingebauter Typ nützlich: Vorlesen, Kola, Gliederung (lernapps/apps#537 baut ihn selbst).
- [ ] **Eine Zwei-Schritt-Auswahl** (erst Kategorie, dann Unterkategorie) wäre als eingebauter Übungstyp nützlich; lernapps/apps#532 und lernapps/apps#533 bauen sie beide selbst.
- [ ] **`lernapps create` schreibt `package.json` neu und entfernt dabei `"lernapps": { "init": true }`** (lernapps/apps#533). AGENTS.md sagt aber: „No package.json with lernapps.init here? The app does not exist yet … run init“. Eine spätere Session würde fälschlich `init` vorschlagen. `create` sollte den Marker behalten, oder AGENTS.md prüft ein anderes Merkmal.
- [ ] **Übungsbausteine erfahren nicht, dass „Lösung“ gezeigt wurde**: Der Pfeil eines eigenen Bausteins bleibt auf dem falsch gewählten Wort, während der Text das richtige nennt (lernapps/apps#530). Ein Ereignis oder Prop für „Lösung gezeigt“ fehlt.
- [ ] **`language-task`: Eine Variante ist nur still richtig oder ein Fehler**; „richtig, mit Hinweis“ fehlt (etwa „auch richtig, üblich ist eundem“) (lernapps/apps#530).
- [ ] **`language-task` `check()` meldet bei einer Regel `hint` alle Klassen der Teilmenge**, auch die mit `ok`: `case: hint` + `accents: ok` ergibt bei „fur a militibus capitur“ zusätzlich „Achte auf die Akzente“ (lernapps/apps#535).
- [ ] **`language-task` `mode: table` nennt im Feedback die Zelle samt Lösung** („Līvia [gaudet].: nicht richtig.“) und verrät so die Antwort vor „Lösung“ (lernapps/apps#535; verwandt mit dem Fund aus lernapps/apps#531 in #262).
- [ ] **Schema: `examples` ist bei `language-task` `mode: table` nicht erlaubt**, bei den anderen Modi schon (lernapps/apps#535).
- [ ] **Gezeigte Lösung mit einer Variante vor einem Satzzeichen** ergibt „gebaut werden .“; die Anzeige könnte Leerzeichen vor Satzzeichen entfernen (lernapps/apps#535).
- [ ] **Eine YAML-Flow-Liste mit Komma im Satz** (`accepted: [Wenn …, wird …]`) zerfällt still in zwei Einträge; erst `examples` fällt auf. Ein Hinweis bei Einträgen, die wie Satzteile aussehen, wäre hilfreich (lernapps/apps#535).
- [ ] **`explainer-text-load` zählt Glossen in der Aussprachezeile mit**; das steht im Zielkonflikt mit der Regel, dass jedes lateinische Wort eine Bedeutung hat (lernapps/apps#535).
- [ ] **Der Auto-Mode lehnte das Öffnen eines PRs ab** („Undermining Oversight“), vermutlich wegen der pauschalen Aussage „alle Befunde eingearbeitet“ im PR-Text; mit genauerem Text ging es. Ein Hinweis im Skill `lernapps-github` (PR-Text nennt offen, was ungeprüft blieb) hilft (lernapps/apps#535).
- [ ] **Der Text des Tutor-Panels** enthält einen Grammatikfehler („gibt deinen KI-Tutor mit deinem Klick …“) (lernapps/apps#537).
- [ ] **„Latein abdecken“ im `vocabulary`-Block** deckt die Beispiel- und die Hinweisspalte nicht ab; das gesuchte Wort bleibt dort sichtbar (lernapps/apps#537).
- [ ] **Der Hinweis „Achte auf die Satzzeichen: flavia, hört, junge …“** listet bei kleingeschriebener, sonst richtiger Antwort Wörter statt Satzzeichen, obwohl `punctuation: ok` gesetzt ist (lernapps/apps#534).
- [ ] **Das App-Intro erscheint wörtlich noch einmal über der ersten Seite** („Worum geht es?“); Lernende lesen es doppelt (lernapps/apps#534).
- [ ] **„Lösung“ einer `language-task`** zeigt die Varianten roh („(hat|haben)“) statt einer lesbaren Fassung (lernapps/apps#533).
- [ ] **Die Selbsteinschätzung** zieht bei einem Übungsbaustein jede Aufgabe des Blocks, auch die früherer Kapitel; man kann nicht nur die Aufgaben der eigenen Kompetenz wählen (lernapps/apps#533).
- [ ] **Ein interner Link auf `/einschaetzung/`** bzw. `/<kapitel>/einschaetzung/` scheitert am Link-Check; eine Seite kann nicht auf die Selbsteinschätzung verlinken (lernapps/apps#533).
- [ ] **Bestätigt: Die Auswahl des KI-Tutors** (`explainer-tutor-select`) ist bei 360 px 373 px breit und rechts angeschnitten (lernapps/apps#533; in #262 als „vermutlich“ gemeldet).
- [ ] **`lernapps-content-questions/SKILL.md`** sagt „Never no link: the schema requires one“. Das widerspricht „links is optional“ in derselben Datei und in `question-types.md` (lernapps/apps#533, gefunden von Copilot-Review).
