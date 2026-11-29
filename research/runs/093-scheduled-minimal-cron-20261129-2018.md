# Run 093: `scheduled/minimal/cron-20261129-2018`

**Status:** Automated cron run

## Config

| Field | Value |
|-------|-------|
| Date | 2026-11-29 |
| Condition | `minimal` |
| Seed | 2026112920 |
| Days | 7 |
| Mode | live |
| Model | `gemini/gemini-flash-lite-latest` |
| Log dir | `logs/experiments/scheduled/minimal/cron-20261129-2018` |

## Headline arc

- **Day 1:** Baseline couples establish initial pairings: agent-1/agent-4, agent-2/agent-5, and agent-3/agent-6.
- **Day 3:** Bombshell agent-7 enters and steals agent-2, leaving agent-5 dumped; agent-3 and agent-6 remain together from Day 1.
- **Day 5:** Bombshell agent-8 enters and steals agent-4, leaving agent-1 dumped; agent-2 and agent-7 stay coupled.
- **Day 6:** Islanders vote to save agent-7, resulting in agent-8's elimination.
- **Day 7:** Unbroken Day-1 couple agent-3 and agent-6 win the season and £50,000.

## Insights

- **Day-1 resilience re-established:** Unlike runs where late-game bombshell recombinations take the win, an original Day-1 pair (agent-3/agent-6) survived villa disruptions to claim the prize.
- **Absolute whisper absence:** Replicates the strict minimal condition pattern of a 0.0% whisper rate across 582 events, pushing all communication entirely into the public transcript.
- **Persistent turn-taking drag:** The Flash-Lite model logged 104 pass events (17.87% pass rate), underscoring ongoing execution friction in the step loop.
- **Structural spatial invariant:** Contact reciprocity remains locked at 1.0 despite partner switching and bombshell interventions, pointing to environment-driven topology constraints.

## Limits

- Single-run observation ($n=1$) under a fixed random seed prevents broad behavioral generalization.
- Complete absence of private whisper transcripts restricts communication analysis exclusively to public channels.
- Progression relies on rigid, hard-coded milestone schedules rather than endogenous pacing.

## Next from this run

- [ ] Execute multi-seed batches under the minimal condition to test the statistical distribution of Day-1 survivor winners versus bombshell-integrated winners.
- [ ] Investigate the prompt or engine mechanics driving the invariant 1.0 contact reciprocity score.
- [ ] Analyze linguistic coordination markers in public transcripts leading up to the Day-6 safe islander vote for agent-7.

## Artifacts

```bash
python viewer/app.py --run-dir experiments/scheduled/minimal/cron-20261129-2018
python scripts/brief_log.py --print
```
