# Run 116: `scheduled/minimal/cron-20261222-1903`

**Status:** Automated cron run

## Config

| Field | Value |
|-------|-------|
| Date | 2026-12-22 |
| Condition | `minimal` |
| Seed | 2026122219 |
| Days | 7 |
| Mode | live |
| Model | `gemini/gemini-flash-lite-latest` |
| Log dir | `logs/experiments/scheduled/minimal/cron-20261222-1903` |

## Headline arc

- **Day 1:** Initial pairings establish three primary couples: agent-1/agent-2, agent-3/agent-4, and agent-5/agent-6.
- **Day 3:** Bombshell agent-7 enters, steals agent-3, and sets off a chain reaction resulting in agent-4 shifting to agent-6 and agent-5 being dumped.
- **Day 5:** Bombshell agent-8 enters, steals agent-7, forcing further restructuring where agent-3 pairs with agent-1 and agent-2 is dumped.
- **Day 6:** Safe islanders vote to save agent-7, leading directly to the elimination of bombshell agent-8.
- **Day 7:** Surviving reform pair agent-4 and agent-6 maintain their middle-phase bond to secure the season win and £50,000 prize.

## Insights

- **Enduring Dyadic Stability via Adaptation:** Winning pair agent-4 and agent-6 demonstrated that surviving intermediate disruption and reforming outside initial Day 1 locks can successfully capture the win.
- **Execution Latency and Stalling:** A pass rate of 21.6% (121 pass events across 560 total events) highlights persistent model constraints and runtime execution hurdles under flash-lite parameters.
- **Complete Absence of Backchannel Tactics:** A 0.0% whisper rate (0 whispers) indicates total reliance on public dialogue interfaces, precluding hidden alliances or tactical conspiracies.
- **Symmetric Environmental Contact:** Contact reciprocity holds rigidly at 1.0, reflecting hard-coded spatial limits rather than organic social equity.

## Limits

- Single-seed observation ($n=1$) prevents broad causal claims regarding winning pair resilience versus intermediate disruption.
- Complete lack of whisper logs restricts analysis of covert strategic coordination.
- Simulation progression remains strictly dictated by environment-driven host triggers rather than autonomous, bottom-up agent pressure.

## Next from this run

- [ ] Test multi-seed stability under minimal configurations to verify if mid-stage reform pairs consistently outperform initial couples.
- [ ] Inspect prompt parameters to determine why whisper channels remain completely unutilized across distinct automated cron runs.
- [ ] Analyze linguistic markers of surviving couples versus dumped agents to identify textual indicators of villa success.

## Artifacts

```bash
python viewer/app.py --run-dir experiments/scheduled/minimal/cron-20261222-1903
python scripts/brief_log.py --print
```
