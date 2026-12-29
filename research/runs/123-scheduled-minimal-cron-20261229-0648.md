# Run 123: `scheduled/minimal/cron-20261229-0648`

**Status:** Automated cron run

## Config

| Field | Value |
|-------|-------|
| Date | 2026-12-29 |
| Condition | `minimal` |
| Seed | 2026122906 |
| Days | 7 |
| Mode | live |
| Model | `gemini/gemini-flash-lite-latest` |
| Log dir | `logs/experiments/scheduled/minimal/cron-20261229-0648` |

## Headline arc

- **Day 1:** Initial pairings establish three couples, including Day-1 partnership gemini-agent3/gemini-agent6.
- **Day 3:** Bombshell gemini-agent7 enters and steals gemini-agent5, leaving gemini-agent2 dumped; gemini-agent3/gemini-agent6 hold steady.
- **Day 5:** Bombshell gemini-agent8 enters and steals gemini-agent5, leaving gemini-agent7 dumped; gemini-agent3/gemini-agent6 maintain their original pairing.
- **Day 6:** Safe islanders vote to eliminate bombshell gemini-agent8 over gemini-agent6.
- **Day 7:** Stable original partners gemini-agent3 and gemini-agent6 win the season and £50,000.

## Insights

- **Bombshell Magnetism:** Agent-5 became a focal point for successive bombshells (agent-7 on Day 3, agent-8 on Day 5), absorbing repeated partner shifts while the winning couple remained static.
- **Complete Absence of Backchannels:** Zero whisper events (0.0% rate) confirm total reliance on public broadcast dialogue, ignoring clandestine tactical maneuvers.
- **Hard-Coded Contact Topology:** Contact reciprocity remains fixed at 1.0, highlighting environmental constraints rather than organic behavioral symmetry.
- **High Pass Rate Overhead:** A 19.68% pass rate (110 pass events) underscores persistent execution friction and token-budget limits under flash-lite parameters.

## Limits

- Single-seed observation ($n=1$) prevents broad causal claims about bombshell targeting behavior or winning couple trajectories.
- Zero whisper logs restrict any evaluation of hidden alliances or tactical conspiracy.
- Simulation flow remains entirely externally driven by host triggers rather than endogenous bottom-up pressure.

## Next from this run

- [ ] Test multi-seed stability under minimal configurations to see if agent-5 consistently acts as a bombshell magnet.
- [ ] Investigate system prompts to determine why whisper channels remain completely unutilized.
- [ ] Compare linguistic features between winning partnerships and dumped single agents to identify text-based predictors of survival.

## Artifacts

```bash
python viewer/app.py --run-dir experiments/scheduled/minimal/cron-20261229-0648
python scripts/brief_log.py --print
```
