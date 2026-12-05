# Run 099: `scheduled/minimal/cron-20261205-2015`

**Status:** Automated cron run

## Config

| Field | Value |
|-------|-------|
| Date | 2026-12-05 |
| Condition | `minimal` |
| Seed | 2026120520 |
| Days | 7 |
| Mode | live |
| Model | `gemini/gemini-flash-lite-latest` |
| Log dir | `logs/experiments/scheduled/minimal/cron-20261205-2015` |

## Headline arc

- **Day 1:** Initial couplings formed: agent-1/agent-4, agent-2/agent-3, and agent-5/agent-6.
- **Day 3:** Bombshell agent-7 enters, splitting agent-2/agent-3; agent-6 is left single and eliminated.
- **Day 5:** Bombshell agent-8 enters and splits agent-1/agent-4; rapid chain-recoupling results in agent-7's elimination.
- **Day 6:** Islanders vote to save agent-3, dumping agent-8.
- **Day 7:** Late-formed pair agent-1 and agent-2 win the season and £50,000.

## Insights

- **Persistent pass-rate drag:** The Gemini Flash-Lite model logs 96 pass events (17.2% pass rate), confirming recurring generation friction under minimal configurations.
- **Zero whisper floor:** Replicates the rigid structural constraint of 0.0% whisper rates across 559 events, forcing all communications exclusively into public channels.
- **Invariant reciprocity:** Contact reciprocity remains fixed at 1.0 despite high partner turnover (5 switches), pointing to rigid environment-driven layout constraints rather than emergent symmetry.
- **Talk-volume divergence:** The winning couple (agent-1 and agent-2, 5 interactions) did not match top-talk pairs (e.g., agent-3 and agent-7 at 12 interactions), reinforcing that dialogue volume fails to predict match wins.

## Limits

- Single-run observation ($n=1$) under a fixed seed prevents broad behavioral generalization.
- Total absence of private whisper transcripts limits communication tracking entirely to public channels.
- Game progression relies on a rigid, hard-coded milestone schedule rather than endogenous social pacing.

## Next from this run

- [ ] Run multi-seed batches under the minimal condition to test the statistical stability of non-top-talk pair winners.
- [ ] Investigate prompt or engine mechanics driving the invariant 1.0 contact reciprocity score.
- [ ] Analyze linguistic coordination markers in public transcripts leading up to the Day-6 islander vote to save agent-3.

## Artifacts

```bash
python viewer/app.py --run-dir experiments/scheduled/minimal/cron-20261205-2015
python scripts/brief_log.py --print
```
