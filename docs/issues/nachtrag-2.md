Nachtrag für lernapps/app-templates#262 (Kommentar), gesammelt aus den Inkrementen:

- [ ] **`accents: ok` und Hinweis „Achte auf die Akzente“** (lernapps/apps#531): Die Runtime meldet den Hinweis trotzdem.
- [ ] **„Lösung“ listet alle Varianten** (lernapps/apps#531): Bei kombinierten Antworten wird die Liste lang.
- [ ] **Vokabelkarten (`vocabulary`) mit langen Bedeutungslisten** brechen bei 360 px mit breiten Abständen um (lernapps/apps#528).

Nachtrag für lernapps/tooling#357 (Kommentar):

- [ ] **`lernapps update` ersetzt `.claude/skills/*` durch Symlinks auf `.agents/skills/*`** (lernapps/apps#528, #529, #531). Der Diff wächst dadurch um rund 4 000 Zeilen, inhaltlich ändert sich nichts. Ein Hinweis in der Ausgabe von `update` würde Rückfragen sparen.

Weitere Funde aus lernapps/apps#531 (Inkrement 7-8), für lernapps/app-templates#262:

- [ ] **`mistakes` werden bei `form: { accents: ok }` nicht akzentneutral verglichen**: „rediunt“ trifft den Fehler „redīunt“ nicht, und umgekehrt.
- [ ] **Variantengruppen `(a|b)` lassen sich nicht schachteln.** Übersetzungen mit Varianten der Wortstellung müssen auf `accepted` ausweichen. Die „Lösung“ listet dann alle Kombinationen als lange Liste auf.
- [ ] **Die Rückmeldung bei Tabellen zählt Zeilen statt Lücken** („1 von 3 richtig“ bei 4 Lücken).

Weitere Funde aus lernapps/apps#529 (Inkrement 7-8):

Für lernapps/tooling#357:
- [ ] **`usable-at-360px` schlug nur in der CI an** (377 px), lokal ergab derselbe Build 360 px. Lokaler Check und CI messen unterschiedlich, vermutlich wegen der Schriften.
- [ ] **Importierte Typen für Komponenten-Props** lehnt `vue-component-props-valid` ab; die Typen müssen in der `.vue` doppelt stehen. Das steht nicht in `components.md`.
- [ ] **Eigene Playwright-Skripte**: Bei 1280 px zeigt der Explainer die Abschnitte als Tabs; eine Komponente findet man dann nur über `#<abschnitt>`. Ein Hinweis im Skill `lernapps-learner-check` fehlt.

Weitere Funde aus lernapps/apps#532 (Sätze):

Für lernapps/tooling#357:
- [ ] **Die Tutor-Seite eines Latein-Explainers** nennt Wörter aus der Mathematik („Rechne nichts selbst aus“, „rechnen-anschaulich“).
- [ ] **`lernapps screenshots`** erfasst Vue-Anzeigebausteine nicht als Figuren. Bei 1280 px sind spätere Abschnitte im schrittweisen Modus unsichtbar, Screenshots einzelner Elemente laufen dort in einen Timeout.

Für lernapps/app-templates#262:
- [ ] **`language-task` mode `choice` verlangt `source`.** Ein `cue` wie „rīdēre (lachen)“ wäre der passende Einstieg und würde die Lösung nicht verraten.
- [ ] **Wortstellung bei Übersetzungen ins Deutsche:** Weil sich Variantengruppen nicht schachteln lassen, braucht `to-source` lange `accepted`-Listen. Ein Schalter „Satzglieder dürfen umgestellt werden“ wäre hilfreich.
