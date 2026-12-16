# RIFT Realism Prompting Addendum v1.0

Status: ADDENDUM to Prompting Doctrine v8.0 (+ v9 deltas in HANDOFF 2026-07-05).
Scope: PHOTOREALISM ONLY - how to make LTX 2.3 finals read as camera footage
instead of CGI/plastic. This doc does NOT cover story structure, hooks, pacing,
or event placement (open questions; see "What this doc does NOT claim" below).
Origin: community-method A/B ordered by operator 2026-07-07 after doctrine-styled
gazebo prompts rendered CGI-looking. Verified against renders 00376, 00385, and
draft 00838 (tandem-reviewed: own frames + Gemini). Sources at bottom.

## Verified results this method produced

- 00376 (no humans): "highly photographic... leagues ahead of typical AI plastic
  look", zero warping over a 30s dolly (Gemini), confirmed by frame inspection.
- 00385 (full scene: approach, dialogue, door event): publishable on first render.
- 00838 draft (on-screen man, face visible): natural-reading skin, 4/5 scripted
  beats executed, dialogue clean.

## The method

### 1. Prompt shape (LTX / video side)
- ONE flowing paragraph, present tense, 120-190 words for 30s. No beat blocks,
  no lists, no line breaks.
- Ordering: subject + continuous action -> environment -> camera -> lighting ->
  audio -> "Over time, ..." temporal closer. Action before vibes, camera before
  aesthetics, style after physics.
- Sanity test: "if a real camera operator could execute your description without
  follow-up questions, the model usually behaves."
- Real cinematography vocabulary, stated explicitly: shot size, movement verb
  (dolly/track/glide/hold), speed, height. Never assume the model infers camera.
- Emotion via observable physical cues only ("shoulders drop an inch"), never
  emotion labels ("sad", "terrified").
- Temporal connectors carry sequencing: as / then / while / before / when.

### 2. Camera realism (the big doctrine delta)
- DO NOT prompt chaotic handheld / shaky cam. Community consensus: it causes
  warping. VERIFIED BONUS: prompt "slow steady dolly" or "handheld at a slow
  walk, steady" and LTX adds natural hand-tremor, sway, and footstep bob ON ITS
  OWN (00376: prompted smooth dolly, rendered convincing handheld walk).
  Found-footage energy is free; prompting chaos buys artifacts.

### 3. Anti-plastic vocabulary (Z-Image / first-frame side)
- Context words: documentary photograph, photojournalism, street photography,
  unretouched, natural grain, candid.
- Real camera terms: focal length + aperture ("35mm lens at f/1.8"), named light
  ("sodium streetlamp glow", "flat overcast light", "golden hour").
- Imperfection texture: peeling paint, rust streaks, weathered skin, gray
  stubble, visible pores, uneven skin tones, dew, scuffed baseboards.
- BANNED (they invert): "hyper realistic", "ultra-detailed", "flawless",
  "perfect skin", "8K". Realism comes from imperfection, not superlatives.
- Describe the first frame as a PHOTOGRAPH of the opening composition; the LTX
  prompt then describes the image exactly and builds motion outward.

### 4. Audio + dialogue (works with the AutoTTS chain)
- Weave audio into the same paragraph: ambient bed, foley tied to actions,
  dialogue in STRAIGHT DOUBLE QUOTES with vocal traits ("says in a clear low
  voice, tense"). The RIFTDialogTTS extractor regex keys on "..." - single
  quotes or paraphrase = no TTS.
- Verified: one line per scene renders clean and naturally (00385, 00838).
- Audio ENVELOPE adherence is weak: prompted fades/stops/one-shot sounds often
  render as constant beds (00376: birdsong never thinned; crickets faded early
  in 00385 instead of cutting late). Write the bed you can live with for the
  full 30s; treat envelope moves as a bonus, not a promise.

### 5. Render-side constraints that masquerade as prompt problems
- Canvas dims must be divisible by 64 when the x1.5 latent upscaler is in the
  path (odd latent counts fabricate a ~16px edge band; see handoff 2026-07-05
  right-edge entry). 544 is ILLEGAL; 512/576/768/1344 are fine.
- Sequence-end corruption/freeze was the v1.0 upscaler model, fixed by
  rift_ltx_padded_upsampler.py - do not re-add "ending" prompt hacks for it.
- **video_fps is an ACCENT setting, not a quality setting.** 24 = General
  American, 25 = southern British, 30 = broad Australian, and off-24 fps
  OVERRIDES accent wording in the prompt entirely (A/B verified 2026-07-30,
  identical text and seed, blind phonetic review). The textbook member of this
  section's class: a render widget that presents as a prompting failure and
  cost a week of prompt rewrites before it was found. Full story:
  RIFT_JOYECHO_MULTISHOT_DOCTRINE sec 0.

## What this doc does NOT claim
- That events/pacing are solved: where an event sits in the paragraph ("Over
  time" closer vs mid-clip trigger) is UNTESTED (candidate #10 retracted -
  the apparent failure was a graph mis-wire, not the prompt).
- That this replaces doctrine: lore, hooks, character DNA, trigger words,
  compliance rules, and file format contract all still come from doctrine v8/v9.
- Multi-beat sequencing fidelity: draft 00838 hit 4/5 beats; sample size tiny.

## Sources (community, non-official, per operator instruction)
- Stoke McToke, "The Cinematic LTX-2 Video Prompting Guide"
  (stokemctoke.com/the-cinematic-ltx-2-video-prompting-guide/) - ordering rule.
- dev.to gary_yan, "LTX-2 Prompting Guide" - single paragraph, six elements,
  present tense, avoid chaotic handheld, physical-cue emotion.
- RunDiffusion "LTX-2 Prompt Guide" - explicit camera, observable traits, i2v
  "describe the image exactly then build outward".
- Andy H. Tu, "Fixing Plastic AI Skin" (andyhtu.com) - anti-plastic vocabulary,
  imperfection texture, banned superlatives.

## 6. Z-IMAGE PLASTIC-SKIN FIX (verified on-rig 2026-07-08)

Symptom: a Z-Image first frame renders airbrushed/poreless/glossy despite anti-plastic
positive vocabulary. Verified fix, in priority order:

1. DROP THE CHARACTER LoRA STRENGTH to ~0.65-0.75. This is the dominant lever. The
   RIFT character LoRAs (zara_rift, and by inference alana/marcus/clara/etc.) are
   trained on clean renders and drag skin toward smooth at high strength - the same
   failure the bible flags for Glyph ("clean-render training data drags the whole
   environment into CGI at high strength; run at 0.6-0.75"). Confirmed: zara_rift at
   ~1.0 rendered plastic; at 0.70 with the strengthened prompt below the skin gained
   real pores, matte finish, under-eye texture, natural hands. No prompt wording fully
   beats a LoRA running near 1.0. Apply ~0.7 to EVERY character LoRA, not just Glyph.

2. STRENGTHEN THE POSITIVE IMPERFECTION BLOCK far past "visible pores and natural
   blemishes." Working block (tune per character/age): "completely matte non-glossy
   finish, visible enlarged pores across the nose and cheeks, faint small blemishes and
   mild acne on the forehead and chin, a light oily shine on the T-zone only, fine peach
   fuzz along the jaw, faint natural under-eye shadows, slightly dry lips, no makeup, no
   retouching." For a child, drop pores/acne/oily and use "soft matte finish, fine
   baby-hair fuzz at the hairline, natural childhood unevenness" (never weather a minor).

3. NAME A CONCRETE CONSUMER CAPTURE DEVICE in the anchor: "shot on an older smartphone
   front camera in low light, soft consumer-grade low-light image with visible luminance
   noise and slight sensor smear." Grounds the render in a real cheap sensor.

REJECTED (from the community Medium "Z-Image Prompt Mastery" article, tested against our
rig data and NOT adopted): "8K", "hyper-detailed", "incredibly detailed", "award-winning
photography". The article recommends these for realism; our own renders (this doc's
banned-superlatives list, sec 3) show they INVERT and produce the exact plastic look.
Its negative-prompt advice is also inert for us (Z-Image Turbo at guidance_scale=0 ignores
negatives). That article is written for base Z-Image with a CFG branch, not Turbo - do
not port its superlative or negative-prompt guidance into RIFT prompts.

## 7. ENVIRONMENT SURFACE DETAIL (Z-Image first-frame side; community-confirmed 2026-07-08)

The miss that prompted this: subjects were richly textured while GROUNDS/SURFACES stayed
generic ("mud", "back road", "floor") -- and Z-Image rendered them flat and plastic.
Z-Image is "unopinionated": it renders exactly the materials you NAME and defaults to a
clean, textureless commercial look for anything left generic. This is a first-frame
authoring job -- LTX 2.3's I2V re-injects the first frame at strength 1.0 and its VAE
preserves texture, so rich surface detail authored in the Z-Image still carries into the
video for free. Author it in the Z-Image prompt.

- NAME EACH MATERIAL AS ITS OWN CONCRETE NOUN + CONDITION. Never one umbrella word.
  Not "mud/ground" -> "cracked wet asphalt, gravel, matted weeds pushing through the seams,
  oily puddles catching the light, rust-streaked concrete, scattered leaf litter and grit."
  The CONDITION word (cracked / wet / matted / rusted / grimy / scuffed / weathered) is
  load-bearing -- it is what pulls the render off the clean default.
- STACK A PARTICULATE / ATMOSPHERE LAYER where it fits: dust, haze, drifting motes, damp
  air, grit, humidity. Grit is to environments what pores are to skin.
- The NAMED CAPTURE DEVICE doubles as a texture multiplier -- our found-footage devices
  (smartphone, dashcam, CCTV, baby monitor, trail cam, body cam) already do this; keep
  naming them.
- SUPERLATIVES STILL BANNED (8K / hyperdetailed / ultra-detailed) -- they invert to plastic
  for surfaces exactly as for skin. Detail comes from concrete material nouns + camera/
  film-stock vocabulary, never from quality labels.
- DON'T OVERLOAD: 3-5 strong environment nouns per frame beats ten. Pick the surfaces the
  shot actually shows and describe those well.

## 8. DIEGETIC LEGIBLE TEXT (Z-Image renders it -- use double quotes)

The other miss: signs rendered as garbled lettering because the words were never given.
Z-Image reliably renders in-image text when the EXACT words are in DOUBLE QUOTES. This is
separate from and does NOT violate the found-footage subtitle/caption ban -- that ban is
about editorial overlays. Diegetic in-world text (signs, banners, storefronts, uniforms,
product labels, screens, a real camera timestamp) is part of the world and should be
SPECIFIED, not left to garble.

- PUT THE EXACT WORDS IN DOUBLE QUOTES: a metal sign that reads "NO TRESPASSING"; a
  storefront reading "BAIT & TACKLE"; a gym banner reading "GO RENDERS". The quoted literal
  is the mechanism; the "sign reads..." framing is optional flavor.
- KEEP IT SHORT: <=5 words per line, <=6-8 words total on-image. Short words (4-8 letters)
  render ~80-90% clean; beyond ~5 words the failure rate climbs (missing or swapped letters).
  English > other scripts. Simple bold serif/sans fonts beat decorative ones.
- STATE PLACEMENT + TYPE in plain words: "in weathered black capitals", "a small window
  decal below reading 'OPEN'".
- PUT TEXT EARLY in the prompt (text attention is strongest in the first ~512 tokens).
- Proven on-rig: "STATIC SAINTS" on Zara's tee rendered crisp and legible (final 00429).

## 9. PROMPT STRUCTURE (community-confirmed, aligns with existing doctrine)

- Natural-language descriptive PROSE, not tag/keyword lists. Write like a director.
- 3-5 strong visual concepts; attention drifts past ~75-100 effective tokens even though
  the window is 512-1024. Descriptive but disciplined.
- Ordering: Subject (+ any quoted text) -> environment/surface -> composition (angle, lens)
  -> lighting (direction + color temp) -> style (one family) -> positive constraints last.
- Negatives are inert at Z-Image gs=0: state PRESENCE not absence ("sharp focus", "natural
  hands with five fingers", "clean surface, no signage") -- affirmative phrasing only.

## 10. CONSUMER CAMCORDER REALISM (1999-2003 Handycam) -- researched 2026-08-07

Full doctrine: `RIFT_CAMCORDER_DOCTRINE_v1.md`. Gated in `rift_doctrine_validator.py`
(media-stack / camcorder-hud / camcorder-artifact / camera-as-subject / aspect) and in
the H3 enhancer system prompt. Summary of the load-bearing facts:

- **Never stack tape and film.** "Hi8 sensor noise, 35mm film grain" was in 44 of 46
  DEAD AIR scenes and is physically incoherent -- tape has no film grain. Section 3's
  no-media-stacking rule already said this; the H3 path had drifted off it.
- **THE signature artifact is CCD vertical smear**, not grain: a hard vertical band of
  white running top edge to bottom edge straight through any bright point (bare bulb,
  candle, chrome glint, CRT, headlights). Name it whenever a bright source is in frame.
  **Comet tails are a pre-CCD *tube* artifact and are always wrong here** -- camcorders
  smear vertically, not horizontally.
- **Pick one format stack.** Hi8 = soft-ish luma with VHS-grade smeary colour, bottom-edge
  head-switching hash, dropout dashes, tracking bands. Digital8/MiniDV = *clean* tape
  (~1 dropout/hour), soft because the sensor is tiny, red edges breaking into blocky
  stair-steps. Digital tape fails into frozen blocks, never snow. Mixing them is the tell.
- **These cameras were soft at the sensor** (~200-400k effective pixels into a 720x480
  frame). No pore-level skin, no fabric weave, no individual hairs, even in daylight.
  Combined with aggressive edge sharpening you get a soft picture with thin bright
  outlines along edges -- that contradiction is the look.
- **No recording indicators, ever.** Sony's manual: *"The indicators are not recorded on
  tape."* No REC dot, battery, tape icon, counter. The burned-in REC dot is a
  smartphone-era anachronism and is the most common tell in the aesthetic.
- **Date stamp rule.** Analog Hi8 could burn in date/time, and factory-default AUTO DATE
  showed it for the **first ten seconds of a take, then removed it** ("JUL 4 2001" /
  "5:30:00PM"). Digital8/MiniDV *cannot* superimpose at all. A permanent corner timestamp
  on a "MiniDV" clip is a continuity error unless a VHS dub is part of the fiction.
- **4:3, letterboxed inside vertical delivery.** Not "vertical camcorder footage."
- **The operator is heard, never seen or described.** Describing them renders a
  third-person shot of somebody holding a camcorder. Same for "the camera" as a sentence
  subject -- write what the tape shows.
- **NightShot only in true darkness**: ~3 m of reach then absolute black, no other light
  source in frame (iris forced open), highlights washing toward *white* not saturated
  green, focus pulsing, retinal eyeshine. Never a circular goggle vignette -- that is an
  image intensifier, a different device. Note Blair Witch and Paranormal Activity contain
  no night vision at all; that association is retro-fitted from ghost-hunting TV.
- **Degradation is episodic, not constant.** Real tape is mostly watchable. Let it fail
  when the wrong thing is near; uniform artifacting reads as a filter.

Changelog: v1.0 2026-07-07 - initial, from community A/B session.
v1.1 2026-07-08 - added Section 6 (Z-Image plastic-skin fix): LoRA strength ~0.7 is the
dominant lever, plus strengthened imperfection block and named consumer device; recorded
rejection of the Medium article's superlative/negative advice as rig-contradicted.
v1.2 2026-08-07 - added Section 10 (consumer camcorder realism) from genre + Handycam
research; mirrored into RIFT_CAMCORDER_DOCTRINE_v1.md, the H3 enhancer system prompt,
rift_batch_generator.py Z_SYS, and rift_doctrine_validator.py gates.
