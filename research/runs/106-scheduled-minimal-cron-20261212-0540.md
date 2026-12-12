# Run 106: `scheduled/minimal/cron-20261212-0540`

**Status:** Automated cron run

## Config

| Field | Value |
|-------|-------|
| Date | 2026-12-12 |
| Condition | `minimal` |
| Seed | 2026121205 |
| Days | 7 |
| Mode | live |
| Model | `gemini/gemini-flash-lite-latest` |
| Log dir | `logs/experiments/scheduled/minimal/cron-20261212-0540` |

## Headline arc

- **Day 1:** Initial coupling establishes baseline pairs: agent-1/agent-4, agent-2/agent-5, and agent-3/agent-6.
- **Day 3:** Bombshell agent-7 enters and steals agent-3 from agent-6, leaving agent-6 dumped.
- **Day 5:** Bombshell agent-8 enters and steals agent-2 from agent-5; displaced agent-5 steals agent-3, dumping agent-7.
- **Day 6:** Islanders vote to save agent-4 over bombshell agent-8, eliminating agent-8.
- **Day 7:** Original Day-1 pair agent-1 and agent-4 survive all structural interventions to win the season, backed by top talk volume (14 interactions).

## Insights

- **Day-1 Persistence Divergence:** Unlike previous runs where reshuffled pairs won, this seed demonstrates that original Day-1 pairings (agent-1/agent-4) can successfully defend their coupling through multiple bombshell interventions.
- **Persistent Zero-Whisper Baseline:** Whisper rate remained entirely flat at 0.0% (0 whispers across 584 events), confirming that minimal configuration agents ignore private communication channels.
- **Generation Friction:** The run logged 89 pass events (15.24% pass rate), highlighting ongoing text-generation latency under minimal parameter constraints.
- **Structural Invariant Reciprocity:** Contact reciprocity remained fixed at 1.0 despite multiple partner switches and dumps, pointing to rigid environmental layout constraints.

## Limits

- Single-seed observation ($n=1$) prevents broad generalization regarding the survivability advantage of original Day-1 pairs versus dynamic reshuffles.
- Absence of private communication channels eliminates visibility into covert strategic planning.
- Progression remains tightly governed by hard-coded host schedules rather than autonomous social pressures.

## Next from this run

- [ ] Test multi-seed stability under the minimal configuration to verify the baseline survival rate of Day-1 couples.
- [ ] Inspect prompt generation parameters to diagnose why whisper channels remain completely unutilized across multiple runs.
- [ ] Compare linguistic markers across winning and dumped pairs to isolate text-level survival indicators.

## Artifacts

```bash
python viewer/app.py --run-dir experiments/scheduled/minimal/cron-20261212-0540
python scripts/brief_log.py --print
```
