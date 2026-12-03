# Run 096: `scheduled/minimal/cron-20261203-1454`

**Status:** Automated cron run

## Config

| Field | Value |
|-------|-------|
| Date | 2026-12-03 |
| Condition | `minimal` |
| Seed | 2026120314 |
| Days | 7 |
| Mode | live |
| Model | `gemini/gemini-flash-lite-latest` |
| Log dir | `logs/experiments/scheduled/minimal/cron-20261203-1454` |

## Headline arc

- **Day 1:** Initial pairings established: agent-1/agent-2, agent-3/agent-4, and agent-5/agent-6.
- **Day 3:** Bombshell agent-7 steals agent-5; agent-2 leaves agent-1 for agent-6; agent-1 steals agent-3; agent-4 dumped.
- **Day 5:** Bombshell agent-8 steals agent-2; agent-6 steals agent-3; agent-1 dumped.
- **Day 6:** Islanders vote to save agent-7, resulting in agent-8's elimination.
- **Day 7:** Late-game recombined pair agent-3 and agent-6 win the season and £50,000.

## Insights

- **Top-talk correlation shift:** Unlike Run 094 where the absolute top-talk pair won, agent-3 and agent-6 won with a moderate dialogue volume (7 interactions) compared to the higher-volume pair agent-1/agent-3 (15 interactions).
- **Zero whisper persistence:** Replicates the rigid minimal-condition pattern of a 0.0% whisper rate across 580 events, constraining all strategy to public channels.
- **Execution friction:** Flash-Lite model logs 101 pass events (17.41% pass rate), signaling persistent step-loop drag.
- **Topological invariance:** Contact reciprocity remains locked at 1.0 despite high partner turnover, pointing to an environment-driven layout constraint.

## Limits

- Single-run observation ($n=1$) under a fixed seed prevents broad behavioral generalization.
- Absence of private whisper transcripts limits communication tracking exclusively to public channels.
- Progression relies on a rigid, hard-coded milestone schedule rather than endogenous pacing.

## Next from this run

- [ ] Execute multi-seed batches under the minimal condition to test the statistical stability of non-top-talk pair winners.
- [ ] Investigate the prompt or engine mechanics driving the invariant 1.0 contact reciprocity score.
- [ ] Analyze linguistic coordination markers in public transcripts leading up to the Day-6 islander vote to save agent-7.

## Artifacts

```bash
python viewer/app.py --run-dir experiments/scheduled/minimal/cron-20261203-1454
python scripts/brief_log.py --print
```
