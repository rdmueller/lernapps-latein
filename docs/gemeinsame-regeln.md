# Gemeinsame Regeln: Latein-Explainer (Epic lernapps/apps#545)

Diese Regeln gelten für alle 15 Latein-Sessions. Später gelernte Regeln stehen unten mit Datum. Der Orchestrator schickt sie einmal an alle laufenden Sessions.

## Zuschnitt

- Ein Issue, ein Repo, eine Session. Die Repos heißen `rdmueller/latein-<name>`, siehe Tabelle unten.
- Die erste Version enthält nur die Kapitel der niedrigsten Stufe des Explainers. Jede höhere Stufe folgt als eigenes Inkrement auf dem Branch `increment/<stufe>` mit eigenem PR. Ein Inkrement beginnt erst nach dem Go des Orchestrators.
- Jede Seite behandelt einen Baustein. Die Reihenfolge folgt den `requires` in `map/latein.yaml`.
- Die Lernlandkarte bleibt unverändert. Fragen zur Karte gehen an den Orchestrator.
- Ein Kapitel, das Bausteine anderer Explainer braucht, beginnt mit einer Wiederholungsseite (`recap: [latein/<id>, …]`).

## Sprache und Schreibweisen

- **Aussprache:** Die App nutzt die klassisch-restituierte Aussprache: c und ch immer wie k, ae wie „ai“, oe wie „oi“, v wie deutsches w, qu wie kw. Die traditionelle Schulaussprache (c vor e/i/ae/oe wie „z“, ae wie „ä“) wird einmal neutral als ebenfalls richtig genannt.
- **Makrons:** Alle lateinischen Wörter und Beispiele tragen Längenzeichen. Schreibaufgaben verlangen keine Makrons (`accents: ok`), und der Aufgabentext sagt das. Wo nur die Länge entscheidet, wählen die Lernenden eine Antwort, statt sie zu tippen.
- **Lateinische Wörter:** Jedes Lemma wird mit seinen Längen in Wiktionary oder einem Schulwörterbuch geprüft. Wortfamilien stimmen etymologisch; Herleitungen nach bloßem Wortklang (porta/portāre) sind ausgeschlossen.
- **Namen:** Im deutschen Fließtext stehen römische Götter- und Personennamen in deutscher Form (Jupiter, Juno, Neptun, Mars, Merkur, Romulus). In serifenloser Schrift liest man „Iuppiter“ sonst als „luppiter“. Die lateinische Form mit Makrons steht nur dort, wo ausdrücklich Latein gezeigt wird: im `vocabulary`-Block und in Aufgaben, die den lateinischen Namen abfragen. Bei Namen mit I- am Anfang sagt die Seite einmal, dass das I wie J klingt. Griechische Namen stehen in der üblichen deutschen Schreibung ohne Makrons (Zeus, Athene, Odysseus, Hektor). Der deutsche Text schreibt „Troja“.
- **Begriffe:** Die Begriffe des Issues gelten (Leitidee, Bild, Kapiteltitel). Fachbegriffe stehen deutsch mit lateinischem Namen in Klammern, wo Schulbücher ihn nutzen (Ablativ, Paenultima).

## Aufgaben und Rückmeldungen

- Jede Seite: zuerst eine kleine Aufgabe zum Einstieg, dann die Erklärung mit dem wachsenden Bild des Explainers, dann mindestens 4 Übungen von leicht nach schwer in wechselnder Mischung.
- Jede falsche Antwort nennt die Regel. Typische Fehler bekommen eine eigene Rückmeldung.
- Übungswörter sind andere Wörter als die Beispiele der Erklärung.
- Keine Sternchen in Übungsfeldern, denn sie zeigen kein Markdown.
- Bei Zuordnungen bleibt die rechte Seite kurz, damit bei 360 px nichts abgeschnitten wird.

## Quellen

- `map/latein.yaml` mit den Lehrplänen, die dort genannt sind (HE, BY, NW, KC Hessen).
- Wiktionary (de/en) und Wikipedia für Längen, Etymologie und Grammatikbegriffe.
- Keine Texte aus Lehrwerken übernehmen. Originaltexte (Phaedrus, Caesar, Ovid, Martial) sind gemeinfrei und dürfen zitiert werden.

## Prüfen

- Jede Session prüft mit zwei eigenen Sub-Agents: einem in der Rolle der Lernenden und einem fachlichen Prüfer in der Rolle einer Latein-Lehrkraft. Der fachliche Prüfer kontrolliert Längen, Betonung, Formen, Etymologie und Rückmeldetexte.
- Die Musterseite ist ein Tor: erst eine Seite fertig bauen und prüfen, dann den Checkpoint beim Orchestrator, dann die übrigen Seiten.
- `npx --no -- lernapps check` muss grün sein. Dazu kommt eine Sichtprüfung bei 360 px.

## Checkpoints beim Orchestrator

Recherche und Plan, Musterseite, Veröffentlichen (PR grün), danach je Inkrement.

## Rechte

- Sessions pushen nur auf `work` und `increment/*` (`.claude/settings.json` auf `main`) und öffnen PRs nach `main`.
- **Der Orchestrator führt `init` vor dem Start der Session aus** (`npx --yes @lernapps/tooling init latein-<name>` auf `work`, npx-Zeile entfernen, pushen). Der Auto-Mode der Sessions lehnt `init` trotz Allow-Regel ab (#528, #540, #541, #529, #542). Die Session beginnt mit `git checkout -B work origin/work` und `npm install`. Vor dem Commit führt der Orchestrator auch `npm install` und `npx --no -- lernapps skills --archetype explainer` aus. Sonst steht der Plan mit `<archetype>`-Platzhaltern in HEAD, und der Check `plan-file` lehnt danach jeden Plan-Commit ab (#542).
- `init` bekommt immer den Repo-Namen als App-ID: `npx --yes @lernapps/tooling init latein-<name>`. Katalog-ID, Speicherschlüssel (`lernapps:latein-<name>:…`), Repo und URL müssen gleich heißen, sonst scheitert die Listing-Regel `own-data-only` (#540, #541).
- Direkt nach `npx --yes @lernapps/tooling init` entfernt die Session die Zeile `"Bash(npx --yes @lernapps/tooling *)"` aus `.claude/settings.json` und committet das auf `work`. Danach läuft nur noch `npx --no -- lernapps …`, also ohne Download. Ein Update (`npx --yes @lernapps/tooling@latest update`) gibt der Mensch einzeln frei.
- Über den Merge entscheidet der Mensch. Den Katalogeintrag in lernapps/apps stellt der Orchestrator über den Fork `rdmueller/lernapps-apps`.
- Katalogeintrag: `creator: { name: "Ralf D. Müller", url: "https://github.com/rdmueller" }`, `source: https://github.com/rdmueller/latein-<name>`, `url: https://rdmueller.github.io/latein-<name>/`.

## Repos und Reihenfolge

| Schicht | Issue | Repo | Stufen |
|---|---|---|---|
| 1 | #528 Wortbaum | latein-wortbaum | 5-6, 7-8, 9-10 |
| 1 | #540 Familie in Rom | latein-familie-in-rom | 5-6, 7-8, 9-10 |
| 1 | #541 Götter und Helden | latein-goetter-helden | 5-6, 7-8 |
| 2 | #529 Deklinationsbaukasten | latein-deklination | 5-6, 7-8, 9-10 |
| 2 | #531 Konjugationsbaukasten | latein-konjugation (Repo fehlt noch) | 5-6, 7-8, 9-10 |
| 2 | #542 Roms Weg | latein-roms-weg | 5-6, 7-8, 9-10 |
| 3 | #543 Spurensuche | latein-spurensuche | 5-6, 7-8, 9-10 |
| 3 | #530 Pronomen | latein-pronomen | 5-6, 7-8 |
| 4 | #532 Sätze bauen | latein-saetze | 5-6, 7-8 |
| 5 | #533 Was die Fälle leisten | latein-faelle | 5-6, 7-8 |
| 6 | #534 Satz im Satz | latein-satz-im-satz | 5-6, 7-8, 9-10 |
| 7 | #535 Passiv | latein-passiv | 9-10 |
| 7 | #537 Übersetzungsweg | latein-uebersetzen | 5-6, 7-8, 9-10 |
| 8 | #536 Konjunktiv | latein-konjunktiv | 9-10 |
| 8 | #538 Wirkungs-Lupe | latein-literatur | 7-8, 9-10 |

Die Schichten ergeben sich aus `check.mjs --relations` (siehe `zuschnitt-check.md`). Eine Schicht setzt nur Explainer früherer Schichten voraus.

## Gelernte Regeln

2026-11-30, aus #528 (erste Version):

1. Übungsfelder (Frage, Option, info, explanation, Paare, cue) zeigen kein Markdown. Lateinische Wörter stehen dort ohne Sternchen.
2. Übungswörter sind andere Wörter als die Beispiele der Erklärung und stehen ungetrennt. Sonst blättern die Lernenden nur zurück.
3. Die rechten Seiten einer `matching`-Aufgabe haben höchstens etwa 35 Zeichen, denn die Auswahllisten schneiden bei 360 px ab.
4. Betonungs-Schreibaufgaben nutzen `form: { case: ok, punctuation: ok }`.
5. Ist eine falsche Option der Einstiegsfrage später „auch richtig“ (zum Beispiel die Schulaussprache), sagt das `info` es sofort.
6. Tabellen haben bei 360 px höchstens 2 Spalten, wenn die erste ein langes Fachwort enthält. Das Fachwort steht dann fett vor einem Doppelpunkt in derselben Zelle.
7. Jedes Wort einer Auswahl- oder Lückenaufgabe steht vorher mit Bedeutung auf der Seite, im `vocabulary`-Block „Wörter für die Übungen“.
8. Kein Bild zeigt die Lösung einer Übung auf derselben Seite.
9. Lautgesetze sind historisch formuliert („in alter Zeit wurde s zu r“), nie als heute gültige Regel.
10. Verwandte Wörter dürfen verschiedene Längen haben (dux/dūcere). Die Länge ist nie ein Kriterium für Verwandtschaft.
11. Aufgaben verwenden nur eindeutige Wörter. Bei Zuordnungen zu Regelfällen passt jedes Wort nur zu einem Fall (deus statt Rōma).
12. Jedes lateinische Wort hat in der ganzen App eine Bedeutung (capere „fassen, nehmen“).
13. Muta cum liquida bleibt eine Randnotiz. Wörter mit Muta cum liquida stehen in keiner Übung, auch nicht fenestra (-str-).
14. Prozess: Der Grund in `lernapps plan skip "<Grund>"` darf „Creator:“ nicht enthalten, weil das Tooling dort abschneidet.
15. Prozess: Lernenden-Check und Fachprüfer fanden kaum dieselben Fehler. Beide sind als getrennte Sub-Agents nötig.
16. SVG-Bilder: Die Schrift hat bei 640 px Breite mindestens Größe 24. Die Legende steht unten links, denn unten rechts liegt das Lizenz-Badge.
17. Zuordnungs- und Reihenfolge-Aufgaben melden bei Fehlern nur „n von m richtig“. Diese Grenze liegt in der Laufzeit und lässt sich in der App nicht ändern.

2026-11-30, aus #540 und #541 (Musterseiten und Pläne):

18. Die Laufzeit mischt die Optionen nicht. Die richtige Option steht nicht immer an derselben Stelle.
19. Erfundene Figuren werden auf der Startseite und auf Seite 1 als erfunden benannt („Die Familie ist erfunden. Was sie erlebt, gab es so in Rom.“).
20. Fakten gelten für die gewählte Zeit (#540: 110 n. Chr.). Republikanische Einrichtungen werden nicht in die Kaiserzeit übertragen.
21. Mythen gelten als Sage. Daten wie 753 v. Chr. stehen als römische Überlieferung da.
22. Klasse 6: keine Zahlen, die die Lernenden nicht prüfen können (Studien, Prozente), und kein Heiratsalter.

2026-11-30, aus #540 (erste Version):

23. Text oder Bildunterschrift erklären jede Form und Farbe eines Plans.
24. Planaufgaben fragen nach der Aufgabe eines Orts, nicht nach seiner Form.
25. Wortschatz Klasse 6: keine Wörter wie „Versammlungen“, „Amtssitz“, „Staatsoberhaupt“. Fachwörter wie „Senator“ oder „Stände“ werden beim ersten Vorkommen erklärt.
26. Der Wortblock widerspricht keiner Aufgabe.
27. Kaiserzeit statt Republik: das Forum ohne Großhandel und Volksversammlung, die Ehe ohne Gewalt des Mannes (sine manu).
28. Eine Geschichte verspricht nur, was eine Seite einlöst. Eine Figur ist zur selben Zeit an einem Ort. Es gibt keine Verweise auf Kapitel, die noch nicht existieren.
29. Unten rechts im SVG liegt das Lizenz-Badge: Dort stehen weder Legende noch Punkte noch Figuren.
30. Prozess: Plan-Aufgaben nur mit `lernapps plan add` oder `plan skip` ändern, nie von Hand. Der Brief an den Lernenden-Prüfer sagt, dass die Lösung unter dem Feedback erscheint.

2026-11-30, aus #541 (erste Version):

31. Ein Bild darf eine Übung weder lösen noch widerlegen. Was Bilder zeigen (Reiserouten, Personen im Gemälde), wird nicht abgefragt.
32. Kennzeichen (Attribute) nennt ein Textblock direkt nach dem Bild. Die Übung verbindet Bild und Tabelle, statt aus der Tabelle abschreiben zu lassen.
33. Aussprachehinweise stehen nicht im `note` des Vokabelblocks, sonst verraten sie beim Abdecken das Wort. Sie stehen als Text davor.
34. `true-false` braucht einen `hint`. Schreibaufgaben brauchen `mistakes` für typische Verwechslungen.
35. Nie „X ist der griechische Y“, sondern „Y heißt bei den Römern X“.
36. Ein Bild, das wächst, zeigt keinen Anachronismus: „Latium“ vor der Gründung, „Rom“ erst auf der Romulus-Seite.
37. Jede Person, jeder Ort und jeder Begriff wird dort eingeführt, wo er zuerst vorkommt, auch in Bildunterschriften und Rückmeldungen.
38. Erklärungen nach Zuordnung und Reihenfolge bleiben knapp, denn die 350 Wörter einer Aufgabe sind schnell erreicht.
39. SVG-Namen haben bei 640 px Breite Schriftgröße 30, kleine Nebenfiguren mindestens 24.

2026-11-30, aus #529 (erste Version):

40. Ein Merke-Kasten nennt Regeln, nie das Wort einer Übung derselben Seite.
41. `mistakes` decken ab, wie Lernende wirklich schreiben (ohne Makrons, kleingeschrieben, mit typischen Verwechslungen).
42. Bilder lassen unten rechts einen leeren Streifen für das Lizenz-Badge.

2026-11-30, aus #542 (erste Version):

43. Jede Markierung eines Bilds steht in der Legende. Unten im SVG bleiben mindestens 50 px frei.
44. „Sage“ steht für Erzählungen, „überliefert“ für Daten und Personen; beides wird beim ersten Vorkommen erklärt.
45. Rechnen über Christi Geburt nur mit festen Zeitpunkten, nie mit Lebensalter, und mit einem Beispiel vorher. Höchstens eine Rechenaufgabe je Seite.
46. Weder Steckbrief noch Einleitung verraten die Einstiegsaufgabe.
47. Eine Bildunterschrift nennt nur, was das Bild zeigt.
48. Ein Thema der Wiederholungsseite wird später aufgegriffen, nicht wörtlich wiederholt.

2026-11-30, aus #531 (erste Version):

49. Bei `language-task` choice ist `mistakes.answer` das Lückenwort, nicht der ganze Satz. Sonst greift keine Rückmeldung, und der Build meldet nichts.
50. Ein Datenfeld `de` in `src/data/*.yaml` wird als Sprache gelesen; das Feld heißt deshalb `bedeutung`.
51. Die Auswahl wird mit „●“ markiert, nicht mit „✓“. Ein Haken neben einer falschen Antwort liest sich als „richtig“.
52. Regel- und Fehlertexte nennen nie das abgefragte Wort als Beispiel.
53. Es werden keine Bausteine angeboten, die falsche Formen ergeben (laudā+ō).
54. Lateinwörterbücher führen Verben unter der 1. Person Singular: „In Wörterlisten: vocāre, vocō“.

2026-11-30, aus #530 und #543 (Musterseiten):

55. Jeder lateinische Satz wird auf Kongruenz von Subjekt und Prädikat geprüft. Ein Neutrum Plural als Subjekt verlangt das Prädikat im Plural. Der Fachprüfer bekommt das als eigenen Prüfpunkt.
56. Eine Zuordnungs- oder Zeigeraufgabe darf sich nicht über bloßen Vergleich von Buchstaben oder Klang lösen lassen. Dagegen helfen Sätze mit anderem Fall und Störwörter mit gleicher Endung.
57. Mehrdeutige Formen wie *nostrum*, *nostrī* oder *ea* werden mit allen Möglichkeiten behandelt, nie als „heißt nicht X, sondern Y“.

2026-11-30, aus #530 (erste Version):

58. Eine Zeigeraufgabe hat keinen Einheitstrick pro Seite: Sätze werden gemischt, das Subjekt steht mal im ersten, mal im zweiten Satz.
59. Die Fakten der Geschichte (Alter, Besitz, Verwandtschaft) werden vor jedem Übungssatz geprüft. Jede Person wird einmal mit Alter eingeführt, danach nur mit Namen.
60. „Ersetzen an derselben Stelle“ (gleicher Fall) und „zurückzeigen aus einem neuen Satz“ (eigener Fall) werden im Text auseinandergehalten.

2026-11-30, aus #543 (erste Version):

61. Jede Seite ist ohne die Wiederholungsseite verständlich, denn „Loslegen“ überspringt sie. Jede Szene sagt, wer links und wer rechts steht.
62. Jede Seite endet an dem Ort, an dem die nächste beginnt.
63. Nie „jeder“ oder „alle“ sagen, wo es Ausnahmen gibt.
64. Eine Lücke, deren Antwort schon in der Aufgabe steht, prüft nichts.
65. Weder ein „Vorbild“ noch ein Werktitel werden ohne Beleg behauptet.

2026-11-30, aus den Inkrementen:

66. „Präsens = Perfekt“ gilt nur bei Verben der konsonantischen Konjugation ohne Stammveränderung (dēfendit, ascendit). *respondēre* ist e-Konjugation: Das Präsens heißt *respondet*. Bei jedem solchen Beispiel wird die Konjugationsklasse geprüft.
67. Nominativ und Akkusativ sind gleich bei Neutra und bei den -ēs-Pluralen der 3. Deklination. Ein Satz mit zwei solchen Formen ist mehrdeutig („Mīlitēs hostēs petunt“) und wird ersetzt.

68. Ein lateinischer Satz hat genau eine Lesart, auch bei der Bedeutung des Verbs.
69. Ablenker sind auch im Deutschen falsch. Ein Ablenker, der einen sinnvollen deutschen Satz ergibt, ist eine zweite richtige Antwort.
70. Schreibaufgaben akzeptieren alle gleichwertigen deutschen Übersetzungen, vor allem die aus dem Vokabelblock.
71. Weder Abschnittsüberschriften noch Notizen im Vokabelblock verraten eine Antwort.
72. Formen, die noch nicht gelernt sind (etwa ein Ablativ), werden in Übungen glossiert (*gladiō*: mit dem Schwert).

73. Fehlermeldungen (`mistakes`) in Aufgaben mit `accents: ok` stehen ohne Makron. Die Laufzeit vergleicht sie nicht akzentneutral.
74. Keine Tabellen-Übung direkt unter derselben gedruckten Tabelle. Die Übung fragt eine andere Zeit oder ein anderes Wort ab.
75. Ein Platzname im Baukasten verrät die Steinart nicht, wenn gerade die Wahl der Steinart geübt wird.
76. Ein Einstiegsdialog übersetzt nicht, was die Einstiegsfrage abfragt.

77. Eine Regel nennt alle ihre Bedingungen (Mischstämme: nur bei einem Genitiv mit einer Silbe mehr; sonst patrum, mātrum).
78. Fachbegriffe werden vor ihrem ersten Gebrauch erklärt, auch in Spaltentiteln.
79. Eine Einstiegsaufgabe lässt sich nicht per Augenschein lösen. Ein Schild oder Rätsel vom Einstieg wird im Rückblick aufgelöst.
80. Nach einem Merge setzt die Session kein Rebase und keinen Force-Push auf. Plan-Commits kommen auf einen neuen Branch auf main-Basis mit eigenem PR.

81. Eine Meldung wie „Schau noch einmal auf X“ endet mit der Frage, nicht mit dem Namen der Rolle. Sonst steht die Lösung da.
82. Vor jedem Satz wird auch die Genitiv-Lesart geprüft. Formen auf -ī/-ae können Gen. Sg. oder Nom. Pl. sein und machen ganze Sätze doppeldeutig.
83. Regeln der Stufe 5-6 sind so formuliert, dass spätere Kapitel ihnen nicht widersprechen („meist“, „in diesem Kapitel“).
84. Positionsmuster werden über die ganze App geprüft (Stelle der richtigen Option, Stellung von Prädikat und Attribut), nicht nur pro Seite.
85. In Anreden steht der Vokativ (Tite!), oder die angeredete Person hat einen Namen auf -a.
86. Während ein Prüfer läuft, wird das Build nicht getauscht. Korrekturen werden erst nach seinem Bericht committet.

2026-12-01, aus #533 (erste Version):

87. Nach quaerere, parāre, emere oder facere steht in Genitiv-Aufgaben keine Form auf -ae/-ī, weil sie auch Dativ des Vorteils sein kann.
88. Zwei Nomen auf -ae oder auf -ēs nebeneinander ergeben zwei Lesarten. Ein Prädikat im Singular oder ein eindeutiger Akkusativ macht den Satz eindeutig.
89. Der Satz „-ae/-ī kann …“ nennt immer die Deklination dazu.
90. Rückmeldungen nennen Verben in der Form des Wortblocks, nicht im Infinitiv.
91. Kein Übungssatz, in dem der Sinn gegen die Regel der Seite spricht (etwa hic/ille mit Adjektiven, die zum falschen Nomen passen). Der Sinn stützt die Regel oder ist neutral (#530).
92. Bei Zeige- und Nähewörtern steht immer dabei, wer spricht und zu wem (#530).
93. Eine Besonderheit, die nicht für alle Formen gilt, nennt die Ausnahme (hic: huius, huic, nicht -īus/-ī) (#530).
94. Kartennamen und Fachbegriffe bleiben im Stil des ersten Kapitels; ein lateinischer Fachbegriff steht einmal im Text mit Erklärung, nicht im Namen (#533).
95. Keine neuen Bildwörter, wo eine Schwester-App schon eins hat (Kern, Baustein, andocken aus #532); ein Fachwort nur, wenn eine Quelle es belegt (#534).
96. Aufgaben der Selbsteinschätzung müssen ohne Wortblock, Glossen und Textübersetzung ihrer Seite lösbar sein; die Selbsteinschätzung zeigt die Übung allein (#537, Copilot).

## Funde an Tooling und Laufzeit (erfasst in lernapps/tooling#357 und lernapps/app-templates#262; neue Funde dort nachtragen)

- Zuordnung und Reihenfolge melden nur „n von m richtig“ (#528).
- Die Optionen werden nicht gemischt (#540).
- Die Auswahlliste des KI-Tutors ist bei 360 px möglicherweise 373 px breit (#540, noch nicht bestätigt).
- Ein Grund in `lernapps plan skip` wird bei „ Creator:“ abgeschnitten (#528).
- Richtig/falsch zeigt bei Fehlern nur den Hinweis (#540).
- Der Fallback aus llms.txt sollte sagen: Code-Aufgaben erst nach `init` mit `plan add` eintragen. Sonst zählt `lernapps plan` sie nicht (#540).
- Der Check `plan-file` (`changedPlanTasks` in src/cli.ts) vergleicht den Plan wörtlich mit HEAD. Steht der Plan vor `skills --archetype` in HEAD, gilt das Ersetzen von `<archetype>` als „reworded“, und jeder Plan-Commit scheitert. Fix: `changedTasks` sollte `<archetype>` vor dem Vergleich ersetzen (#542). Für #542 hat der Mensch einmal einen Plan-Commit mit `--no-verify` als Ausnahme freigegeben.
- Auswahllisten (language-task choice) sind nur etwa 30 px hoch und alphabetisch sortiert. Eine alte Rückmeldung bleibt stehen, bis erneut „Prüfen“ gedrückt wird (#531).
- „Loslegen“ auf der Startseite überspringt die Wiederholungsseite. Der Link zur Wiederholung zeigt den rohen Pfad „latein/wortarten“. Der Wortblock zeigt das Genus als „(m)“ (#529).
- `language-task` mit `mode: table` kennt keine `mistakes` pro Zelle; das Feedback von `matching` („Lies dazu nach“) nennt keine Stelle (#529).
- Playwright im Projekt (Chromium 1255) passt nicht zum vorinstallierten Browser (1243). Eigene Skripte brauchen `executablePath` (#529).
- Ein Datensatz in `src/data/`, den nur ein Generator-Skript liest, bricht den Build (`explainer-unused-data`). Die Skills sollten sagen: Daten für eigene Skripte gehören außerhalb von `src/` (#542).
- Skripte in TypeScript brauchen `@types/node`, das im Template fehlt (#542).
- Die Selbsteinschätzung einer App mit einem Kapitel liegt nur unter `/einschaetzung/`; der Pfad `/<kapitel>/einschaetzung/?via=tutor` aus dem Skill ist leer (#542).
- `language-task` `mode: table` zeigt nach einer falschen Antwort die Lösung roh in Klammern („[possum]: nicht richtig“), bei vorgegebenen Zeilen deren Wert (#531).
- Der Knopf „Lösung“ steht in Übungen über der Rückmeldung, bei Fragen darunter (#531).
- Die letzte Seite hat weder „Weiter“ noch „Zurück zum Start“ (#531).
- Ein falsch formatierter `mistakes`-Eintrag bei `language-task` choice wird vom Build nicht als „greift nie“ gemeldet (#531).
- Der Button „Sonderzeichen“ erscheint auch bei `accents: ok` (#541).
- Wer vor `init` den Fallback aus llms.txt nutzt, bekommt durch `lernapps skills` die Explainer-Abschnitte doppelt in den Plan. `plan` hakt keine frühere Phase ab (#541).
- Der Auto-Mode blockt `npx --yes @lernapps/tooling init` trotz Erlaubnis in `.claude/settings.json`. Die Freigabe muss in jeder Session einzeln geschehen (#528, #540, #541).

## Katalog

- Inkremente: Stufe 7-8 (Lernjahr 3) ergibt `grades: [6, 7, 8, 9]`, Stufe 9-10 (Lernjahr 4) ergänzt Klasse 10. Der Eintrag bekommt den neuen `commit` und eine erweiterte `summary`.
- Jedes Inkrement führt als ersten Slice `lernapps update` aus (vom Menschen am 30.11. freigegeben) und prüft, dass die veröffentlichten Kapitel in der Vorschau unverändert laufen.
- Ab tooling 0.21.0 gilt die Regel `recap-no-setting`: Eine Wiederholungsseite am Kapitelanfang hat weder Setting noch Figuren noch Bild, weil „Loslegen“ sie überspringt. Bei jedem Update die Wiederholungsseiten daraufhin prüfen.
- Inkremente laufen auf `increment/<stufe>` ab `origin/main` mit `lernapps plan new` und eigenem PR.

- `grades` folgt dem Lernjahr: Latein als 2. Fremdsprache beginnt in Bayern in Klasse 6, in Hessen und NRW in Klasse 7. Stufe 5-6 (Lernjahr 1–2) wird so zu `[6, 7, 8]`.

## Fragen zur Karte (eingereicht in lernapps/apps#679, 30.11.2026)

- `vokabeln-lernen` nennt Genitiv, Genus und Stammformen als Lernangaben, hat aber keine `requires` aus der Formenlehre.
- Passiv (`passiv-praesensstamm`, `passiv-perfektstamm`) und Konjunktiv stehen in 9-10, `ablativus-absolutus` aber in 7-8. Der Ablativus absolutus mit PPP setzt passivische Bedeutung voraus.

## Entscheidungen des Menschen

- Entschieden (Mensch, 01.12.2026): Alle Apps bleiben bei der Schulregel „v wie (deutsches) w“. Nur #528 (Seite Aussprache) nennt in einem Satz die vermutlich antike Aussprache wie englisches w (eigener PR `fix/aussprache-v`).
