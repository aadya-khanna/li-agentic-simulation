# Run 094: `scheduled/minimal/cron-20261130-0742`

**Status:** Automated cron run

## Config

| Field | Value |
|-------|-------|
| Date | 2026-11-30 |
| Condition | `minimal` |
| Seed | 2026113007 |
| Days | 7 |
| Mode | live |
| Model | `gemini/gemini-flash-lite-latest` |
| Log dir | `logs/experiments/scheduled/minimal/cron-20261130-0742` |

## Headline arc

- **Day 1:** Baseline couples establish initial pairings: agent-1/agent-2, agent-3/agent-4, and agent-5/agent-6.
- **Day 3:** Bombshell agent-7 enters and steals agent-1; agent-4 recovers by stealing agent-6 from agent-5, leaving agent-2 dumped.
- **Day 5:** Bombshell agent-8 enters and steals agent-3; agent-5 steals agent-1, leaving agent-7 dumped.
- **Day 6:** Islanders vote to save agent-1, resulting in agent-8's elimination.
- **Day 7:** Recombined late-game partners agent-4 and agent-6 win the season and £50,000.

## Insights

- **Top-talk pair replication:** Replicates the Run 092 pattern where the top-talking pair by volume (agent-4 and agent-6, with 9 interactions) captures the season victory following early disruption.
- **Zero whisper rate persistence:** Maintains the strict minimal condition pattern of a 0.0% whisper rate across 568 events, forcing all tactical interactions into public transcripts.
- **Consistent turn-taking drag:** Flash-Lite model logs 116 pass events (20.42% pass rate), confirming systemic execution friction across consecutive cron iterations.
- **Topological invariant lockdown:** Contact reciprocity remains locked at 1.0 despite high partner turnover and structural interventions, pointing to fixed environment-driven topology.

## Limits

- Single-run observation ($n=1$) under a fixed random seed prevents broad behavioral generalization.
- Complete absence of private whisper transcripts restricts communication analysis exclusively to public channels.
- Progression relies on rigid, hard-coded milestone schedules rather than endogenous pacing.

## Next from this run

- [ ] Execute multi-seed batches under the minimal condition to measure statistical distributions of top-talk pair winners versus baseline survivors.
- [ ] Analyze the prompt or turn-taking engine mechanics driving the invariant 1.0 contact reciprocity score.
- [ ] Examine linguistic coordination markers in public transcripts leading up to the Day-6 safe islander vote for agent-1.

## Artifacts

```bash
python viewer/app.py --run-dir experiments/scheduled/minimal/cron-20261130-0742
python scripts/brief_log.py --print
```
