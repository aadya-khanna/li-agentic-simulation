# Run 104: `scheduled/minimal/cron-20261209-1052`

**Status:** Automated cron run

## Config

| Field | Value |
|-------|-------|
| Date | 2026-12-09 |
| Condition | `minimal` |
| Seed | 2026120910 |
| Days | 7 |
| Mode | live |
| Model | `gemini/gemini-flash-lite-latest` |
| Log dir | `logs/experiments/scheduled/minimal/cron-20261209-1052` |

## Headline arc

- **Day 1:** Initial coupling establishes three primary pairs: agent-1/agent-2, agent-3/agent-4, and agent-5/agent-6.
- **Day 3:** Bombshell agent-7 enters, steals agent-2 from agent-1; agent-1 pivots to couple with agent-3, leaving agent-4 dumped.
- **Day 5:** Bombshell agent-8 enters, steals agent-2 from agent-7, leaving agent-7 dumped.
- **Day 6:** Islanders vote to save agent-6, resulting in the elimination of bombshell agent-8.
- **Day 7:** Dynamically formed pair agent-1 and agent-3 win the season and £50,000, matching top talk volume.

## Insights

- **Persistent Zero-Whisper Behavior:** The whisper rate remained entirely flat at 0.0% (0 whispers across 552 events), indicating that minimal configuration agents rely strictly on public dialogue channels.
- **High Pass-Rate Friction:** The run logged 119 pass events (21.56% pass rate), signaling ongoing text-generation latency under minimal parameter constraints.
- **Dynamic Re-Pairing Success:** Unlike prior runs where initial pairings won, a mid-run reshuffled couple (agent-1/agent-3) captured the top talk volume and secured the season win.
- **Structural Layout Invariant:** Contact reciprocity remained fixed at 1.0 despite multiple bombshell interventions and partner swaps, pointing to rigid environmental constraints.

## Limits

- Single-seed observation ($n=1$) prevents broad generalization regarding whether reshuffled dyads outperform original Day-1 pairs.
- Absence of private communication channels eliminates tracking of covert alliances.
- Progression depends on hard-coded host schedules rather than spontaneous social pressures.

## Next from this run

- [ ] Test multi-seed stability under the minimal configuration to verify if mid-run reshuffled pairs correlate with top-talk victory.
- [ ] Inspect prompt engine parameters to diagnose why whisper channels remain completely unutilized.
- [ ] Compare linguistic markers across winning and dumped pairs to identify text-level survival predictors.

## Artifacts

```bash
python viewer/app.py --run-dir experiments/scheduled/minimal/cron-20261209-1052
python scripts/brief_log.py --print
```
