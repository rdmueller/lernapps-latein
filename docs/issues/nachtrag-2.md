Nachtrag für lernapps/app-templates#262 (Kommentar), gesammelt aus den Inkrementen:

- [ ] **`accents: ok` und Hinweis „Achte auf die Akzente“** (lernapps/apps#531): Die Runtime meldet den Hinweis trotzdem.
- [ ] **„Lösung“ listet alle Varianten** (lernapps/apps#531): Bei kombinierten Antworten wird die Liste lang.
- [ ] **Vokabelkarten (`vocabulary`) mit langen Bedeutungslisten** brechen bei 360 px mit breiten Abständen um (lernapps/apps#528).

Nachtrag für lernapps/tooling#357 (Kommentar):

- [ ] **`lernapps update` ersetzt `.claude/skills/*` durch Symlinks auf `.agents/skills/*`** (lernapps/apps#528, #529, #531). Der Diff wächst dadurch um rund 4 000 Zeilen, inhaltlich ändert sich nichts. Ein Hinweis in der Ausgabe von `update` würde Rückfragen sparen.
