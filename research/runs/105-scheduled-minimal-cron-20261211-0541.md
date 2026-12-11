# Run 105: `scheduled/minimal/cron-20261211-0541`

**Status:** Automated cron run

## Config

| Field | Value |
|-------|-------|
| Date | 2026-12-11 |
| Condition | `minimal` |
| Seed | 2026121105 |
| Days | 7 |
| Mode | live |
| Model | `gemini/gemini-flash-lite-latest` |
| Log dir | `logs/experiments/scheduled/minimal/cron-20261211-0541` |

## Headline arc

- **Day 1:** Initial coupling forms three baseline pairs: agent-1/agent-2, agent-3/agent-4, and agent-5/agent-6.
- **Day 3:** Bombshell agent-7 enters and disrupts the structure, triggering a cascading chain of steals and leaving agent-6 dumped while forming new configurations.
- **Day 5:** Bombshell agent-8 enters and steals agent-1, leading to the elimination of agent-5.
- **Day 6:** Islander vote spares agent-7 and eliminates bombshell agent-8.
- **Day 7:** Mid-run reshuffled pair agent-2 and agent-3 secure the season win, aligning with top talk volume (15 interactions).

## Insights

- **Persistent Zero-Whisper Baseline:** Whisper rate remained completely flat at 0.0% (0 whispers across 545 events), confirming that minimal configuration agents rely entirely on public channels.
- **High Pass-Rate Latency:** The system registered 124 pass events (22.75% pass rate), signaling text-generation friction under minimal constraints.
- **Top Talk Predictor:** The winning couple (agent-2/agent-3) captured the highest talk volume in the villa (15 interactions), replicating the correlation between conversational output and victory.
- **Structural Invariant Reciprocity:** Contact reciprocity remained fixed at 1.0 throughout all bombshell intrusions and partner switches, reflecting rigid environmental topology.

## Limits

- Single-seed observation ($n=1$) prevents broad generalization about whether reshuffled dyads consistently outperform original pairings.
- Total absence of whisper or private communication data limits the visibility of covert strategies.
- Progression remains driven by hard-coded host triggers rather than autonomous social pressures.

## Next from this run

- [ ] Test multi-seed stability under the minimal configuration to verify if top-talk pairs reliably win after mid-run partner reshuffles.
- [ ] Inspect prompt generation parameters to diagnose why whisper channels remain completely unutilized.
- [ ] Compare linguistic markers across winning and dumped pairs to isolate text-level survival indicators.

## Artifacts

```bash
python viewer/app.py --run-dir experiments/scheduled/minimal/cron-20261211-0541
python scripts/brief_log.py --print
```
