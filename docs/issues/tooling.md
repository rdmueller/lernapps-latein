Titel: Funde aus dem Epic Latein: Plan, init, Skills, Setup

Funde aus der Umsetzung der Latein-Explainer (lernapps/apps#545, sechs Apps in zwei Wellen: lernapps/apps#528, lernapps/apps#540, lernapps/apps#541, lernapps/apps#529, lernapps/apps#531, lernapps/apps#542). Gesammelt vom Orchestrator; die Zahlen in Klammern nennen das Issue der App, in der der Fund auftrat.

## Plan und Hooks

- [ ] **`plan-file` meldet ersetzte `<archetype>`-Platzhalter als „reworded“** (lernapps/apps#542). `changedPlanTasks` in `src/cli.ts` vergleicht die Aufgaben wörtlich mit `HEAD`. Steht der Plan schon vor `lernapps skills --archetype` in einem Commit, ersetzt `applyArchetype` danach `<archetype>` durch den Namen. Jeder folgende Plan-Commit scheitert dann mit „task … was reworded or removed“, und `--no-verify` ist verboten. Vorschlag: `changedTasks` ersetzt `<archetype>` im alten Text durch das Archetyp-Feld des neuen Plans, bevor es vergleicht. Bisher half nur ein Plan-Commit außerhalb der Hooks; nach dem ersten Merge geht es wieder.
- [ ] **Grund in `lernapps plan skip` wird bei „ Creator:“ abgeschnitten** (lernapps/apps#528). Danach meldet der Pre-Commit-Check `plan-file`.
- [ ] **`plan skip` lehnt Checkpoints ab** (lernapps/apps#531). Der Checkpoint „list“, wenn ein anderer den Listing-PR stellt, geht nur mit `plan done --answer`. Das ist vertretbar, sollte aber in AGENTS.md oder im Plan stehen.
- [ ] **Plan auf `main` „committen und pushen“** (Commit-Phase) widerspricht dem Branch-Schutz und der Regel „push only the branch the plan names“. Sessions haben den Plan über einen eigenen kleinen PR nach `main` gebracht. Vorschlag: Die Aufgabe nennt den PR-Weg.

## init und Fallback

- [ ] **`npx --yes @lernapps/tooling init` lehnt der Auto-Mode von Claude Code ab** („Undermining Oversight“), auch wenn `.claude/settings.json` den Befehl erlaubt (lernapps/apps#528, lernapps/apps#540, lernapps/apps#541, lernapps/apps#529, lernapps/apps#542). Abhilfe im Epic: Der Orchestrator führt `init` und `skills --archetype explainer` vor dem Start der Session aus. Vorschlag: im Skill `lernlandkarte-epic` und in `create-repos-*.sh` als Schritt aufnehmen.
- [ ] **Fallback aus llms.txt** (lernapps/apps#540, lernapps/apps#541): Wer vor `init` den Plan von Hand anlegt und Code-Aufgaben einträgt, dem zählt `lernapps plan` sie nicht. `lernapps skills --archetype` setzt außerdem die Explainer-Abschnitte ein zweites Mal ein, und `plan` hakt keine frühere Phase ab. Vorschlag: Der Fallback sagt „keine Code-Aufgaben vor `init`; nach `init` mit `plan add`“.

## Skills und Template

- [ ] **Daten für eigene Generator-Skripte** (lernapps/apps#542): Eine Datei in `src/data/`, die nur ein Skript liest, bricht den Build (`explainer-unused-data`). Die Skills sollten sagen: solche Daten gehören außerhalb von `src/`.
- [ ] **`@types/node` fehlt im Template** (lernapps/apps#542): Skripte in TypeScript scheitern an `vp check` (TS2591).
- [ ] **Datenfeld `de` in `src/data/*.yaml` wird als Sprache gelesen** (lernapps/apps#531). Ein Hinweis in `lernapps-explainer` fehlt.
- [ ] **Pfad der Selbsteinschätzung** (lernapps/apps#542): Bei einer App mit einem Kapitel liegt sie nur unter `/einschaetzung/`; der Pfad `/<kapitel>/einschaetzung/?via=tutor` aus dem Skill ist leer.
- [ ] **Playwright-Version** (lernapps/apps#529): Das Projekt bringt Chromium 1255 mit, die Cloud-Umgebung hat 1243 vorinstalliert. `lernapps screenshots` findet den Browser selbst, eigene Skripte brauchen `executablePath`.
- [ ] **Node-Version** (lernapps/apps#529, lernapps/apps#531): `lernapps check` warnt lokal mit Node 22, die CI nutzt Node 26.
- [ ] **Pages-Prüfung im Skill `lernapps-github`** (lernapps/apps#541, lernapps/apps#542): Die Pages-API ist über den Proxy der Cloud-Sessions gesperrt (403). Der Skill könnte auf die Vorschau als Ersatzprüfung verweisen.
