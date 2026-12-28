# Run 122: `scheduled/minimal/cron-20261228-2215`

**Status:** Automated cron run

## Config

| Field | Value |
|-------|-------|
| Date | 2026-12-28 |
| Condition | `minimal` |
| Seed | 2026122822 |
| Days | 7 |
| Mode | live |
| Model | `gemini/gemini-flash-lite-latest` |
| Log dir | `logs/experiments/scheduled/minimal/cron-20261228-2215` |

## Headline arc

- **Day 1:** Initial pairings establish three primary couples: agent-1/agent-2, agent-3/agent-6, and agent-4/agent-5.
- **Day 3:** Bombshell agent-7 enters and steals agent-3, leaving agent-6 single and dumped; agent-4/agent-5 and agent-1/agent-2 remain locked.
- **Day 5:** Bombshell agent-8 enters and steals agent-3, leaving agent-7 single and dumped.
- **Day 6:** Safe islanders vote to eliminate bombshell agent-8, leaving agent-1 and agent-2 safe.
- **Day 7:** Day-1 couple agent-4 and agent-5 win the season and £50,000 following consistent spatial proximity and high conversational volume.

## Insights

- **Day-1 Couple Longevity:** The surviving winning couple (agent-4 and agent-5) maintained an unbroken partnership from Day 1 through Day 7, mirroring stable baseline dynamics seen in prior runs.
- **Rigid Spatial Topology:** Contact reciprocity remains locked at 1.0, reflecting hard-coded environment rules rather than organic peer-to-peer relationship reciprocation.
- **Absence of Tactical Whispers:** Zero whisper events (0.0% rate) confirm total model reliance on public broadcast channels, bypassing backchannel maneuvers entirely.
- **Persistent Execution Friction:** A high pass rate of 18.05% (102 pass events) underscores ongoing runtime latency and token-budget constraints under flash-lite parameters.

## Limits

- Single-seed observation ($n=1$ for this run configuration) limits broader causal generalizations regarding bombshell disruption strategies.
- Zero whisper logs preclude analysis of tactical coordination or hidden alliance formation.
- Simulation flow remains strictly dictated by external host triggers rather than endogenous bottom-up agent pressure.

## Next from this run

- [ ] Test multi-seed stability under minimal configurations to verify if Day-1 stable couples consistently outlast bombshell disruptions.
- [ ] Inspect prompt mechanics to understand why whisper channels remain completely unutilized across distinct cron runs.
- [ ] Compare linguistic indicators between winning couples and dumped single agents to find textual predictors of survival.

## Artifacts

```bash
python viewer/app.py --run-dir experiments/scheduled/minimal/cron-20261228-2215
python scripts/brief_log.py --print
```
