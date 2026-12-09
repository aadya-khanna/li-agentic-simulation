# Run 103: `scheduled/minimal/cron-20261208-2326`

**Status:** Automated cron run

## Config

| Field | Value |
|-------|-------|
| Date | 2026-12-08 |
| Condition | `minimal` |
| Seed | 2026120823 |
| Days | 7 |
| Mode | live |
| Model | `gemini/gemini-flash-lite-latest` |
| Log dir | `logs/experiments/scheduled/minimal/cron-20261208-2326` |

## Headline arc

- **Day 1:** Initial coupling establishes three pairs: agent-1/agent-2, agent-3/agent-4, and agent-5/agent-6.
- **Day 3:** Bombshell agent-7 enters, steals agent-2 from agent-1, and results in the immediate dumping of agent-1.
- **Day 5:** Bombshell agent-8 enters, steals agent-6 from agent-5, resulting in the immediate dumping of agent-5.
- **Day 6:** Islanders vote to save agent-7, eliminating bombshell agent-8.
- **Day 7:** Original Day-1 pair agent-3 and agent-4 win the season and £50,000, aligning with top talk volume.

## Insights

- **Persistent Zero-Whisper Behavior:** The whisper rate remained completely flat at 0.0% (0 whispers across 587 events), demonstrating that minimal configuration agents rely entirely on public speech channels.
- **Stable Core Advantage:** Unlike earlier runs where late-formed pairs took the win, original Day-1 pair agent-3 and agent-4 maintained an unbroken partnership and secured the top talk volume rank (12 interactions).
- **Pass-Rate Friction:** The system registered 95 pass events (16.18% pass rate), indicating persistent text-generation latency under minimal parameter settings.
- **Invariant Reciprocity Ceiling:** Contact reciprocity remained strictly fixed at 1.0 despite dynamic bombshell intrusions and partner switches, reflecting structural layout constraints.

## Limits

- Single-seed observation ($n=1$) prevents generalizing whether unbroken Day-1 pairings have a deterministic survival advantage over late-formed dyads.
- Complete absence of private communication channels eliminates covert alliance tracking.
- Progression relies on a hard-coded timeline and forced host events rather than emergent social pressures.

## Next from this run

- [ ] Test multi-seed stability under the minimal configuration to see if Day-1 pairs consistently win when holding top-talk status.
- [ ] Investigate prompt engine configurations to understand why whisper channels remain completely unutilized.
- [ ] Compare linguistic markers between winning and dumped pairs to isolate text-level predictors of survival.

## Artifacts

```bash
python viewer/app.py --run-dir experiments/scheduled/minimal/cron-20261208-2326
python scripts/brief_log.py --print
```
