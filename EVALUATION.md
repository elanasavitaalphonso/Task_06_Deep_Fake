# EVALUATION.md

Critical, honest assessment of each artifact. The task explicitly wants
precision here — "it looks fake" or "it sounds real" is not enough. Get
specific about which failure mode you're pointing at (prosody, breath
sounds, blink rate, lip-sync drift, hand movement, background
stability, emotional register, cadence).

---

## Artifact 1: `artifacts/SYNTHETIC_elevenlabs_williamvoice.mp3`

**Where it holds up:** Clear articulation throughout, correct handling
of the finance terminology (P/E, dividend yield percentages) without
mispronunciation, appropriately weighty "storyteller" tone for an
advisory narrative.

**Where it fails:** Rhythm and pacing feel noticeably even and
metronomic across the full 1:33 — sentence-to-sentence timing doesn't
vary the way natural speech does when a person shifts between a plain
statement and something they want to emphasize (e.g. "That's the value
trap conservative investors need to watch for" lands with the same
cadence as a neutral sentence, when a human narrator would likely slow
down or add weight there).

**Would a casual viewer accept this without question?** Likely yes on
a quick, passive listen (background audio, low attention). Less likely
to hold up under close, focused listening.

**Would YOU be fooled if you didn't know it was synthetic? Would
someone outside this field?** Not fooled personally, specifically
because of the pacing issue described above. Suspect this would be
LESS noticeable to someone who doesn't critically listen to speech
patterns often — the individual words and pronunciation are accurate
enough that a casual listener likely wouldn't stop to question it.

**Did you hit any safety filters or refusals?** No content-based
refusals on this script (financial analysis content, nothing sensitive
triggered).


---

## Artifact 2: `artifacts/SYNTHETIC_elevenlabs_samanthavoice.mp3`

**Where it holds up:** Pacing and rhythm feel noticeably more natural
and less robotic than Artifact 1, despite the Speed slider being
pushed toward "Faster." Sentence-level timing varies in a way that
reads as more human, particularly around the pivot points in the
script (moving from describing the high-yield "trap" stocks to
introducing PepsiCo as the counter-example).

**Where it fails:** Runtime is 2:08 versus Artifact 1's 1:33, despite
the Speed setting being pushed toward "Faster" rather than left at
default — this is counter-intuitive and worth investigating rather
than taking the slider label at face value. Possible explanation:
"Speed" may interact with the "More stable" Stability setting in a way
that adds natural-sounding pauses, which increases total runtime even
though the words themselves may be spoken at a quicker per-word pace.

**Would a casual viewer accept this without question?** Yes, more
confidently than Artifact 1 — this is the stronger of the two on first
listen.

**Would YOU be fooled if you didn't know it was synthetic? Would
someone outside this field?** Close to fooled personally — this was
noticeably more convincing specifically because of pacing/rhythm, not
tone or word choice (both were identical scripts). Likely someone
outside this field would find this version MORE convincing than
Artifact 1 for the same reason, since pacing is something people
register intuitively ("something feels off") even when they can't name
why, and this version doesn't trigger that intuition the way Artifact
1 does.

**Did you hit any safety filters or refusals?** No.


---

## Direct comparison between the two approaches

**Which tool/pipeline produced the more convincing result, and why?**
Approach 2 (Samantha, "More stable" + "Faster" settings). Both used the
identical script and the same underlying tool, so the entire difference
comes down to voice selection and two slider settings — which itself is
a finding: within a single tool, settings changes alone produced a
meaningfully different realism outcome, without switching platforms at
all.

**Which failure modes were most noticeable to you as the creator, and
which do you think would be most noticeable to someone who has never
used these tools? Are they the same?** As the creator, pacing/rhythm
was the single most noticeable difference between the two — Artifact
1's even, metronomic delivery versus Artifact 2's more natural
variation. Suspect this would ALSO be the most noticeable thing to
someone outside this field, even without the vocabulary to describe it
precisely — pacing is something most listeners register as "this
sounds a little off" even when they can't articulate why, more so than
word-level pronunciation or tone, both of which were solid in both
versions.

**How much effort did it take to get to "convincing enough to fool a
casual scroller"? Hours, credits, or prompt-engineering iterations?**
Very little — roughly 20 minutes total including the blocked cloning
attempt, and under 4,000 of the 10,000 free monthly credits. Getting
from "acceptable" (Artifact 1) to "genuinely convincing" (Artifact 2)
took exactly two slider adjustments and a voice change, not extensive
iteration. That low barrier is itself worth noting as a finding.

## (If you attempt it) Comparing synthesized voice to your own

Not attempted for this project — the Instant Voice Cloning path that
would have enabled a direct side-by-side with a real personal recording
was the feature blocked by ElevenLabs' paywall (see PROCESS_LOG.md).
This is a legitimate limitation to note rather than skip over silently:
the bonus comparison specifically requires the cloning capability that
turned out not to be free.

