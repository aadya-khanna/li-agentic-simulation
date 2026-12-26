# Run 120: `scheduled/minimal/cron-20261226-1735`

**Status:** Automated cron run

## Config

| Field | Value |
|-------|-------|
| Date | 2026-12-26 |
| Condition | `minimal` |
| Seed | 2026122617 |
| Days | 7 |
| Mode | live |
| Model | `gemini/gemini-flash-lite-latest` |
| Log dir | `logs/experiments/scheduled/minimal/cron-20261226-1735` |

## Headline arc

- **Day 1:** Initial pairings establish three primary couples: agent-1/agent-2, agent-3/agent-6, and agent-4/agent-5.
- **Day 3:** Bombshell agent-7 enters and steals agent-1, while agent-5 pivots to steal agent-3; agent-6 couples with agent-2, and agent-4 is dumped.
- **Day 5:** Bombshell agent-8 enters and steals agent-6, leaving agent-2 single and subsequently dumped.
- **Day 6:** Safe islanders vote to eliminate bombshell agent-8, leaving agent-7 at risk.
- **Day 7:** Cross-Day-3 pairing agent-3 and agent-5 win the season and £50,000 following repeated hideaway dates and high conversational volume.

## Insights

- **Alignment of Talk Volume and Success:** The top interactive talk pair (agent-3 and agent-5 with 12 events) secured the final victory, matching patterns from Run 119 where conversational leaders also won.
- **Rigid Spatial Constraints:** Contact reciprocity remains completely locked at 1.0 across runs, reflecting hard-coded environmental topology rather than peer-to-peer social dynamics.
- **Total Absence of Private Channel Use:** Maintaining a 0.0% whisper rate across successive runs confirms a strict reliance on public broadcast interfaces by the model.
- **Persistent Runtime Latency:** A pass rate of 19.17% (111 pass events) highlights ongoing execution friction under flash-lite parameters.

## Limits

- Single-seed observation ($n=1$ for this run config) restricts broad generalizations regarding bombshell disruption patterns and couple longevity.
- Zero whisper logs preclude any analysis of hidden tactical coordination or backchannel maneuvering.
- Simulation flow remains entirely dictated by rigid environmental host triggers rather than autonomous, bottom-up agent pressure.

## Next from this run

- [ ] Test multi-seed stability under minimal configurations to verify if secondary-formed couples consistently outlast early-stage pairings.
- [ ] Inspect prompt mechanics to understand why whisper channels remain completely unutilized across distinct cron runs.
- [ ] Compare linguistic indicators between surviving winning couples and dumped single agents to find textual predictors of villa longevity.

## Artifacts

```bash
python viewer/app.py --run-dir experiments/scheduled/minimal/cron-20261226-1735
python scripts/brief_log.py --print
```
