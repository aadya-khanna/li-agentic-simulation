# Run 117: `scheduled/minimal/cron-20261223-1854`

**Status:** Automated cron run

## Config

| Field | Value |
|-------|-------|
| Date | 2026-12-23 |
| Condition | `minimal` |
| Seed | 2026122318 |
| Days | 7 |
| Mode | live |
| Model | `gemini/gemini-flash-lite-latest` |
| Log dir | `logs/experiments/scheduled/minimal/cron-20261223-1854` |

## Headline arc

- **Day 1:** Initial coupling forms three standard pairs: agent-1/agent-4, agent-2/agent-3, and agent-5/agent-6.
- **Day 3:** Bombshell agent-7 enters, steals agent-6, triggering a cascade where agent-2 leaves agent-3 to couple with agent-5, resulting in agent-3 being dumped.
- **Day 5:** Bombshell agent-8 enters, steals agent-4 from agent-1, leaving agent-1 single and subsequently dumped.
- **Day 6:** Safe islanders vote to eliminate bombshell agent-8, leaving the remaining couples intact.
- **Day 7:** Mid-stage reform pair agent-2 and agent-5 secure the season win and £50,000 prize.

## Insights

- **Emergent Conversational Dominance:** The winning dyad (agent-2 and agent-5) matched the top-ranked talk pair with 11 interaction events, aligning dialogue volume with final success.
- **Persistent Execution Lag:** A 20.65% pass rate (115 pass events across 557 total events) demonstrates ongoing runtime constraints under flash-lite parameters.
- **Total Suppression of Private Channels:** Maintaining a 0.0% whisper rate (0 whispers) highlights a complete reliance on public interface structures for social coordination.
- **Forced Environmental Symmetry:** Contact reciprocity remains artificially pinned at 1.0, reflecting hard-coded spatial constraints rather than autonomous social equity.

## Limits

- Single-seed observation ($n=1$) prevents broad causal assertions regarding mid-stage coupling stability versus initial pairings.
- Total absence of whisper logs restricts analysis of covert tactical alliances.
- Simulation progression is rigidly driven by environment-mandated host triggers rather than unprompted agent-driven pressures.

## Next from this run

- [ ] Test multi-seed replication under minimal configurations to verify if mid-stage reform pairs consistently outperform initial couples.
- [ ] Inspect prompt parameters to determine why whisper channels remain entirely unutilized across distinct automated cron runs.
- [ ] Analyze linguistic markers of surviving couples versus dumped agents to identify textual predictors of villa longevity.

## Artifacts

```bash
python viewer/app.py --run-dir experiments/scheduled/minimal/cron-20261223-1854
python scripts/brief_log.py --print
```
