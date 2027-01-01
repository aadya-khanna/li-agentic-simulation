# Run 127: `scheduled/minimal/cron-20270101-1941`

**Status:** Automated cron run

## Config

| Field | Value |
|-------|-------|
| Date | 2027-01-01 |
| Condition | `minimal` |
| Seed | 2027010119 |
| Days | 7 |
| Mode | live |
| Model | `gemini/gemini-flash-lite-latest` |
| Log dir | `logs/experiments/scheduled/minimal/cron-20270101-1941` |

## Headline arc

- **Day 1:** Initial pairings establish three standard couples: agent-1/agent-2, agent-3/agent-4, and agent-5/agent-6.
- **Day 3:** Bombshell agent-7 enters, steals agent-3, and triggers a cascade leaving agent-2 dumped while displaced agent-4 pairs with agent-1.
- **Day 5:** Bombshell agent-8 enters, steals agent-5, leaving agent-6 dumped while the newly formed agent-1/agent-4 pair holds firm.
- **Day 6:** Safe islanders vote to eliminate bombshell agent-8 over agent-7.
- **Day 7:** Original-turned-reconfigured couple agent-1 and agent-4 win the season and £50,000.

## Insights

- **Day-1 Survival Collapse:** Zero percent of Day-1 initial couples survived intact to the finale, demonstrating high volatility when bombshell intrusions force realignments.
- **Persistent Backchannel Vacuum:** Exactly zero whisper events occurred (0.0% rate), matching prior runs and confirming complete reliance on public broadcast interactions without tactical sub-networks.
- **Structural Reciprocity Artifact:** Contact reciprocity remains pinned at 1.0, reflecting simulation network constraints rather than organic social symmetry.
- **Execution Friction:** A pass rate of 21.74% (120 pass events) points to ongoing latency and token-budget boundaries under flash-lite parameters.

## Limits

- Single-seed observation ($n=1$ for this run configuration) prevents broader causal generalizations regarding couple survival mechanics.
- Zero whisper logs preclude any analysis of hidden alliances or tactical conspiracy.
- Simulation flow remains entirely externally driven by host triggers rather than endogenous bottom-up pressure.

## Next from this run

- [ ] Test multi-seed stability under minimal configurations to check frequency of Day-1 couple extinction.
- [ ] Inspect prompt mechanics to understand why whisper channels remain completely unutilized across distinct cron runs.
- [ ] Compare linguistic indicators between winning pairs formed by mid-game re-pairing versus original Day-1 couples.

## Artifacts

```bash
python viewer/app.py --run-dir experiments/scheduled/minimal/cron-20270101-1941
python scripts/brief_log.py --print
```
