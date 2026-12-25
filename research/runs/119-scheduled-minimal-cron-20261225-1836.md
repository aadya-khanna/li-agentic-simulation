# Run 119: `scheduled/minimal/cron-20261225-1836`

**Status:** Automated cron run

## Config

| Field | Value |
|-------|-------|
| Date | 2026-12-25 |
| Condition | `minimal` |
| Seed | 2026122518 |
| Days | 7 |
| Mode | live |
| Model | `gemini/gemini-flash-lite-latest` |
| Log dir | `logs/experiments/scheduled/minimal/cron-20261225-1836` |

## Headline arc

- **Day 1:** Initial coupling establishes three primary pairs: agent-1/agent-2, agent-3/agent-6, and agent-4/agent-5.
- **Day 3:** Bombshell agent-7 enters and steals agent-2, leaving agent-1 to pivot and couple with agent-3; agent-6 is dumped.
- **Day 5:** Bombshell agent-8 enters and steals agent-2, leaving agent-7 single and subsequently dumped.
- **Day 6:** Safe islanders vote to eliminate bombshell agent-8, leaving the remaining couples intact.
- **Day 7:** Original survivor dyad agent-4 and agent-5 win the season and £50,000.

## Insights

- **Alignment of Talk Volume and Success:** The top interactive talk pair (agent-4 and agent-5 with 15 events) successfully secured the final victory, aligning conversational output with winning outcomes.
- **Rigid Spatial Constraints:** Contact reciprocity remains artificially locked at 1.0, indicating environmental structural limits rather than emergent peer equity.
- **Total Absence of Private Channel Use:** Maintaining a 0.0% whisper rate across all runs demonstrates that models rely strictly on public broadcast spaces, bypassing covert strategy.
- **Persistent Runtime Latency:** A pass rate of 15.91% (91 pass events) highlights ongoing execution hurdles under flash-lite parameters.

## Limits

- Single-seed observation ($n=1$) prevents broad generalizations about couple survivability and bombshell disruption patterns.
- Zero whisper logs restrict any deep analysis of hidden tactical coordination or backchannel maneuvering.
- Simulation flow is entirely dictated by rigid environmental host triggers rather than autonomous, bottom-up agent pressure.

## Next from this run

- [ ] Test multi-seed stability under minimal configurations to verify if original couples consistently outlast mid-stage bombshell disruptions.
- [ ] Inspect prompt mechanics to understand why whisper channels remain completely unutilized across distinct cron runs.
- [ ] Compare linguistic indicators between surviving original couples and dumped single agents to find textual predictors of villa longevity.

## Artifacts

```bash
python viewer/app.py --run-dir experiments/scheduled/minimal/cron-20261225-1836
python scripts/brief_log.py --print
```
