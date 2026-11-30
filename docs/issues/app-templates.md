Titel: Explainer: Funde aus dem Epic Latein (Übungen, Rückmeldungen, Navigation)

Funde aus der Umsetzung der Latein-Explainer (lernapps/apps#545, sechs Apps: lernapps/apps#528, lernapps/apps#540, lernapps/apps#541, lernapps/apps#529, lernapps/apps#531, lernapps/apps#542). Die Zahlen in Klammern nennen das Issue der App, in der der Fund auftrat. Alle Funde liegen in der Laufzeit; die Apps konnten sie nicht selbst beheben.

## Rückmeldungen

- [ ] **`matching` und `ordering` melden nur „n von m richtig“** (lernapps/apps#528, lernapps/apps#540, lernapps/apps#541, lernapps/apps#542). Lernende erfahren nicht, welche Paarung falsch ist. Die Rückmeldung „Lies dazu noch einmal …“ nennt keine Stelle (lernapps/apps#529, lernapps/apps#531).
- [ ] **`true-false` zeigt nach einer falschen Antwort nur den `hint`**, nicht die `explanation` (lernapps/apps#540, lernapps/apps#542).
- [ ] **`language-task` `mode: table`**: keine `mistakes` je Zelle (lernapps/apps#529). Nach einer falschen Antwort zeigt die Zeile die Lösung roh in Klammern („[possum]: nicht richtig“), bei vorgegebenen Zeilen deren Wert statt der falschen Eingabe (lernapps/apps#531).
- [ ] **`language-task` choice**: Ein `mistakes`-Eintrag mit dem ganzen Satz statt dem Lückenwort greift nie, und der Build meldet das nicht (lernapps/apps#531).
- [ ] **Eine alte Rückmeldung bleibt stehen**, bis erneut „Prüfen“ gedrückt wird (lernapps/apps#531).
- [ ] **Der Knopf „Lösung“** steht in Übungen über der Rückmeldung, bei Fragen darunter (lernapps/apps#531).

## Bedienung

- [ ] **Optionen werden nicht gemischt** (lernapps/apps#540): Ohne Regel landet die richtige Antwort leicht immer an derselben Stelle. Auswahllisten bei `language-task` choice sind alphabetisch sortiert, die Position lässt sich nicht steuern (lernapps/apps#531).
- [ ] **Auswahllisten sind etwa 30 px hoch**, unter den 44 px für Tippflächen (lernapps/apps#531).
- [ ] **Der Knopf „Sonderzeichen“ erscheint auch bei `accents: ok`** (lernapps/apps#541).
- [ ] **Auswahlliste des KI-Tutors** ist bei 360 px vermutlich 373 px breit (lernapps/apps#540, gemessen, nicht im Bild bestätigt).

## Navigation und Darstellung

- [ ] **„Loslegen“ auf der Startseite überspringt die Wiederholungsseite** (`recap`) und führt zur ersten Inhaltsseite (lernapps/apps#529, lernapps/apps#542).
- [ ] **Der Link zur Wiederholung zeigt die rohe Id** („latein/wortarten“) statt des Namens des Bausteins (lernapps/apps#529, lernapps/apps#531).
- [ ] **Die letzte Seite hat weder „Weiter“ noch „Zurück zum Start“** (lernapps/apps#531).
- [ ] **Der Wortblock zeigt das Genus als „(m)“**, der Fließtext der Apps schreibt „m.“ (lernapps/apps#529).
- [ ] **Das Lizenz-Badge** verdeckt bei 360 px den unteren Rand eines Bilds (lernapps/apps#528, lernapps/apps#542; bekannt aus #218). Die Apps lassen unten mindestens 50 px frei.
