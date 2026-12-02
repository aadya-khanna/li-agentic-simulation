# Run 095: `scheduled/minimal/cron-20261202-1036`

**Status:** Automated cron run

## Config

| Field | Value |
|-------|-------|
| Date | 2026-12-02 |
| Condition | `minimal` |
| Seed | 2026120210 |
| Days | 7 |
| Mode | live |
| Model | `gemini/gemini-flash-lite-latest` |
| Log dir | `logs/experiments/scheduled/minimal/cron-20261202-1036` |

## Headline arc

- **Day 1:** Initial pairings formed: agent-1/agent-4, agent-2/agent-3, and agent-5/agent-6.
- **Day 3:** Bombshell agent-7 enters, steals agent-5; agent-3 steals agent-1; agent-6 pairs with agent-4; agent-2 dumped.
- **Day 5:** Bombshell agent-8 enters, steals agent-5; agent-7 dumped while agent-1/agent-3 and agent-4/agent-6 remain locked.
- **Day 6:** Islanders vote to save agent-4, resulting in agent-8's elimination.
- **Day 7:** Recombined late-game partners agent-1 and agent-3 win the season and £50,000.

## Insights

- **Non-top-talk winner:** Unlike previous runs where the absolute highest-volume talk pair wins, agent-1 and agent-3 win despite ranking lower in total dialogue volume (7 interactions) compared to agent-4/agent-6 (16 interactions).
- **Zero whisper persistence:** Replicates the strict minimal condition pattern of a 0.0% whisper rate across 578 events, maintaining a completely public communication topology.
- **Turn-taking friction:** Flash-Lite model logs 107 pass events (18.51% pass rate), demonstrating consistent execution drag across the step loop.
- **Topological constraint:** Contact reciprocity remains locked at 1.0 despite high structural turnover, reinforcing that spatial-interaction constraints are environment-driven.

## Limits

- Single-run observation ($n=1$) under a fixed random seed prevents broad behavioral generalization.
- Complete absence of private whisper transcripts restricts communication analysis exclusively to public channels.
- Progression relies on rigid, hard-coded milestone schedules rather than endogenous pacing.

## Next from this run

- [ ] Execute multi-seed batches under the minimal condition to test the statistical stability of non-top-talk pair winners.
- [ ] Investigate the prompt or engine mechanics driving the invariant 1.0 contact reciprocity score.
- [ ] Analyze linguistic coordination markers in public transcripts leading up to the Day-6 islander vote to save agent-4.

## Artifacts

```bash
python viewer/app.py --run-dir experiments/scheduled/minimal/cron-20261202-1036
python scripts/brief_log.py --print
```
