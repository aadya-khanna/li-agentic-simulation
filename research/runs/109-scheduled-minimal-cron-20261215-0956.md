# Run 109: `scheduled/minimal/cron-20261215-0956`

**Status:** Automated cron run

## Config

| Field | Value |
|-------|-------|
| Date | 2026-12-15 |
| Condition | `minimal` |
| Seed | 2026121509 |
| Days | 7 |
| Mode | live |
| Model | `gemini/gemini-flash-lite-latest` |
| Log dir | `logs/experiments/scheduled/minimal/cron-20261215-0956` |

## Headline arc

- **Day 1:** Three baseline couples form: agent-1/agent-2, agent-3/agent-4, and agent-5/agent-6.
- **Day 3:** Bombshell agent-7 enters, steals agent-2, triggering cascading swaps that leave agent-6 dumped.
- **Day 5:** Bombshell agent-8 enters, steals agent-3, displacing agent-4 who then steals agent-2, resulting in agent-7's elimination.
- **Day 7:** Mid-run formed pair agent-1 and agent-5 win the season, matching the highest conversational volume rank.

## Insights

- **Top-Talk Convergence:** Replicates the cross-run pattern where the winning dyad (agent-1/agent-5) also captures the top conversational volume rank (8 interactions).
- **Zero-Whisper Constraint Effect:** Whisper rate remains flat at 0.0% (0 whispers across 549 events), verifying that the minimal configuration completely restricts agents to public communication channels.
- **High Generation Friction:** Elevated pass rate of 22.59% (124 pass events) continues to demonstrate LLM execution drag under minimal prompt conditions.
- **Rigid Network Topography:** Contact reciprocity remains fixed at 1.0 despite multiple bombshell insertions and partner swaps, pointing to underlying spatial or structural constraints.

## Limits

- Single-seed observation ($n=1$) prevents generalized causal claims about mid-run reshuffled pairs outlasting original pairings.
- Total absence of whisper channels restricts visibility into covert coordination strategies or private backchannels.
- Social progression is strictly governed by hard-coded host triggers rather than emergent agent-driven pressure.

## Next from this run

- - [ ] Test multi-seed stability under the minimal configuration to verify if top-talk pairs reliably capture the win following partner reshuffles.
- - [ ] Inspect prompt generation parameters to diagnose why whisper channels remain completely unutilized across independent cron executions.
- - [ ] Cross-reference linguistic markers of winning dyads against dumped bombshells to isolate textual survival indicators.

## Artifacts

```bash
python viewer/app.py --run-dir experiments/scheduled/minimal/cron-20261215-0956
python scripts/brief_log.py --print
```
