# Run 111: `scheduled/minimal/cron-20261217-1751`

**Status:** Automated cron run

## Config

| Field | Value |
|-------|-------|
| Date | 2026-12-17 |
| Condition | `minimal` |
| Seed | 2026121717 |
| Days | 7 |
| Mode | live |
| Model | `gemini/gemini-flash-lite-latest` |
| Log dir | `logs/experiments/scheduled/minimal/cron-20261217-1751` |

## Headline arc

- **Day 1:** Three initial couples form cleanly: agent-1/agent-4, agent-2/agent-3, and agent-5/agent-6.
- **Day 3:** Bombshell agent-7 disrupts the house by stealing agent-2, triggering a cascade where agent-4 steals agent-3, leaving agent-1 dumped.
- **Day 5:** Bombshell agent-8 enters and steals agent-7, forcing further realignments that leave agent-6 dumped.
- **Day 6:** Saved islanders vote to retain agent-7, resulting in agent-8's elimination from the villa.
- **Day 7:** Surviving original-reform pair agent-3 and agent-4 win the season and the £50,000 prize.

## Insights

- **Top-Talk Winner Congruence:** Replicates the cross-run trend where the winning dyad (agent-3/agent-4) also secures the top conversational volume rank (10 interactions).
- **Complete Whisper Void:** The whisper rate remains identically 0.0% (0 whispers across 547 events), confirming that the minimal configuration enforces purely public dialogue structures.
- **Execution Friction Persists:** A substantial pass rate of 20.11% (110 pass events) highlights persistent behavioral stalling under flash-lite model constraints.
- **Rigid Network Symmetry:** Contact reciprocity remains fixed at 1.0, indicating that spatial or structural constraints heavily dictate interaction symmetry despite dynamic bombshell intrusions.

## Limits

- Single-seed observation ($n=1$) prevents generalized causal claims regarding early partner fragmentation and subsequent win rates.
- Total absence of whisper channels restricts visibility into covert coordination or backchannel alliances.
- Social progression is strictly governed by hard-coded host triggers rather than emergent agent-driven pressure.

## Next from this run

- [ ] Test multi-seed stability under the minimal configuration to verify if top-talk pairs reliably capture the win following partner reshuffles.
- [ ] Inspect prompt generation parameters to diagnose why whisper channels remain completely unutilized across independent cron executions.
- [ ] Cross-reference linguistic markers of winning dyads against dumped bombshells to isolate textual survival indicators.

## Artifacts

```bash
python viewer/app.py --run-dir experiments/scheduled/minimal/cron-20261217-1751
python scripts/brief_log.py --print
```
