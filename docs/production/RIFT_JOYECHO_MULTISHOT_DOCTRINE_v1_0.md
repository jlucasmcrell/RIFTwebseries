# RIFT JoyEcho Multishot Doctrine v2.0 (2026-07-30)

> **CHANGELOG (stacking — newest first; filename lags the internal version by house convention)**
>
> **v2.0 — 2026-07-30.** THE 24 FPS LAW added as Section 0 and propagated
> through every frame/word calculation in the doc (all v1.x math assumed 25fps,
> which is now a banned setting for dialogue). Model section rewritten for the
> surgical merge era (the "JoyAI-Echo shelved" line was half-wrong — the merges
> run Echo's VIDEO side). Added: voice casting (§4b), RiftCast cartridges (§4c),
> the accent recipe, one-face-per-shot (§3.11), periodic-action looping (§3.12),
> spatial texture tiling (§3.13), temporal upscale + the 1441-frame ceiling.
> `enable_audio_memory` flipped ON in production defaults. Six new diagnostic
> rows. v1.x is preserved at `.bak_prev2_20260730`.
>
> **v1.0 — 2026-07-17/18.** Original harness doctrine; audio-fill ceiling
> corrected from 26-32 words to 18-22 (25fps math) on 07-18.

The JoyEcho multishot graph is the **production video harness** for all
dialogue / narrated RIFT pieces. One continuous generation covers an entire
episode as a sequence of shots with a cross-shot memory bank, which is what
finally fixed per-clip character inconsistency.

This doc is the prompt-side doctrine for that harness. It supplements (does
not replace) RIFT_EVENT_DOCTRINE_v1_0 and the v8 prompting doctrine — visible
events, affirmative-only language, and character DNA canon all still apply.
Hardware/settings context lives at the end.

---

## 0. THE 24 FPS LAW (read this before anything else)

**`video_fps` is 24. Always. It is not a quality setting — it is an ACCENT
setting, and it outranks your prompt.**

LTX-2.3's joint audio-video prior is 24fps-native. The model experiences fps
as video-token density per second of audio RoPE time, and moving off 24
re-textures that geometry. Voices slide monotonically into the Commonwealth
vowel space. Verified 2026-07-30 by A/B on identical text, seed and config,
with blind phonetic review:

| `video_fps` | same prompt, same seed | verdict |
|---|---|---|
| **24** | witness monologue | rhotic **General American**, 5/5 segments |
| 25 | witness monologue | non-rhotic **southern British**, 5/5 |
| 30 | witness monologue | broad **Australian** (rising terminals), 5/5 |

Two consequences that cost us a week before we found this:

1. **Off-24 fps OVERRIDES accent wording.** At 25fps a line carrying
   "speaking in a casual American accent" still renders British. A handful of
   conditioning tokens cannot outvote a geometric signal present in every
   attention operation at every step. At 24fps the same wording is obeyed.
2. **This was masked until 2026-07-23.** The wrapper's video RoPE clock was
   hardcoded to 24.0 while renders ran 25fps — that bug caused the ~10s
   lip-sync drift AND accidentally kept voices American. Fixing the clock
   healed sync and exposed the accent drift. Renders that "changed
   personality" after that fix were 25fps renders.

**The free feature:** a genuinely British or Australian character is cheaper
to get by rendering THEIR scenes at 25/30fps than by any wording.

**The historical correction:** the old doctrine line "LTX defaults British
unless told otherwise" was written from 25fps-era observation. The base
model's true 24fps lean is much milder than that note implied.

### 0b. The full American accent recipe (all three parts required)

Verified on the hardest region (young pale-skinned woman, casual monologue),
both seeds, blind review:

| spoken-line wording | no LoRA | accent v2 @ 1.0 |
|---|---|---|
| nothing stated | Australian | Australian |
| "saying in a casual American accent" | Australian (both seeds) | **General American** |
| rich scaffold (timbre + binding) | Australian (both seeds) | **General American** |

1. **fps 24** (Section 0) — decides whether the model listens at all.
2. **State the accent on every spoken line** — the prompt still has to ask.
   Best form is the double statement: a voice-timbre clause in the DNA
   sentence ("Her voice is a low American voice with a slight rasp") AND the
   binding at the say-line ("saying in a casual American accent, ...").
3. **`ltx23_accent_american_v2_rank32` @ 1.0** — load-bearing, not optional.
   No wording alone reaches American in the young-female register. It is
   audio-branch only (1,152 tensors, zero video, zero cross-modal), so it
   cannot affect faces or lip motion.

**Known ceiling:** the LoRA enforces *General* American and flattens regional
sub-flavors — "soft Southern" and "Boston" both render General American.
Regional dialect is a v3 training problem, not a prompting problem.

---

## 1. How the harness works (why the rules below exist)

- One queue item = one **multi-shot generation**. Each shot is denoised
  independently (8-step DMD), but every shot after the first is conditioned on
  a **memory bank** of clips from prior shots (anchor slots from the earliest
  shots + rolling recent).
- Character reference images are injected through the same channel as
  "counterfeit memories" — video-only conditioning, scheduled to specific
  shots (`ref_shots`, 0-based first-appearance shot per character).
- Voice anchors are injected through the **audio** side of the same bank
  before shot 1, which is what makes a cast voice continue instead of being
  re-rolled (§4b).
- There is **no CFG**. The only steering lever is embedding-space negative
  steering, split per domain (video / audio).
- Consequence of the memory bank: whatever the early shots establish
  (identity, staging, palette) propagates. Whatever drifts (fine texture)
  compounds. Prompts must therefore be **anchored**, not varied, on
  everything that should stay constant.

## 2. Script formats the harness accepts

1. **JSON payload** (preferred for finished scripts):
   `{"prompts": ["shot 1 text...", "shot 2 text...", ...]}` — one string per
   shot, fed via passthrough mode. One shot per array element, no exceptions.
   Optional keys the harness reads: `"speakers": [...]` (explicit speaker
   order), `"voice_refs": {"alice": "path/clip.mp4"}` (§4b),
   `"refs": {"zara": "zara_rift__wide_05.png"}` (§4).
2. **LPFF-style .txt brief**: blocks separated by a dashes-only line; every
   block MUST contain both `positive:` and `negative:` labels (a positive-only
   block crashes UnzipPrompt); no separator at file start/end; ASCII only. The
   negative content is unused in this graph — present for format compliance.
   Passthrough mode accepts plain LPFF text directly (wrapped as one shot).
- Shot count: the enhancer emits exactly `num_shots` when the widget is >0
  (overriding the brief, same value for every block). For per-block counts set
  `num_shots=0` AND put an explicit "Pacing: N shots" line + numbered shot
  timeline in every block — otherwise the system prompt defaults to 15.

## 2b. The five-minute envelope (from the JoyAI-Echo paper + all 8 official example scripts, researched 2026-07-17)

The "5-minute long video" capability is real but lives inside a strict
structural envelope. Every official example script obeys it; Ep0 v1 violated
it and broke. The rules:

1. **A character never leaves the screen for more than 2 consecutive shots.**
   Max observed absence-before-return across all 8 official scripts: 2 shots.
   Our Ep0 had Zara absent 7 shots -> she was replaced on return. The memory
   bank is pinned early slots + rolling recent, time-based and
   character-blind: after 4+ absent shots a character survives only in the
   anchors, and recency wins. Structure scripts to INTERCUT: cut back to the
   recurring character every 1-2 shots (reaction shots are free horror).
2. **New characters enter early or into an established scene** - never a new
   character AND a new location against a full memory bank mid-run.
3. Max 2 characters in a scene, **one speaking face per shot** (§3.11); one
   location per shot; no mid-shot location jumps; gentle motion (official:
   fast/complex motion "distorts or collapses").
4. The paper's own re-entry mechanism is a **Director Agent** (Sec. 5.3) that
   per-shot re-injects character references/history by semantic relevance —
   **not in the OSS release**. Our RefPicker/ref_shots machinery is a partial
   homemade director. Memory slots carry SCENE + camera, not just identity,
   which is also why a reference image's environment becomes the render's
   environment (see Section 4).

## 3. Per-shot prompt doctrine (the non-negotiables)

Every shot's text is a self-contained prompt. The model has no access to
other shots' text — continuity comes ONLY from (a) the memory bank and
(b) byte-identical repeated sentences. Therefore:

1. **Byte-identical identity sentence, every shot.** Repeat the character's
   full DNA sentence (appearance + wardrobe + voice) verbatim in every shot
   they appear in. Do not reword, do not abbreviate on later shots. Rewording
   between shots is the #1 cause of identity resets.
2. **ID_A / ID_B labels for multi-character scripts.** Stable IDs, people
   only; canon names may appear in prose for single-character pieces (the
   ref-picker and speaker-deriver scan prose for names), but any script
   putting two characters in a scene uses IDs. IDs are what the slot-paired
   memory binds face+voice to — validated fix for the two-girl identity merge.
3. **Multi-axis differentiation for two-in-scene.** Two same-age, same-hair
   teens WILL merge on text alone. Contrast on every axis (age band, hair
   color, build, clothing COLOR, voice register) plus one bold unmistakable
   marker each, plus a spatial anchor.
4. **Camera lock sentence.** Any fixed-view piece carries the literal
   sentence: "one continuous unbroken take that never cuts and never changes
   angle." Without it LTX invents angles and cuts.
5. **Staging anchor sentence, byte-identical per scene.** Pin the subject to
   landmarks that appear in frame. Without it the subject relocates between
   shots. Character movement across shots is written as landmark-to-landmark,
   never relative ("closer now").
6. **Assert youth explicitly for minors** ("a sixteen-year-old teenage girl
   with a soft youthful round face... looks clearly like a teenager, not an
   adult") AND teen-coded wardrobe — the model drifts stated minors to
   adults otherwise. Ordinary contemporary teen clothing; never add
   modesty-wardrobe rules (operator standing decision).
7. **Fill the audio — but do NOT overfill. (24fps math, v2.0)** A 241-frame
   shot @24fps is 10.04s, minus the 14-frame head trim = **9.46s usable**;
   natural delivery runs ~2.2-2.5 words/sec, so the ceiling is **~20-24
   spoken words**. Longer lines need longer shots, not faster delivery:

   | frames @24fps | runtime | usable after trim | spoken-word ceiling |
   |---|---|---|---|
   | 241 | 10.0s | 9.5s | 20-24 |
   | 313 | 13.0s | 12.5s | ~30 |
   | 481 | 20.0s | 19.5s | ~46 |
   | 721 | 30.0s | 29.5s | ~70 |
   | 1441 | 60.0s | 59.5s | ~140 |

   Under-filled speaking shots get repeated/reversed garble in the dead air
   (and the **dead-stare**, §3.12); over-filled ones get cut off mid-sentence.
   One speaker, "one continuous delivery, do not repeat a line, do not leave
   long silent gaps." Silent shots state their exact diegetic sounds
   affirmatively and add "no screaming, no voices" as insurance.
8. **Never drop to black while a line is running** — no visible mouth turns
   the line into robot narration + a burned-in caption. Finish the line
   first; black is its own non-speaking shot.
9. **Visible events** (Event Doctrine applies in full): something perceptible
   must happen on screen; a bored scroller must be able to point at the
   payoff. "Too subtle" is the recurring failure of v1 drafts.
10. **No handheld screens shown to camera** (a monitor in the scene is OK),
    no burned-in timestamps, and prompt everything the camera will reveal
    (wardrobe both sides, ground/surface materials as concrete noun +
    condition, diegetic sign text in double quotes).
11. **ONE speaking face per shot.** The audio-to-video cross-attention has NO
    spatial addressing — audio at time *t* drives EVERY face in frame, however
    small or distant. Two visible faces = two mouths moving the same line.
    Stage dialogue as shot-reverse-shot and describe only the visible
    character in that shot's prompt; state that any other visible person's
    "mouth is closed and still."
12. **Periodic gestures may only be FUSED to continuous actions, never own a
    beat.** LTX cannot count ("raps twice" = enters a cycle with no exit), and
    each stated action stretches to fill its share of the clip (5 beats over
    30s ≈ 6s dwell each — a half-second knock looped to fill 6s). Observed:
    "raps her knuckles twice" produced ten unbroken seconds of knocking at
    camera. Write the gesture as the boundary of a continuous action with an
    immediacy connector ("raps it and in the same motion keeps walking,
    already adding..."). Never put counts on actions. If you cut the gesture,
    also purge it from the shot's SOUND list — a listed sound re-seeds the
    loop. Corollary: the **dead-stare** ending is the same bug at zero
    actions; end every shot on continuous motion, never a settle.
13b. **Framing is decided by what you SHOW, not by the camera line.** A shot
    that says "framed from the waist up" while describing knees, a foot on a
    stool rung, a stool sitting centre frame, or the floor edge will render
    FULL BODY - the model pulls back far enough to include everything named,
    and the beats out-vote the framing sentence (observed 2026-07-30 on the
    audition template). Two rules: (a) name the shot size in standard
    vocabulary - **medium shot = waist up**, medium close-up = chest/shoulders
    up, medium-wide = knees up - and give a concrete FRAME EDGE ("the bottom
    edge of frame crossing just above the hips"), which steers better than a
    body-part reference; (b) stage every beat inside that frame - hands coming
    up into the bottom of frame, forearms, shoulders settling, a hand to the
    hair - and let below-frame objects exist only in the AUDIO bed (a seat can
    creak without being seen). Corollary for soft faces: full-body framing
    spends most pixels on the room. Waist-up recovers a lot of face detail
    before you touch resolution.

13. **Grounds get ONE material sheet + a countable few LARGE features.**
    Describing a surface as a distribution of many small similar features
    ("grass matted in swirls, low spots holding standing water", "boot prints
    full of water") makes the model tile one stamp — a polka-dot bog. Write
    "one continuous sheet of matted tan winter grass... two large irregular
    flood pools" instead. Related traps: vivid material SLANG renders as
    literal graphics ("blacktop with tar snakes" → giant black squiggles
    painted on the road); transient particles described as surface contact
    accumulate as texture ("hailstones bouncing off the hood" → static pebbles
    glued to the paint — describe single strikes that "skip away out of frame"
    and carry the density in the AUDIO); and a named sky color grades the whole
    frame (anchor with "skin tones and the [object] keep their true colors").

## 4. References (identity anchoring)

- Refs live at `G:\RIFT Assets\Rift Character Reference Images\<char>\`,
  wide 16:9 (`{trigger}__wide_NN.png`); squares are retired to
  `ORIGINALS_1024_BACKUP`.
- The RefPicker in **auto mode** is the standing config: it scans the prose
  (dialogue stripped, JSON parsed first) and emits one ref per named
  character plus a `ref_shots` schedule (each character's ref injected at
  their first-appearance shot). Zero manual flips between queue items.
- **One full-scene ref per character, maximum.** Two different-scene refs of
  the same character cause mid-shot scene ejections / invented cuts.
- **A full-scene ref SETS THE SCENE, it does not just carry identity** (proven
  by Ep0 00145: the whole episode rendered the ref's couch/cardigan instead of
  the scripted desk/hoodie, against byte-identical staging text in every shot).
  Match the ref to the scripted scene, or pin one via the script's `refs` map:
  `{"prompts": [...], "refs": {"zara": "zara_rift__wide_05.png"}}`.
- **Re-entry injection**: the picker automatically schedules a character's ref
  again at any shot where they return after a 3+-shot absence. Cap: 6
  scheduled entries, 4 characters.
- `reference_zoom` stays at 1.2 — exact-canvas-size refs are
  pixel-continuable and produce a seconds-long literal first-frame ghost no
  head trim covers. Raise zoom before raising trims if ghosting recurs.
- Scripts using only ID_A/ID_B with no canon names in prose give the scanner
  nothing — pin the picker dropdowns manually for those.

## 4b. Voice casting (built 2026-07-28/29)

The memory bank keeps a voice *consistent*; casting decides WHICH voice.
Without it, shot 1 rolls a voice from text and the bank faithfully keeps
whatever it rolled.

- **Folder casting (standing config):** a clip of the character speaking
  (4s+, mp4 preferred, wav accepted) in
  `ComfyUI/input/joyecho_voices/<speaker-tag>/`. Every script whose speaker
  tag matches gets that voice seeded into the bank **before shot 1** — shot 1
  *continues* the cast voice instead of auditioning a new one. Same file =
  same voice in every future render. Replace the file to recast.
- **Script-carried casting:** `"voice_refs": {"Alice": "path/to/clip.mp4"}`
  in the script JSON pins a specific take per character (overrides folder).
- **Audio-only anchors** work: a bare wav pairs with the character's ref image
  from `joyecho_refs/<tag>/` automatically.
- **Speaker order derives from the script** — an explicit `"speakers": [...]`
  array, or prose attribution (`Alice is talking, saying, "..."`). It travels
  inside the conditioning (and its cache), so it cannot go stale or leak
  between graphs. The `speaker_order` widget is a manual override only.
- **Anchor + latest policy:** a speaker's audio context is their anchor plus
  their most recent shot, so one drifted shot cannot snowball into owning the
  rest of the video.
- mp4 anchors are preferred over wav: they pair audio with a moving reference
  face, which is what the paired slot machinery expects.

## 4c. RiftCast cartridges (built 2026-07-30)

A `.riftcast` file is one character: voice anchor + reference stills +
canonical DNA text, optionally LoRAs, environment stills, and a
CharacterCardV3 persona. Drop it in `ComfyUI/input/riftcast/` and it
auto-installs at startup into the folders above (`joyecho_voices/<tag>/`,
`joyecho_refs/<NAME>/`) — after which the character casts by speaker tag with
no further wiring.

- **Format spec:** `RIFTCAST_SPEC.md` in the node pack.
- **Cut one from any finished render:**
  `python riftcast.py cut <master.mp4> <NAME> <dna.txt>`.
- **Design one from dropdowns:** the RiftCast Studio workflow's Character
  Designer renders an audition tape and the Packer cuts + installs the
  cartridge automatically.
- **Compliance:** canon-cast cartridges (Zara above all) stay PRIVATE. Public
  cartridges follow the no-canon-lookalikes rule.
- The cartridge's `render_law` field records `video_fps: 24` — a character
  authored under the law carries the law with them.

## 5. Negative steering (the only lever)

- `negative_scale_video` ≈ 0.5-0.8: kills burned-in captions. Above ~0.8 it
  over-rotates the video context and **scene-locks every shot to shot 1's
  composition**. Never 2.0.
- `negative_scale_audio` ≤ 0.4, music tokens only (no voice-adjacent words),
  or dialogue suffers.

## 6. Known failure modes → causes (diagnostic table)

| Symptom | True cause | Fix |
|---|---|---|
| **Voices British/Australian, accent wording ignored** | `video_fps` is not 24 | **Set 24** (§0). No prompt or LoRA beats this |
| **Accent right but region wrong** (Southern/Boston → General American) | accent v2 LoRA flattens sub-flavors | Known ceiling; needs dialect-labeled v3 |
| New face each shot | Identity sentence reworded between shots (or memory bank not filling — check `memory_size=` climbing in console) | Byte-identical sentence; verify memory fix applied |
| **Two mouths moving one line** | Two faces visible; a2v has no spatial addressing | One speaking face per shot (§3.11) |
| **A gesture loops for 10 seconds** | Periodic action given its own beat / a count | Fuse it to a continuous action (§3.12); purge from sound list |
| **Character dead-stares the last 10s** | Dialogue under-runs the shot; final beat settles | Word budget per §3.7; end on motion |
| **Ground tiles into a repeating stamp** | Surface written as many small similar features | One material sheet + few large features (§3.13) |
| Every shot = shot 1's composition | `negative_scale_video` too high | Drop to 0.5-0.8 |
| Two characters blend into hybrid | Same-axis characters, names instead of IDs | ID_A/ID_B + multi-axis contrast + bold marker |
| Subject teleports between shots | Ref re-injected every shot / no staging anchor | Scheduled refs + byte-identical staging sentence |
| Invented cuts mid-shot, foreign scenery | Two different-scene refs of one character | One full-scene ref per character |
| Long ghost of the ref over the first seconds | Ref at exact canvas size (pixel-continuable) | `reference_zoom` 1.2+ |
| Garbled/reversed/repeated dialogue | Audio under-fill (shot much longer than the line) | Word budget per §3.7 or shorter shots |
| **Wrong voice on a character's entry shot** | No cast anchor; shot 1 rolled a voice | Cast the voice (§4b) or install a cartridge (§4c) |
| Robot voice + garbled caption of the line | Frame went black mid-line | Finish line before black |
| Black pillarbox bars | Native render above the 720p training band + portrait ref composition | Render ≤720p-band native (1280×736 / 1536×864) and upscale |
| Skin turns waxy over many shots | Memory generational loss (texture-only; identity/voice hold) | Fewer shots per run, in-band res, lower memory_max_size (3-5) |
| Mushy teeth / soft faces | Native res too low for detail | 1536×864 native + upscale |

## 7. Harness settings (production defaults, 5090 rig)

**Model (surgical-merge era, 2026-07-24 onward).** The production DiT is the
**echoVid + ltxAud surgical merge** — JoyAI-Echo's VIDEO branches with stock
distilled-1.1's AUDIO and cross-modal branches (which is what keeps lip-sync
clean). The v1.x note that "JoyAI-Echo weights are shelved" is superseded: its
video side is what we run. Builds:

- `ltx23_echoVid-ltxAud_surgical_bf16.safetensors` — pair with
  `fp8_scaled_mm` ON for the fast path (~22GB resident, native fp8 matmul).
- `_fp8` — smaller download; **always upcasts to bf16 at load**, so it saves
  disk, not time. It CANNOT be paired with `fp8_scaled_mm` / `fp8_transformer`:
  those toggles quantize FROM bf16 themselves and the loader raises ValueError
  on an fp8 source file. The fast path is the bf16 file + `fp8_scaled_mm`.
- `_e50` — the half-Echo variant; better for talking heads, less robust on
  long runs.
- GGUF (DiT-only) + the 9GB VAE/vocoder/connector companion for low-RAM rigs.

**Generation:**
- `video_fps` **24** (§0 — non-negotiable for dialogue).
- `num_frames` 241 for 10s shots; ceiling **1441** (60s single take). Long
  pieces = more shots, not longer shots, unless the piece is one continuous
  monologue.
- `enable_audio_memory=True`, `memory_max_size` 5 (3-5 for dialogue-heavy
  lip-sync; 7 is the trained ceiling), `num_fix_frames=3`,
  `head_trim_frames=14`, `decode_tiling=auto`.
- `sequential_offload` only when the DiT cannot fit; `resident_blocks` maxed
  otherwise.
- LoRA stack: `ltx23_accent_american_v2_rank32` @1.0 (audio branch) +
  `ltx23_surfaces_v1` @1.0 (video branch, always-on material realism, no
  trigger word). They cannot interfere — disjoint tensor families.
- `temporal_upscale` 2x optional: doubles each shot's frame rate after
  sampling (~48fps masters) using the LTX temporal latent upsampler. Audio
  untouched, render clock still 24. Good on motion; **skip for dialogue
  close-ups and found-footage looks** — it softens plosive articulation.
- Resolution ladder: 960×544 fast lane (non-character / liminal, on-genre for
  VHS softness), 1344×768 mid, 1536×864 for faces and teeth, 1920×1088 slow.
- Text encoder: any of the gemma-3-12b builds; the encoder does NOT affect
  accent (A/B'd against four builds during the accent hunt — accents moved
  only with fps).

**Evidence hygiene:** do not run LatentSyncWrapper in a session with JoyEcho
renders — its node sets process-wide TF32 and a 0.8 memory cap that persist
for the whole process. It contaminated a day of accent evidence on 2026-07-21.

## 8. Prompt Studio integration

- **Generator**: `G:\Prompt Studio\rift_joyecho_generator.py` — brief → shot
  map → self-contained per-shot drafts (a COPY of this doctrine is embedded as
  its system prompt — re-synced 2026-07-30 for the 24fps word budget and the
  accent recipe; it does not read this file at runtime, so any future change
  here must be mirrored there and in the validator's rubric) → code-level byte-identity
  unification → per-shot validate/repair loop → `{"prompts":[...]}` .json.
- **Validator**: `rift_doctrine_validator.py` auto-detects multishot JSON and
  switches to the JoyEcho rule set: cross-shot `identity-drift` (ERROR) /
  `identity-missing` (WARN) checks plus a multishot LLM rubric (camera-lock,
  self-contained, audio-fill, black-mid-line).
- **Factory MCP tool**: `generate_joyecho_script` (fire-and-forget,
  background) in `rift_factory_mcp.py`; mirrored in the studio agent, which
  also gained `read_doc('joyecho_doctrine')` → this file.
- Z-Image still-prompt and single-clip LTX targets are unchanged.
