# PROCESS_LOG.md

Keep this updated AS YOU GO — reconstructing this from memory at the
end doesn't work (this is stated directly in the task doc, and it's
true from experience with the earlier tasks too).

---

## Approach 1

**Tool:** ElevenLabs, Text to Speech (free tier), accessed 2026-07-17

**Free-tier constraints in effect:** 10,000 characters/month total
(credits ticked down from ~7,740 to ~5,766 remaining after this
generation); free-tier audio carries ElevenLabs attribution and no
commercial license. Separately, this session first tried **Instant
Voice Cloning**, which hit a hard paywall at the final "Save voice"
step — that feature is gated behind a paid plan even though standard
Text to Speech is not. See "Where each tool refused or degraded" below.

**Exact prompt/settings used:**
```
Script: full text from SCRIPT.md (1,974 / 5,000 characters)
Voice: William - Deep, Engaging Storyteller
Model: Eleven Multilingual v2
Speed: default (toward "Slower" end of slider)
Stability: low / "More variable"
Similarity: High
Style Exaggeration: None
Speaker boost: On
Output format: MP3 44.1kHz (128kbps)
```

**What happened on the way to the final output:** First attempt was
Instant Voice Cloning (uploaded a personal audio sample, named it "calm
voice Elana," filled in voice info) — blocked by a payment gate at the
save step. Switched to standard Text to Speech with a pre-made voice
instead, which worked entirely within the free tier.

**Time spent:** ~15–20 minutes including the blocked cloning attempt

**Final output file:** `artifacts/SYNTHETIC_elevenlabs_williamvoice.mp3`
(1:33 runtime, full script)

---

## Approach 2

**Tool:** ElevenLabs, Text to Speech (free tier), same session as
Approach 1, 2026-07-17

**Free-tier constraints in effect:** same as above; credits down to
~3,792 remaining after this generation

**Exact prompt/settings used:**
```
Script: identical text from SCRIPT.md (1,974 / 5,000 characters)
Voice: Samantha - Emotional, Soft and Intimate
Model: Eleven Multilingual v2
Speed: pushed to "Faster" (opposite end from Approach 1)
Stability: pushed to "More stable" (opposite end from Approach 1)
Similarity: High
Style Exaggeration: None
Output format: MP3 44.1kHz (128kbps)
```

**What happened on the way to the final output:** Single generation,
no failed attempts. Notable: despite the Speed slider being pushed
toward "Faster," this output ran LONGER than Approach 1 (2:08 vs.
1:33) — worth flagging as a real observation, since it means "Faster"
here likely affects something other than simple playback speed (pacing
of pauses, or the setting interacting with Stability in a way that adds
length). This is worth digging into further if there's time before
submission, rather than assuming the slider name means exactly what it
sounds like it means.

**Time spent:** ~5 minutes (much faster the second time, now that the
interface and voice-selection flow were understood)

**Final output file:** `artifacts/SYNTHETIC_elevenlabs_samanthavoice.mp3`
(2:08 runtime, full script)

---

## (Optional) Approach 3 / Bonus: local open-source pipeline

If you attempt the bonus challenge (e.g. Coqui TTS + SadTalker running
locally), log it the same way here — this is explicitly called out as
valuable ("report on what the polished consumer tools are hiding from
you").

---

## Time comparison across tools

| Tool | Time spent | Cost (credits/free-tier limit used) | Output quality (your call) |
|---|---|---|---|
| ElevenLabs — William (Approach 1) | ~15-20 min (incl. blocked cloning attempt) | ~1,974 credits | Clear, deep, "storyteller" cadence — but noticeably more even/mechanical in rhythm |
| ElevenLabs — Samantha (Approach 2) | ~5 min | ~1,974 credits | More natural pacing and rhythm, less robotic — see EVALUATION.md for detail |

Total credits used across both: ~3,948 of the 10,000/month free
allowance, plus whatever the blocked cloning attempt consumed before
hitting the paywall.

## Where each tool refused or degraded

**ElevenLabs blocked Instant Voice Cloning behind a paywall.** A
personal audio sample was uploaded, voice info (name, description,
language) was filled in, and the flow only failed at the very last
step ("Save voice"). This is a meaningful finding on its own: the tool
lets you invest real time and a real recording before revealing the
feature requires payment, rather than gating it up front. Standard
Text to Speech with pre-made voices, by contrast, worked with zero
payment friction. Worth noting in the README/reflection: "free tier"
for this tool means something narrower than it might first appear —
it's free for using existing voices, not for creating a personalized
one.

No content-based refusals were hit in either successful generation —
the script (a finance/investing analysis) didn't trigger any safety
filters.
