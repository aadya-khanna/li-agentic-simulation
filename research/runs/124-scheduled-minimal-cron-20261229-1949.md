# Run 124: `scheduled/minimal/cron-20261229-1949`

**Status:** Automated cron run

## Config

| Field | Value |
|-------|-------|
| Date | 2026-12-29 |
| Condition | `minimal` |
| Seed | 2026122919 |
| Days | 7 |
| Mode | live |
| Model | `gemini/gemini-flash-lite-latest` |
| Log dir | `logs/experiments/scheduled/minimal/cron-20261229-1949` |

## Headline arc

- **Day 1:** Initial pairings establish three primary couples: agent-1/agent-2, agent-3/agent-6, and agent-4/agent-5.
- **Day 3:** Bombshell agent-7 enters and steals agent-1; agent-2 scrambles to steal agent-4, leaving agent-5 dumped. agent-3/agent-6 maintain their partnership.
- **Day 5:** Bombshell agent-8 enters and steals agent-7, leaving agent-1 dumped. agent-3/agent-6 and agent-2/agent-4 hold steady.
- **Day 6:** Safe islanders vote to eliminate bombshell agent-8 over agent-7.
- **Day 7:** Stable Day-1 couple agent-3 and agent-6 win the season and £50,000.

## Insights

- **Persistent Couple Longevity:** The winning pair (agent-3/agent-6) maintained an unbroken connection from Day 1 to Day 7, identical to the pattern observed in run 122.
- **Rigid Environment Topology:** Contact reciprocity remains artificially pinned at 1.0, confirming structural environment rules rather than organic social symmetry.
- **Complete Lack of Clandestine Channels:** Zero whisper events (0.0% rate) indicate absolute model dependency on public broadcasts, bypassing backchannel negotiations.
- **High Execution Friction:** A pass rate of 22.12% (123 pass events) highlights ongoing runtime latency and token-budget limits under flash-lite parameters.

## Limits

- Single-seed observation ($n=1$ for this specific seed) limits broader causal generalizations regarding winning couple trajectories.
- Zero whisper logs preclude any analysis of hidden alliances or tactical conspiracy.
- Simulation flow remains entirely externally driven by host triggers rather than endogenous bottom-up pressure.

## Next from this run

- [ ] Test multi-seed stability under minimal configurations to verify if Day-1 stable couples consistently outlast bombshell disruptions.
- [ ] Inspect prompt mechanics to understand why whisper channels remain completely unutilized across distinct cron runs.
- [ ] Compare linguistic indicators between winning couples and dumped single agents to find textual predictors of survival.

## Artifacts

```bash
python viewer/app.py --run-dir experiments/scheduled/minimal/cron-20261229-1949
python scripts/brief_log.py --print
```
