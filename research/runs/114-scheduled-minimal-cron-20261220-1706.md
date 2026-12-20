# Run 114: `scheduled/minimal/cron-20261220-1706`

**Status:** Automated cron run

## Config

| Field | Value |
|-------|-------|
| Date | 2026-12-20 |
| Condition | `minimal` |
| Seed | 2026122017 |
| Days | 7 |
| Mode | live |
| Model | `gemini/gemini-flash-lite-latest` |
| Log dir | `logs/experiments/scheduled/minimal/cron-20261220-1706` |

## Headline arc

- **Day 1:** Initial coupling forms three standard pairs: agent-1/agent-4, agent-2/agent-3, and agent-5/agent-6.
- **Day 3:** Bombshell agent-7 enters and steals agent-2, triggering a cascade that leaves agent-6 dumped.
- **Day 5:** Bombshell agent-8 enters and disrupts couplings, culminating in agent-5 being dumped after further musical chairs.
- **Day 6:** Safe islanders vote to retain agent-7 and eliminate bombshell agent-8.
- **Day 7:** Original reform pair agent-2 and agent-3 reunite and win the season and £50,000 prize.

## Insights

- **Reunion Dynamic:** The winning pair (agent-2/agent-3) successfully reformed after early disruption, demonstrating that final victory does not require uninterrupted initial coupling.
- **Pass Rate Friction:** A pass rate of 19.5% (111 pass events across 568 total events) indicates continuous execution stalling under flash-lite constraints.
- **Zero Whisper Utilization:** The minimal configuration maintains a 0.0% whisper rate (0 whispers), confirming total reliance on public dialogue channels.
- **Rigid Spatial Reciprocity:** Contact reciprocity remains artificially fixed at 1.0, reflecting environment-driven structures dictating interaction symmetry.

## Limits

- Single-seed observation ($n=1$) prevents generalized causal claims regarding partner reunification success.
- Absence of whisper channels obscures potential backchannel strategies or hidden tactical coordination.
- Social progression relies strictly on hard-coded host triggers rather than emergent agent-driven pressures.

## Next from this run

- [ ] Test multi-seed stability under the minimal configuration to check if reform pairs consistently outperform stable single-run dyads.
- [ ] Inspect prompt parameters to determine why whisper channels remain entirely unutilized across distinct cron runs.
- [ ] Analyze linguistic markers of reforming pairs versus dumped agents to identify textual indicators of villa survival.

## Artifacts

```bash
python viewer/app.py --run-dir experiments/scheduled/minimal/cron-20261220-1706
python scripts/brief_log.py --print
```
