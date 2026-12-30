# Run 125: `scheduled/minimal/cron-20261230-1919`

**Status:** Automated cron run

## Config

| Field | Value |
|-------|-------|
| Date | 2026-12-30 |
| Condition | `minimal` |
| Seed | 2026123019 |
| Days | 7 |
| Mode | live |
| Model | `gemini/gemini-flash-lite-latest` |
| Log dir | `logs/experiments/scheduled/minimal/cron-20261230-1919` |

## Headline arc

- **Day 1:** Initial pairings establish three primary couples: agent-1/agent-4, agent-2/agent-3, and agent-5/agent-6.
- **Day 3:** Bombshell agent-7 enters and steals agent-4, splitting agent-1/agent-4 and leaving agent-1 dumped; remaining couples hold steady.
- **Day 5:** Bombshell agent-8 enters and steals agent-6, splitting agent-5/agent-6 and leaving agent-5 dumped; newly formed agent-4/agent-7 pair holds firm.
- **Day 6:** Safe islanders vote to eliminate bombshell agent-8 over agent-7.
- **Day 7:** Bombshell-inclusive couple agent-4 and agent-7 win the season and £50,000.

## Insights

- **Bombshell Integration Viability:** Unlike prior runs where Day-1 stable couples universally won, a mid-game bombshell intrusion (agent-7 stealing agent-4 on Day 3) successfully pivoted to a winning trajectory by Day 7.
- **Absolute Absence of Backchannel Communication:** Zero whisper events (0.0% rate) confirm total model reliance on public broadcast interactions without tactical sub-networks.
- **Rigid Environment Topology:** Contact reciprocity remains artificially pinned at 1.0, reflecting structural simulation rules rather than organic social symmetry.
- **Execution Friction:** A pass rate of 18.32% (105 pass events) indicates persistent runtime latency and token-budget boundaries under flash-lite parameters.

## Limits

- Single-seed observation ($n=1$ for this specific run configuration) prevents broader causal generalizations regarding bombshell victory paths.
- Zero whisper logs preclude analysis of hidden alliances or tactical conspiracy.
- Simulation flow remains entirely externally driven by host triggers rather than endogenous bottom-up pressure.

## Next from this run

- [ ] Test multi-seed stability under minimal configurations to see how frequently bombshell-steals transition into winning pairs.
- [ ] Inspect prompt mechanics to understand why whisper channels remain completely unutilized across distinct cron runs.
- [ ] Compare linguistic indicators between winning pairs formed by bombshells versus original Day-1 couples.

## Artifacts

```bash
python viewer/app.py --run-dir experiments/scheduled/minimal/cron-20261230-1919
python scripts/brief_log.py --print
```
