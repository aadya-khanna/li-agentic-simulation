# Run 118: `scheduled/minimal/cron-20261224-1835`

**Status:** Automated cron run

## Config

| Field | Value |
|-------|-------|
| Date | 2026-12-24 |
| Condition | `minimal` |
| Seed | 2026122418 |
| Days | 7 |
| Mode | live |
| Model | `gemini/gemini-flash-lite-latest` |
| Log dir | `logs/experiments/scheduled/minimal/cron-20261224-1835` |

## Headline arc

- **Day 1:** Initial pairings establish three stable couples (agent-1/agent-2, agent-3/agent-4, agent-5/agent-6).
- **Day 3:** Bombshell agent-7 enters and couples with agent-2, leaving agent-1 single and subsequently dumped; agent-5 and agent-6 secure the first hideaway date.
- **Day 5:** Bombshell agent-8 enters and steals agent-3, triggering a chain reaction where agent-4 steals agent-7, leaving agent-2 dumped.
- **Day 6:** Safe islanders vote to eliminate bombshell agent-8, preserving the remaining structure.
- **Day 7:** Original pairing agent-5 and agent-6 win the season and £50,000 following repeated hideaway dates and highest conversational volume.

## Insights

- **Unbroken Original Pair Survival:** Unlike prior runs where initial couples dissolved completely, agent-5 and agent-6 maintained their Day 1 pairing through to the Day 7 victory.
- **Strict Public Interface Dependency:** A 0.0% whisper rate (0 whispers) demonstrates total reliance on public channels for dialogue, precluding covert coordination.
- **Persistent Execution Bottlenecks:** A pass rate of 18.92% (109 pass events) underscores ongoing runtime latency under flash-lite parameters.
- **Environment-Driven Symmetry:** Contact reciprocity remains artificially locked at 1.0, reflecting hard-coded spatial constraints rather than emergent social equality.

## Limits

- Single-seed observation ($n=1$) prevents broad generalizations about original couple resilience versus mid-stage restructuring.
- Total lack of private whisper logs limits insight into covert tactical alliances.
- Simulation flow is rigidly directed by environmental host schedules rather than spontaneous bottom-up agent pressure.

## Next from this run

- [ ] Test multi-seed stability under minimal configurations to verify if original couples can regularly outlast mid-stage bombshell disruptions.
- [ ] Inspect prompt mechanics to understand why whisper channels remain entirely unutilized across distinct cron runs.
- [ ] Compare linguistic indicators between surviving original couples and dumped single agents to find textual predictors of villa longevity.

## Artifacts

```bash
python viewer/app.py --run-dir experiments/scheduled/minimal/cron-20261224-1835
python scripts/brief_log.py --print
```
