# Run 115: `scheduled/minimal/cron-20261221-2058`

**Status:** Automated cron run

## Config

| Field | Value |
|-------|-------|
| Date | 2026-12-21 |
| Condition | `minimal` |
| Seed | 2026122120 |
| Days | 7 |
| Mode | live |
| Model | `gemini/gemini-flash-lite-latest` |
| Log dir | `logs/experiments/scheduled/minimal/cron-20261221-2058` |

## Headline arc

- **Day 1:** Initial coupling establishes standard pairs: agent-1/agent-4, agent-2/agent-3, and agent-5/agent-6.
- **Day 3:** Bombshell agent-7 enters, steals agent-4, and triggers cascading partner shifts that result in agent-2 being dumped.
- **Day 5:** Bombshell agent-8 enters, steals agent-1, prompting further musical chairs and culminating in agent-7's elimination.
- **Day 6:** Safe islanders vote to retain agent-1, leading to the dumping of bombshell agent-8.
- **Day 7:** Stable original pairing of agent-3 and agent-6 avoid final disruption to win the season and £50,000 prize.

## Insights

- **Enduring Dyadic Stability:** Winning pair agent-3 and agent-6 secured victory despite intermediate partner swaps, mirroring previous run patterns where perseverance outranked constant top conversational volume.
- **Persistent Execution Bottlenecks:** A pass rate of 17.4% (100 pass events across 573 total events) confirms ongoing system latency and state-stalling under flash-lite constraints.
- **Complete Absence of Covertor Interactivity:** Maintaining a 0.0% whisper rate (0 whispers) indicates total reliance on public text interfaces without tactical backchannels.
- **Environment-Mandated Symmetry:** Contact reciprocity remains artificially fixed at 1.0, reflecting hard-coded spatial parameters rather than emergent social dynamics.

## Limits

- Single-seed observation ($n=1$) prevents generalized causal claims regarding winner resilience versus intermediate disruption.
- Zero whisper utilization limits observations regarding hidden strategic coordination or tactical alliances.
- Progression remains strictly bound to hard-coded host triggers rather than purely organic agent-driven social pressures.

## Next from this run

- - [ ] Test multi-seed stability under minimal configurations to verify if resilient pairs consistently outperform early-stage continuity.
- - [ ] Inspect prompt parameters to determine why whisper channels remain entirely unutilized across distinct automated cron runs.
- - [ ] Analyze linguistic markers of surviving couples versus dumped agents to identify textual predictors of villa longevity.

## Artifacts

```bash
python viewer/app.py --run-dir experiments/scheduled/minimal/cron-20261221-2058
python scripts/brief_log.py --print
```
