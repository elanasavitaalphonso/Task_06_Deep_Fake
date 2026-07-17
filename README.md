# ⚠️ SYNTHETIC MEDIA DISCLOSURE

**Every audio/video artifact in this repository is AI-generated
(synthetic).** None of it is a real recording. Any voice or likeness
used is either the repository owner's own voice/likeness or a fully
synthetic/generic avatar provided by the generation tool — no real,
named third party is depicted. See individual filenames and
`PROCESS_LOG.md` for exactly which tool generated which file.

---

# Task 6: Constructing and Evaluating Synthetic Media

*From Written Narrative to AI-Generated Interview*

## Project description

This project turns a validated data-analysis finding from
`Task_05_Descriptive_Stats` (an investor-advisory recommendation about
building a conservative, income-focused stock portfolio) into synthetic
audio/video, using at least two different free/student-accessible AI
tools. The goal isn't a polished final artifact — it's a rigorously
documented experiment in what these tools can and can't do, and where
the seams show.

## Source script

See [`SCRIPT.md`](SCRIPT.md) — approximately 320 words, drawn directly
from Task 5's Phase B advisory finding, using only the numbers that
survived independent validation (the fabricated figures from that
session are explicitly excluded and called out).

## Tools used

| Approach | Tool | Free tier / access | Output type |
|---|---|---|---|
| 1 | ElevenLabs (Text to Speech) | Free tier, pre-made voice "William" | Audio (1:33) |
| 2 | ElevenLabs (Text to Speech) | Free tier, pre-made voice "Samantha", different Stability/Speed settings | Audio (2:08) |

Note: Instant Voice Cloning was also attempted on ElevenLabs but hit a
paywall at the final save step — see `PROCESS_LOG.md` for that finding.

## Reproducing this process

1. Read [`SCRIPT.md`](SCRIPT.md)
2. Follow the tool-by-tool steps in [`PROCESS_LOG.md`](PROCESS_LOG.md)
   — exact prompts, settings, and free-tier constraints are logged
   there for each approach
3. Artifacts are in `artifacts/`, each filename prefixed `SYNTHETIC_`
   and named for the tool that generated it

## Critical evaluation

See [`EVALUATION.md`](EVALUATION.md) for a per-artifact breakdown of
where each holds up, where each fails, and whether it would plausibly
fool a casual viewer.

## Detection / provenance check

See [`DETECTION.md`](DETECTION.md) for what was run, what came back,
and how confident (or not) the detector was.

## Summary of what I learned

**Generation is cheap and fast; realism is a matter of settings, not
just tool choice.** Both artifacts came from the exact same tool and
script — the entire difference in realism came down to voice selection
and two slider adjustments (Stability, Speed), not switching platforms
or spending real money. Getting from an "acceptable" result to a
"genuinely more convincing" one took about 5 minutes and two setting
changes, not extensive iteration or paid tiers.

**"Free" has narrower boundaries than it first appears.** Standard
text-to-speech with pre-made voices was fully free and frictionless.
Instant Voice Cloning — arguably the more interesting, more personal
capability — was gated behind a paywall that only revealed itself at
the very last step of a multi-step flow, after a real personal audio
sample had already been uploaded. That's worth remembering the next
time "free tier" is taken at face value before actually testing where
the wall is.

**Detection and generation are not currently in the same race.** The
audio detector (Hive) caught both artifacts with near-total confidence
and didn't distinguish between the more and less convincing one at
all — the exact quality gap a human ear picked up on made no
difference to the detector's score. For audio specifically, right now,
detection tooling looks comfortably ahead of what a free consumer tool
can produce. That may not generalize to video or to more sophisticated
paid pipelines, but for this specific comparison it was a clear result.

**Confident vs. reasoned detection is a real, useful distinction.** The
purpose-built audio detector gave a number with no explanation. The
general-purpose LLM asked to judge the script's text gave a hedged,
detailed, well-reasoned answer that named specific phrases and
structural patterns rather than asserting a verdict. Neither is simply
"better" — one is fast and confident, the other is slower and honest
about its own uncertainty. Knowing which kind of tool you're getting
matters as much as the result itself.

**This connects directly to Task 5's finding.** The throughline across
both projects: an AI system's confidence in its own output is not a
reliable signal of that output's accuracy. Task 5 showed an LLM
stating fabricated financial figures with the same tone as its correct
ones. This task showed the reverse shape from a different angle — a
detector confidently (and correctly) flagging synthetic audio with no
explanation, while a text-evaluation LLM was honestly uncertain about
something genuinely ambiguous. Different tasks, same underlying lesson:
verify past the confidence, whatever direction it's pointing.

## Time reporting

Per-tool time spent is logged in `PROCESS_LOG.md`'s time table, so cost
in hours (not just credits or iterations) is comparable across tools.
