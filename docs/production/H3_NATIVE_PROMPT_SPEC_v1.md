# H3-native prompt spec for RIFT — v1 (pilot-gated)

Source of truth: MiniMax's own `VIDEO_PROMPT_WRITING_GUIDE_base_en.md` and
`VIDEO_PROMPT_WRITING_GUIDE_ref_en.md` (archived in `_H3_OFFICIAL_DOCS\`), plus
what survived our render testing. This replaces ALL LTX-derived prompting for H3
work. Nothing sweeps until the 3-scene pilot passes.

## Why the corpus must be rewritten, in one look

What the model was trained to read vs what we fed it:

OFFICIAL:
    integrated_multimodal_description: [Shot 1] Live-action, handheld camcorder
    ... The gaunt teenage girl with a rapid breathless voice (S1) says:
    <d>[English] Play that back again, right there.</d> [Shot 2] At 00:08.000,
    the camera cuts to ...

    overall_soundscape: Tape hiss and a low refrigerator hum continue throughout.

    non_diegetic_music: N/A

OURS: one long prose paragraph, dialogue in plain quotes, no fields, no shot
markers, no speaker IDs, no timestamps. It worked because the model is robust,
not because it was right. Every structural feature above is absent from all 170
scenes.

## The format, adapted to RIFT

### 1. Scenes are N chained generations of ≤15 s each (Joe's correction)

Very few RIFT scenes fit in 15 seconds, so the DEFAULT architecture is:

    scene = N generation blocks (each ≤15 s, each internally cut)
            chained by the sampler, shot_count = 0

Two levels of structure, used for different things:
- **Internal `[Shot N] At MM:SS.mmm` cuts** inside a block: free, one continuous
  audio bed, no seam. Use these for all shot changes within a 15 s span.
- **Block boundaries** (the sampler chain): only where the scene exceeds a
  block. Identity carries across blocks by VERBATIM repetition of character
  appearance blocks at each block start — the proven chaining mechanism.

`shot_count = 0` on the AIO sampler already means "one generation per prompt
block in the script", so variable-length scenes need no workflow change — the
script's own block count drives N. The LPFF/set-file path therefore already
supports "as many shots as the scene needs".

### 1b. The enhancer IS the rewriter

MiniMax's guides are literally written as instructions for their prompt-rewriter
model. Joe's plan — `JoyEcho_LLMEnhance` in the AIO graph choosing shot counts —
matches that architecture exactly, and the node exposes `system_prompt` as an
editable widget. The H3-native rewriter instructions live at
`_H3_TOOLS\LLMENHANCE_SYSTEM_PROMPT_H3.txt` (pure content, paste or wire it
in). Flow: LPFF brief → LLMEnhance (that system prompt) → N-block script →
sampler at shot_count 0.

### 2. The three fields, always

    integrated_multimodal_description: [Shot 1] <style>, <composition> ...
    overall_soundscape: <1-4 sentences: ambience + physical sounds only>
    non_diegetic_music: N/A

- `[Shot 1]` carries no timestamp; later shots: `[Shot 2] At 00:06.500, the
  shot cuts to ...` — strictly increasing, within duration.
- **`non_diegetic_music: N/A` is the RIFT house rule.** Found footage has no
  score. (Diegetic radios/phones stay in the description.)
- Dialogue and per-shot diegetic sound live in the description, NOT in
  overall_soundscape — no double-listing.

### 3. Dialogue: speaker IDs and <d> tags, verbatim

    The wiry man in the olive henley with a deep unhurried gravelly voice (S1)
    says: <d>[English] Fourth night in a row the pressure drops right at two.</d>

- Stable `(S1)`, `(S2)` per scene; groups as `(S1,S2)`.
- Voiceover: `says in an off-screen voiceover:` + after the `</d>`, state the
  on-screen lips remain closed.
- Line crossing a cut: `<scenetrans>` both sides + "continues uninterrupted
  across the cut". Truncated by video end: `<cutoff>`.
- Language tag `[English]`; original words verbatim.

### 4. Camera: the official vocabulary, in natural sentences

`Push In / Pull Out / Pan / Truck / Tilt / Pedestal / Arc Shot / Tracking Shot /
Static Shot / Shake Slightly / Shake Strongly / POV / Roll`, plus
`with small|large amplitude` and `at slow|fast speed`.

RIFT found-footage mappings:
- handheld camcorder = `Shake Slightly` stated once in the style opening
- locked tripod / surveillance = `Static Shot`
- operator walking = `Tracking Shot` with `Shake Slightly`
- 1999 vertical camcorder framing: SAY vertical AND RENDER vertical — the whole
  corpus declared vertical footage and we rendered landscape 960x544 all night.
  Canvas follows the prompt: 544x960 for vertical scenes.

### 5. What survives from our render testing (model-verified, keep)

- **Never state only what does not move.** Official prompts contain zero motion
  negations; their negatives are meta-style only ("no text, no watermarks").
  Stillness beats are written as held compositions with something alive in
  frame, or as a deliberate `Static Shot` — stillness-as-craft renders fine
  (the ducks proof).
- **Affirmative audio.** Name every sound; never "no sound".
- **Concrete surfaces + quoted signage** (official format quotes visible text
  verbatim in double quotes — matches our Z-Image rule exactly).
- Character DNA stays canonical per trigger; in single-generation scenes it now
  appears ONCE at the subject's first appearance instead of verbatim-repeated
  per chained shot. Verbatim repetition remains the rule ACROSS chained
  generations only.
- Wardrobe rotation, minors never sexualized, no `_rift` triggers in public
  materials — unchanged.

### 6. Ref mode (Hard Mode) has its own richer format

Six sections: `subject_definitions`, `summary` (with `[task type]` prefix),
`retention_analysis` (fully_preserved / partially_preserved / attribute_transfer
/ weak_reference), `detailed_description` (style line BEFORE [Shot 1]),
`overall_soundscape`, `non_diegetic_music`. Labels `<Subject N>`, `<Picture N>`,
`<Video N>`, `<Audio N>`; a voice-timbre ref is
`<Audio 1> is the voice-timbre reference for <Subject 1> (S1).`

Our shipped Hard Mode docs teach the simple `<Picture 1> is the man.` form —
it works, but the trained format is this one. Follow-up (not in this task):
test the six-section form on Hard Mode and revise the public guide if it wins.

### 7. Length

350–500 words per generation (official guidance for generation tasks), dialogue
completeness taking priority over word count. Our corpus averaged 250–340 per
shot x2 — total volume is similar; the *structure* is what changes.

## Pilot (gates the sweep)

Three scenes, chosen for coverage:
1. `h3_batch_2 #15` clerk — dialogue-free tension, static-shot craft
2. `new_batch_D #1` security-tape Marcus — device-framed, the batch that
   measured worst under the old style
3. `new_batch_B #0` Joe+Marcus ducks — two speakers, banter, props

Pilot v2, matching the real architecture: feed each scene's brief through
LLMEnhance carrying the new system prompt, hand-check the emitted blocks against
this spec, then render the full N-block scene at 544x960 (as declared), seed
pinned. Review: Gemini 3.6 Flash + Pegasus, blind, audience-gate phrasing,
against the existing renders of the same scenes. If the pilot reads better →
sweep all 170 through the same enhancer path; if mixed → revise the system
prompt, re-pilot. No mass edit before the gate.
