Nachtrag für lernapps/tooling#357 (Kommentar):

Neue Funde aus lernapps/apps#530 (Pronomen):

- [ ] **`unanswered` in Übungsbausteinen**: Die Signatur steht weder in README noch in `components.md`. Richtig ist `unanswered(props, lang)`, nicht `(task, props)`. Der Build meldet den Fehler erst zur Laufzeit.
- [ ] **Plan-Aufgabe `lernapps skills --archetype`** bleibt im Plan stehen, auch wenn der Archetyp schon vor dem Start der Session gesetzt wurde. Die Session muss sie überspringen.
- [ ] **Grundwortschatz Latein**: https://lernapps.net/apps/map/latein/grundwortschatz/ liefert 404. Die Skills verweisen auf einen Grundwortschatz der Karte.

Nachtrag für lernapps/app-templates#262 (Kommentar):

Neue Funde aus lernapps/apps#530 (Pronomen):

- [ ] **„Lösung“ bei eigenen Übungsbausteinen** steht neben „Prüfen“ über dem Feedback, bei eingebauten Übungen darunter, mit „Versuche es noch einmal …“. Das ist uneinheitlich.
- [ ] **Die Vorlage `ProzentFeld.vue`** nutzt feste Farben (#fff, #1a1a1a), gegen die eigene Regel „nur `--page-*`“.
- [ ] **Der Link „Issue auf GitHub öffnen“** auf der Startseite zeigt im lokalen Build auf `#` (in der Vorschau nicht geprüft).

Weitere Funde aus lernapps/apps#543 (Spurensuche), für lernapps/tooling#357:

- [ ] **Eigene Skripte in `scripts/*.ts`** prüft `vp check` auf Typen, obwohl `tsconfig` nur `src` einschließt. Sie brauchen `@types/node` und `/// <reference types="node" />`. Das ist nirgends dokumentiert, und `keep-the-preset` verbietet, `tsconfig` zu erweitern.
- [ ] **Die Regel „SVG-Schrift ≥ 24 bei 640 px“** ergibt bei 360 px nur etwa 11–12 px. Für eine gut lesbare Größe auf dem Handy reicht sie nicht.
