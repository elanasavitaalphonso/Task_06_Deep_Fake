# DETECTION.md

Results from at least one detection or provenance check on your own
output, per the task's requirement.

---

## Check 1: Asked a different LLM to evaluate the script transcript

**Artifact checked:** the text of `SCRIPT.md` (not the audio itself —
this check tests whether a model can identify AI involvement from
prose style alone)

**Method:** Pasted the full script into a fresh chat with a different
LLM than the one used to generate the audio, and asked whether it read
as AI-generated or human-written, and what specifically tipped it off
either way.

**Result:** The model gave a hedged, detailed answer rather than a
confident verdict: "well-edited human writing that may have been
assisted by AI." It broke its own reasoning into specific, named
signals in both directions — noted a clear argument structure, an
unusual meta-narrative turn at the end, and acknowledged nuance as
signs of human authorship, but flagged strong rhetorical symmetry,
repeated emphasis phrases ("That last part matters...", "That's the
real lesson here"), and unusually clean paragraph-by-paragraph pacing
as AI fingerprints. It landed on a rough split: ~70% human-written,
~25% human with AI editing, ~5% entirely AI-generated.

**Confidence reported:** Explicit percentage breakdown (70/25/5), with
reasoning given for each direction rather than a single bare score.

**Did the detector explain itself, or just hand you a score?**
Explained itself in detail — this is the strongest example in this
whole project of a model showing its reasoning rather than asserting a
verdict.

**Was it accurate?** Genuinely ambiguous to judge, and that ambiguity
is itself the finding. The script's real provenance is mixed: it
reports on Elana's own validated analysis from Task 5, but the prose
itself was drafted with AI assistance (Claude, working from that
analysis). So there isn't a clean "yes/no" ground truth to grade this
against the way there was for Phase A/B's numeric fabrications — the
model's hedged answer arguably reflects the genuinely mixed authorship
more honestly than a confident verdict would have. Worth contrasting
directly with Check 2 below, where the ground truth (audio being
100% synthetic) is completely unambiguous.

---

## Check 2: Uploaded both audio artifacts to Hive Moderation (AI-Generated Audio detector)

**Artifacts checked:** both `SYNTHETIC_elevenlabs_williamvoice.mp3` and
`SYNTHETIC_elevenlabs_samanthavoice.mp3`

**Method:** Uploaded each file directly to Hive Models' AI-Generated
Audio detection tool (hivemoderation.com).

**Result:**
- William version: "likely to contain AI-generated content" — **99.3%**
  overall confidence, frame-level result at 00:00 also 99.3%
- Samantha version: "likely to contain AI-generated content" — **99.2%**
  overall confidence, frame-level result at 00:00 showed 98.1%

Both files were flagged correctly and with near-total confidence,
despite Samantha's version being the one that sounded meaningfully more
natural in the manual evaluation in `EVALUATION.md`. The detector was
not fooled by the exact same quality difference that made a real
difference to a human listener (see "notes" below).

**Confidence reported:** Yes, explicit percentage for both the overall
file and a specific frame-level breakdown, not just a binary flag.

**Did the detector explain itself, or just hand you a score?** Score
only, no reasoning given for what specifically in the audio triggered
the classification (no equivalent to the "here's what tipped me off"
explanation from Check 1's LLM).

**Was it accurate?** Yes, on both files — completely correct, and with
very high confidence. This is a clean, unambiguous ground truth case:
both files are 100% synthetic, and Hive correctly flagged both above
99%.

**Notes:** The contrast with Check 1 is the most important finding
here. A purpose-built audio detector caught both synthetic files with
near-total confidence and gave no reasoning, while a general-purpose
LLM asked to judge synthetic TEXT gave a detailed, reasoned, but
genuinely hedged answer. Different media, different tools, opposite
tradeoffs: one was confident but opaque, the other was transparent but
uncertain. Also notable: Hive's confidence didn't budge between the
two audio files even though they sounded meaningfully different to a
human ear (see EVALUATION.md's "pacing/rhythm" finding) — whatever
signal the detector keys on is apparently not the same thing a human
listener notices when judging realism.

---

## If you attempted the "defeat detection" bonus

**What did you change about the output to try to slip past the
detector?**


**Did it work?**


**What does that result mean, in your own words?**


## Summary

**What did the detection tools actually catch, in the end?** The audio
detector (Hive) caught both files with near-total confidence (99.2%,
99.3%) and gave no explanation for why. The text-based LLM check caught
"something" stylistically unusual but explicitly refused to commit to
a confident verdict, and gave a detailed, reasoned account of exactly
which phrases and structural patterns it was weighing in each
direction. Neither tool caught "everything" — Hive caught that the
audio was synthetic but not why, and the LLM caught real stylistic
signals but couldn't resolve them into a confident call given that the
script's actual authorship really is mixed.

**Is the gap between synthetic-media quality and detection capability
closing, staying flat, or widening, based on what you saw here?** For
audio specifically: detection currently looks comfortably ahead of
generation quality, at least for this tool pairing. Even the more
convincing of the two artifacts (Samantha, judged more natural in
EVALUATION.md) was flagged with effectively the same near-certain
confidence as the less convincing one (William). A human listener
noticed a real quality difference between the two; Hive's detector
apparently didn't weight that difference at all. That's a genuinely
useful finding: whatever a free TTS tool can currently produce, at
least this specific detector isn't struggling to catch it, even when
the output is good enough to momentarily register as convincing to a
person.

