# Run 107: `scheduled/minimal/cron-20261213-0413`

**Status:** Automated cron run

## Config

| Field | Value |
|-------|-------|
| Date | 2026-12-13 |
| Condition | `minimal` |
| Seed | 2026121304 |
| Days | 7 |
| Mode | live |
| Model | `gemini/gemini-flash-lite-latest` |
| Log dir | `logs/experiments/scheduled/minimal/cron-20261213-0413` |

## Headline arc

- **Day 1:** Three baseline couples form: agent-1/agent-2, agent-3/agent-4, and agent-5/agent-6.
- **Day 3:** Bombshell agent-7 enters, steals agent-6, triggering a cascade that dumps agent-3.
- **Day 5:** Bombshell agent-8 enters, steals agent-2, displacing and dumping agent-1.
- **Day 6:** Islanders vote to dump bombshell agent-8 over agent-7.
- **Day 7:** Mid-run formed pair agent-4 and agent-5 win the season, supported by leading talk volume (19 interactions).

## Insights

- **Top-Talk Victory Replication:** Replicates the cross-run pattern where the winning dyad (agent-4/agent-5) captures the highest conversational volume (19 interactions) in the villa.
- **Persistent Zero-Whisper Baseline:** Whisper rate remains flat at 0.0% (0 whispers across 570 events), confirming complete reliance on public channels under the minimal prompt constraint.
- **Generation Latency:** High pass-rate of 19.82% (113 pass events) indicates ongoing text-generation friction under minimal configuration parameters.
- **Topology Invariance:** Contact reciprocity remains fixed at 1.0 despite multiple bombshell insertions, steals, and partner switches, pointing to structural layout constraints.

## Limits

- Single-seed observation ($n=1$) prevents generalized claims about dynamic reshuffled pairs versus original pairings.
- Total absence of whisper channels restricts visibility into covert strategies or backchannel coordination.
- Progression remains strictly dictated by hard-coded host triggers rather than emergent social dynamics.

## Next from this run

- [ ] Test multi-seed stability under the minimal configuration to check if top-talk pairs reliably win after mid-run partner reshuffles.
- [ ] Inspect prompt generation parameters to diagnose why whisper channels remain completely unutilized across seeds.
- [ ] Compare linguistic markers across winning and dumped pairs to isolate text-level survival indicators.

## Artifacts

```bash
python viewer/app.py --run-dir experiments/scheduled/minimal/cron-20261213-0413
python scripts/brief_log.py --print
```
