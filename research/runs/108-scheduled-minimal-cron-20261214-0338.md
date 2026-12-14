# Run 108: `scheduled/minimal/cron-20261214-0338`

**Status:** Automated cron run

## Config

| Field | Value |
|-------|-------|
| Date | 2026-12-14 |
| Condition | `minimal` |
| Seed | 2026121403 |
| Days | 7 |
| Mode | live |
| Model | `gemini/gemini-flash-lite-latest` |
| Log dir | `logs/experiments/scheduled/minimal/cron-20261214-0338` |

## Headline arc

- **Day 1:** Initial coupling establishes baseline pairs: agent-1/agent-4, agent-2/agent-5, and agent-3/agent-6.
- **Day 3:** Bombshell agent-7 enters and steals agent-4, destabilizing the villa and dumping agent-5.
- **Day 5:** Bombshell agent-8 enters and steals agent-4 from agent-7, resulting in agent-7's elimination.
- **Day 6:** Safe islanders vote to eliminate bombshell agent-8, leaving original pair agent-3/agent-6 untouched.
- **Day 7:** Original Day-1 pair agent-3 and agent-6 win the season despite not matching the top conversational volume rank.

## Insights

- **Top-Talk Disjunction:** Unlike prior runs where the highest conversational volume pair won, the winning dyad (agent-3/agent-6) ranked lower in talk volume (talk winner contact rank: 7), showing success can decouple from sheer message frequency.
- **Zero-Whisper Persistence:** The whisper rate remains completely flat at 0.0% (0 whispers across 589 events), confirming that the minimal prompt condition entirely suppresses covert or private channels.
- **Generation Friction:** High text-generation overhead persists with 94 pass events (15.96% pass rate), highlighting LLM execution drag under minimal constraints.
- **Structural Reciprocity Lock:** Contact reciprocity remains artificially rigid at 1.0 despite multiple dynamic interventions, pointing to underlying spatial or network layout constraints.

## Limits

- Single-seed observation ($n=1$) prevents broad generalization about the factors causing original couples to outlast dynamic reshuffles.
- Absolute absence of whisper channels restricts visibility into private coordination strategies.
- Progression remains strictly bound to scheduled host prompts rather than self-generated social pressure.

## Next from this run

- - [ ] Test multi-seed stability under minimal configuration to determine how frequently non-top-talk pairs capture the win.
- - [ ] Inspect prompt parameters to see why whisper utilization stays at 0% across independent cron executions.
- - [ ] Cross-reference linguistic markers of winning dyads against dumped bombshells to isolate textual survival features.

## Artifacts

```bash
python viewer/app.py --run-dir experiments/scheduled/minimal/cron-20261214-0338
python scripts/brief_log.py --print
```
