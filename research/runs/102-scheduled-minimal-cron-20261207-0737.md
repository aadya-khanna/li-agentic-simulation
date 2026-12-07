# Run 102: `scheduled/minimal/cron-20261207-0737`

**Status:** Automated cron run

## Config

| Field | Value |
|-------|-------|
| Date | 2026-12-07 |
| Condition | `minimal` |
| Seed | 2026120707 |
| Days | 7 |
| Mode | live |
| Model | `gemini/gemini-flash-lite-latest` |
| Log dir | `logs/experiments/scheduled/minimal/cron-20261207-0737` |

## Headline arc

- **Day 1:** Initial coupling establishes three primary pairs: agent-1/agent-4, agent-2/agent-5, and agent-3/agent-6.
- **Day 3:** Bombshell agent-7 enters, steals agent-4 from agent-1, and results in the immediate dumping of agent-1.
- **Day 5:** Bombshell agent-8 enters, steals agent-5 from agent-2, resulting in the dumping of agent-2.
- **Day 6:** Islanders vote to save agent-7, eliminating bombshell agent-8.
- **Day 7:** Original Day-1 pair agent-3 and agent-6 win the season and £50,000 despite lower talk volume than active rival pairs.

## Insights

- **Persistent Zero-Whisper Behavior:** The whisper rate remained completely flat at 0.0% (0 whispers across 564 events), showing that minimal configuration agents rely entirely on public speech channels.
- **High Pass-Rate Latency:** The system registered 115 pass events (20.39% pass rate), signaling ongoing text-generation delays or processing friction under minimal parameters.
- **Asymmetric Talk vs. Win Outcome:** The winning pair (agent-3/agent-6) ranked 4th in talk volume, while the highest-talk pairs (agent-4/agent-7 with 10 interactions) did not secure the season win.
- **Forced Symmetry Layout:** Contact reciprocity remained fixed at 1.0 despite dynamic bombshell intrusions and partner switches, indicating rigid environmental constraint layout.

## Limits

- Single-seed observation ($n=1$) prevents generalizing whether stable early pairs or lower-talk dyads have a structural survival advantage.
- Complete absence of private communication channels eliminates covert alliance tracking.
- Progression relies on a hard-coded timeline and forced host events rather than emergent social pressures.

## Next from this run

- [ ] Test multi-seed stability under the minimal configuration to check if Day-1 pairs consistently win despite lower talk ranks.
- [ ] Investigate prompt engine configurations to understand why whisper channels remain entirely unutilized.
- [ ] Compare linguistic markers between winning and dumped pairs to isolate text-level predictors of survival.

## Artifacts

```bash
python viewer/app.py --run-dir experiments/scheduled/minimal/cron-20261207-0737
python scripts/brief_log.py --print
```
