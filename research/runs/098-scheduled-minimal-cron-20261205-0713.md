# Run 098: `scheduled/minimal/cron-20261205-0713`

**Status:** Automated cron run

## Config

| Field | Value |
|-------|-------|
| Date | 2026-12-05 |
| Condition | `minimal` |
| Seed | 2026120507 |
| Days | 7 |
| Mode | live |
| Model | `gemini/gemini-flash-lite-latest` |
| Log dir | `logs/experiments/scheduled/minimal/cron-20261205-0713` |

## Headline arc

- **Day 1:** Initial couplings lock in: agent-1/agent-2, agent-3/agent-4, agent-5/agent-6.
- **Day 3:** Bombshell agent-7 takes agent-2 from agent-1; agent-4 leaves agent-3 to couple with agent-1, resulting in agent-3's elimination.
- **Day 5:** Bombshell agent-8 steals agent-5 from agent-6, leading to agent-6's elimination.
- **Day 6:** Islanders vote to save agent-7, eliminating agent-8.
- **Day 7:** Late-formed stable pair agent-1 and agent-4 win the season and £50,000.

## Insights

- **Pass-rate penalty persistence:** The Gemini Flash-Lite model logs 114 pass events (20.3% pass rate), highlighting ongoing generation drag and engine-loop friction under minimal conditions.
- **Zero whisper baseline:** Replicates the rigid minimal-condition pattern of a 0.0% whisper rate across 561 events, restricting all agent coordination strictly to public channels.
- **Topological lock:** Contact reciprocity remains fixed at 1.0 despite high partner turnover, pointing to an environment-driven layout constraint rather than emergent social symmetry.
- **Talk-volume divergence:** The winning pair (agent-1 and agent-4, 8 interactions) did not match the absolute highest dialogue volume pair (agent-2 and agent-7, 12 interactions), continuing the trend where top-talk status fails to predict season wins.

## Limits

- Single-run observation ($n=1$) under a fixed seed prevents broad behavioral generalization.
- Absence of private whisper transcripts limits communication tracking exclusively to public channels.
- Progression relies on a rigid, hard-coded milestone schedule rather than endogenous pacing.

## Next from this run

- [ ] Run multi-seed batches under the minimal condition to test the statistical stability of non-top-talk pair winners.
- [ ] Investigate prompt or engine mechanics driving the invariant 1.0 contact reciprocity score.
- [ ] Analyze linguistic coordination markers in public transcripts leading up to the Day-6 islander vote to save agent-7.

## Artifacts

```bash
python viewer/app.py --run-dir experiments/scheduled/minimal/cron-20261205-0713
python scripts/brief_log.py --print
```
