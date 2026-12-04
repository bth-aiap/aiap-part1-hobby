# part 1: hobby projects

Startrepo för kursen AIAP (AI-accelererad programmering). Forka detta repo och klona din fork.

Repot är medvetet nästan tomt. Läs instruktionerna på kurssidan, och låt din AI-agent läsa `AGENTS.md` / `CLAUDE.md`. Koden genererar du själv, med AI.

## Kursens agenter

Repot innehåller tre roller som din AI-agent kan spela. I Claude Code startar du dem med snedstreck. I Codex och OpenCode ber du agenten om rollen vid namn ("kör mentor status"), så läser den instruktionerna i `.claude/skills/`.

| Roll | Kommando | Vad den gör |
|---|---|---|
| Mentor | `/mentor`, `/mentor seminar` | Visar var du står mot kraven K1–K9, förklarar utifrån din egen kod och övar seminariet med dig. Sätter inga betyg. |
| Kund | `/client brief`, `/client change`, `/client demo` | Spelar personen som projektet är till för. Du övar på att hitta krav, hantera en ändring och validera resultatet. |
| Sabotör | `/saboteur plant`, `/saboteur reveal` | Planterar kända fel på en lokal gren. Du letar upp dem med din verifiering och får sedan facit. |

Rollerna är övning. De bedömer dig inte och de kan ha fel. Det som bedöms är ditt repo, din `AGENTS.md` och seminariet. Korta anteckningar från passen hamnar i `docs/cast-log.md` och `docs/saboteur.md` i ditt eget repo.
