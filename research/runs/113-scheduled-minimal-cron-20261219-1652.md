# Run 113: `scheduled/minimal/cron-20261219-1652`

**Status:** Automated cron run

## Config

| Field | Value |
|-------|-------|
| Date | 2026-12-19 |
| Condition | `minimal` |
| Seed | 2026121916 |
| Days | 7 |
| Mode | live |
| Model | `gemini/gemini-flash-lite-latest` |
| Log dir | `logs/experiments/scheduled/minimal/cron-20261219-1652` |

## Headline arc

- **Day 1:** Initial coupling forms three standard pairs: agent-1/agent-4, agent-2/agent-3, and agent-5/agent-6.
- **Day 3:** Bombshell agent-7 enters and steals agent-2, causing a cascade where agent-3 steals agent-1, resulting in agent-4 being dumped.
- **Day 5:** Bombshell agent-8 enters and steals agent-3, leaving agent-1 isolated and subsequently dumped from the villa.
- **Day 6:** Safe islanders vote unanimously to retain agent-7, eliminating bombshell agent-8.
- **Day 7:** Stable original-reform pair agent-5 and agent-6 avoid disruption and win the season and £50,000 prize.

## Insights

- **Stability Over Volume:** Unlike previous runs where top-talk pairs secured victory, the winning dyad (agent-5/agent-6) ranked only 5th in conversational volume (7 interactions), relying instead on uninterrupted tenure.
- **Persistent Execution Friction:** A pass rate of 20.5% (115 pass events across 561 total events) underscores ongoing behavioral stalling under flash-lite constraints.
- **Zero Whisper Utilization:** The minimal configuration maintains a 0.0% whisper rate (0 whispers), demonstrating complete reliance on public dialogue channels without covert coordination.
- **Rigid Spatial Reciprocity:** Contact reciprocity remains artificially fixed at 1.0, indicating that environment-driven structures continue to dictate interaction symmetry.

## Limits

- Single-seed observation ($n=1$) prevents generalized causal claims regarding early partner stability versus chat volume.
- Absence of whisper channels obscures potential backchannel strategies or hidden alliances.
- Social progression relies strictly on hard-coded host triggers rather than emergent agent-driven pressures.

## Next from this run

- [ ] Test multi-seed stability under the minimal configuration to check if uninterrupted tenure consistently outperforms high-talk volume.
- [ ] Inspect prompt parameters to determine why whisper channels remain entirely unutilized across distinct cron runs.
- [ ] Analyze linguistic markers of stable pairs versus dumped bombshells to identify textual indicators of villa survival.

## Artifacts

```bash
python viewer/app.py --run-dir experiments/scheduled/minimal/cron-20261219-1652
python scripts/brief_log.py --print
```
