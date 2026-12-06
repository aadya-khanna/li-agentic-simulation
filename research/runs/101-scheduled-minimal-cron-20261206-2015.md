# Run 101: `scheduled/minimal/cron-20261206-2015`

**Status:** Automated cron run

## Config

| Field | Value |
|-------|-------|
| Date | 2026-12-06 |
| Condition | `minimal` |
| Seed | 2026120620 |
| Days | 7 |
| Mode | live |
| Model | `gemini/gemini-flash-lite-latest` |
| Log dir | `logs/experiments/scheduled/minimal/cron-20261206-2015` |

## Headline arc

- **Day 1:** Initial baseline couplings establish three pairs: agent-1/agent-2, agent-3/agent-4, and agent-5/agent-6.
- **Day 3:** Bombshell agent-7 enters and steals agent-2 from agent-1, leaving agent-1 dumped.
- **Day 5:** Bombshell agent-8 enters and steals agent-4 from agent-3, leaving agent-3 dumped.
- **Day 6:** Islanders vote to save agent-7, resulting in the elimination of agent-8.
- **Day 7:** Original couple agent-5 and agent-6 (maintaining top-talk status) win the season and £50,000.

## Insights

- **Stable core survival:** Unlike the previous run where winners were late-formed pairs, agent-5 and agent-6 maintained an unbroken partnership from Day 1 through Day 7 and correlated with top talk volume (12 interactions).
- **Pass-rate persistence:** The model logged 111 pass events (19.79% pass rate), signaling ongoing text-generation latency or friction under minimal configuration parameters.
- **Zero-whisper structural lock:** Replicating previous runs, the whisper rate remained exactly 0.0%, forcing all agent communication entirely into public view and eliminating covert alliances.
- **Invariant reciprocity ceiling:** Contact reciprocity remained fixed at 1.0 despite dynamic bombshell intrusions and partner switches, indicating environmental layout constraints dictate symmetry.

## Limits

- Single-seed observation ($n=1$) prevents generalizing whether top-talk alignment with winners is stochastic or structural.
- Complete absence of private communication channels limits interaction tracking to public dialogue.
- Progression relies on a hard-coded event timeline rather than endogenous social pressure.

## Next from this run

- [ ] Test multi-seed stability under the minimal configuration to see if day-one pairs win more frequently when holding top-talk status.
- [ ] Investigate prompt engine configurations to understand why whisper channels remain completely unutilized.
- [ ] Compare linguistic markers between winning and dumped pairs to isolate text-level predictors of survival.

## Artifacts

```bash
python viewer/app.py --run-dir experiments/scheduled/minimal/cron-20261206-2015
python scripts/brief_log.py --print
```
