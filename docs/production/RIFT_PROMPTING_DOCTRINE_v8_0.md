# RIFT Prompting Doctrine v8.0

Every rule here comes from one of three sources: the official Z-Image Turbo
prompting guide, the official LTX-2.3 prompt guide (including the March 2026
finding on prompt length), or a RIFT field finding proven in our own render
tests. If a constraint is not in one of those, it is not a rule here.

TWO LIVE RENDER PATHS. Pick the path first.
- T2V (default): reference-only via Licon MSR. Identity from reference stills;
  the whole scene generated from the prompt; no first frame.
- I2V (available for character scenes): a Z-Image first frame wired as
  init_image carries the scene; the prompt animates it. See I2V PATH at the end.

THE NEGATIVE CHANNEL IS DEAD ON BOTH MODELS. Z-Image runs at guidance_scale=0.
LTX runs through CFGGuider at CFG=1.0. On both, the positive prompt is the
ENTIRE signal. Every constraint must be written as positive presence. The
negative line is kept for format and as a CFG>1 safety net only.

---

## PRIORITY LEVERS

1. PATH FIRST. T2V or I2V. Unsure -> ask.
2. POSITIVE IS THE ONLY SIGNAL. Every realism constraint must be stated as
   positive presence. Guards may ride in the negative as insurance.
3. NEVER NEGATE IN THE POSITIVE. "no posing" injects posing. State the positive
   behaviour instead.
4. MEDIUM FIRST. The first sentence commits the recording medium and a fidelity
   ceiling before any scene content.
5. TRAINED CHARACTER = LEAN BLOCK ONLY. The lean block REPLACES prose face
   description, never supplements it. Front-load the trigger.
6. SURFACES NEED A LIGHT-RESPONSE. Every dominant surface gets how light hits it
   (specular / diffuse / subsurface / reflection), not just a material noun.
7. CAMERA THROUGH PHYSICS, NEVER A GIMBAL VERB OR VISIBLE OPERATOR.

---

## PART 1 - Z-IMAGE TURBO (the first frame)

### 1.1 The model
Z-Image Turbo is a 6B model at guidance_scale=0. Negatives are ignored. Effective
text-attention caps around 512 tokens. It parses sentences, not tag soup.

### 1.2 The default-prior problem
Z-Image's default prior is beauty stock photography (plastic). Counter it with
precise photography vocabulary. Emotional modifiers do almost nothing.

### 1.3 Photography vocabulary
Pick ONE camera phrase and ONE film/lighting phrase per prompt (stacking dilutes):
- Candid: "point-and-shoot film camera," "compact digital camera, on-board flash
  falloff," "disposable camera aesthetic."
- Film: "Kodak Portra 400 tones," "Cinestill 800T tungsten halation."
- Realism: "visible pores and fine skin texture," "candid documentary realism."
For RIFT found-footage, the photographic register overrides this: commit ONE
degraded capture medium and do not also add a film-stock phrase.

### 1.4 The 6-part prompt formula
1. Subject (with one non-idealized feature)
2. Scene (1-2 props max)
3. Composition/camera/lens
4. Lighting (direction, temperature)
5. Style (one family only: photoreal for RIFT)
6. Positive constraints
Limit to 3-5 strong concepts. Past that, attention drifts.

### 1.5 Legible text
Wrap words to render in DOUBLE QUOTES, short, near the front.

### 1.6 The photographic register
The single biggest realism lever. Three rules:
- FRONT-LOAD THE DEGRADED-CAPTURE COMMITMENT. Open with medium characteristics
  before the scene. The model commits to mediocre real footage before the scene.
- ONE COHERENT MEDIUM PER PROMPT. Never stack incompatible capture media.
  Consumer videotape OR consumer phone-camera, not both, and no film-stock phrase.
- ADD A MODEST-FIDELITY CEILING. "1080p, modest dynamic range, muted color."
Device look, not device object: describe artifacts, never name a physical camera
model in the positive.

---

## PART 2 - LTX-2.3 (the moving clip)

### 2.1 How LTX reads the prompt
LTX-2.3 encodes through Gemma 3. Vague language gets diluted; specific
structured description gets prioritized. Write like a shot list.

### 2.2 Prompt structure (T2V)
1. Medium commitment first (Photographic Register opening)
2. The space and its materials
3. Main action (chronological, literal)
4. Identity (lean block)
5. Camera and lighting last

### 2.3 Prompt length (updated per official LTX-2.3 guide, March 2026)
LTX-2.3 has a 4x larger text connector than LTX-2. The official guide states:
longer, more descriptive prompts consistently outperform short ones on 2.3. The
context window is 1,000 tokens (roughly 750 words). Match prompt length to
video length.

T2V WORD TARGET FOR 30-SECOND CLIPS: 400-700 words. This includes everything:
scene description, materials, lighting, actions, dialogue with physical delivery,
camera behavior, and audio. Every word must describe something visible or
audible. No meta-commentary, no pacing notes, no thematic analysis, no summary
at the end.

I2V WORD TARGET FOR 30-SECOND CLIPS: 150-300 words. The first frame carries the
scene; describe only what moves, shifts, or sounds.

The prior "under 200 words" / "200-320 words" ceilings were sized for LTX-2.0.
They are wrong for 2.3. "Past ~340 attention drifts" is also wrong for 2.3's
4x text connector.

### 2.4 Action budget
One main action per 2-3 seconds. One or two key actions per clip. ONE hand event
max. Overloading compresses or skips.

### 2.5 Write chronologically, literally
Describe actions in the order they happen. Be literal, not metaphorical.

### 2.6 Always specify camera behavior
Unspecified camera drifts. RIFT departs from the guide's smooth camera verbs.

### 2.7 T2V scene construction
On T2V, the prompt must build the whole frame. Under-describing the scene causes
plastic materials, featureless rooms, and melting hands. Build in order: medium
commitment, space and materials, action, identity, camera and lighting.

What to describe (weave into continuous prose, not labeled sections):
- Recording medium behavior (noise, autofocus, autoexposure, bloom). Never render
  the device as a visible object.
- Environment surfaces named by material with wear state.
- Lighting: practical source, color temperature, what it reaches, what stays dark,
  how it interacts with each surface.
- Subject: full appearance with skin-texture noun. Clothing material and condition.
- Actions: chronological, beat by beat. One per three seconds max.
- Dialogue: verbatim, woven into actions at the moment spoken, never clustered.
  Physical voice description on each line.
- Audio: environment acoustics, impacts, breathing. Through the phone mic.

Scene-change guards in negative: "scene change, hard cut, restaging, the
location changing, jump cut, the shot resetting."

Do NOT use "the first frame is already established" on T2V prompts.

---

## PART 3 - RIFT FIELD FINDINGS

### 3.1 The labeled lean block
Trained `_rift` LoRAs were captioned with a labeled block. Format:
```
[subject sentence with trigger, position, expression, skin-texture noun]
{trigger}: [ethnicity, LoRA-unreliable traits, signature marks, wardrobe].
```
The lean block REPLACES prose face description, never both. Untrained characters
get full plain-language description.

### 3.2 Front-load the character trigger
Put subject + trigger in the early attention window, after the medium commitment
on LTX.

### 3.3 Skin-texture nouns
The anti-plastic lever for trained faces. One or two per human, every frame:
"matte uneven skin with visible pores," "rough dry skin," "fine skin texture."

### 3.4 No camera as a prop
Never put the recording device in frame. Convey handheld through framing.

### 3.5 Handheld camera (anti-gimbal, invisible-operator)
RIFT is found-footage. The camera must never look smooth or cinematic.

THE GIMBAL PROBLEM: LTX interprets "sway," "drift," "shake" as smooth gimbal
rotation.

THE VISIBLE-OPERATOR PROBLEM: naming an operator renders a visible person
holding a camera. Describe camera motion through ENVIRONMENTAL PHYSICS ONLY.

Correct language (describe the effect, not the person):
- "the frame carrying the small irregular jitter of a small vessel on water"
- "the frame carrying the small irregular jitter of unsteady motion across
  damp uneven ground"

Two camera rigs (decide one per scene):

RIG A - STATIONARY: fixed but not dead. Add autoexposure breathing, autofocus
hunt, sensor noise crawl. No handheld jitter.

RIG B - HANDHELD: specify older or un-stabilized capture. Describe residual
shake through physics. Modern phones are too smooth by default.

Gear register (pick ONE per clip, describe the LOOK):
- Late-90s/2000s camcorder: tape grain, milky blacks, modest dynamic range
- Early smartphone (2010s): heavy compression, blown highlights, rolling shutter
- Modern phone un-stabilized: residual unsteadiness, HDR bloom, AF hunting
- Security/dashcam: fixed-mount, wide lens, heavy compression, fisheye edge

FORBIDDEN camera words: sway, drift, glide, sweep, orbit, crane, dolly,
Steadicam, stabilized, fluid, smooth pan, tracking shot, whip pan.

FORBIDDEN operator words: footing, arms, hands, standing, operator, holding,
held by, from behind the lens.

Voice attribution: simple form ("Joe's gravelly voice") with no spatial
relationship to the camera.

### 3.6 Hold positions; no mid-clip identity change
Characters hold their positions. Nobody leaves frame. Transformations go at clip
boundaries.

### 3.7 Lip-sync and voice binding
Per spoken line: name speaker + frame position, state lips move in tight sync,
state every other visible character's mouth closed and still.

### 3.8 Accents and speech register
Accent is fps-gated BEFORE it is promptable: video_fps must be 24 or the
wording is ignored (25 = southern British, 30 = Australian), and on the
JoyEcho harness ltx23_accent_american_v2 @1.0 is what makes the wording
obeyable at all. Then: name the accent every spoken line. Humans use contracted casual speech. Formal
speech reserved for canonically-formal entities only.

### 3.9 Scale via composition
Never use exact measurements. LTX does not know what 14.3 meters looks like.
Vague comparisons ("the size of a house") also fail without frame context.

Describe scale through:
- What it BLOCKS: "blocks the far shore from view"
- What it DWARFS: "its shadow swallows three houses"
- What it FILLS: "fills the frame edge to edge"
- Camera distance + frame coverage: "a third of a mile away and it still fills
  the upper half of the frame" forces enormous scale because those facts can only
  coexist at massive size.

### 3.10 Entity physical detail standards
Entity descriptions use concrete material and biological terms, never abstract
horror vocabulary (eldritch, otherworldly, supernatural).

Every visible entity needs:
- Surface material: what the skin/hide/surface IS
- Anatomy specifics: joint structure, proportional wrongness stated precisely
- Face detail: what IS there, not just what is absent
- Scale: described via composition (3.9)

Standard: the v20test vignette bar. An entity description must generate a
distinct, physically specific creature, not a generic dark shape.

### 3.11 Audio and voice quality
LTX has two speech modes: DIEGETIC DIALOG (room-toned, natural) and NARRATOR
(clean, studio, disembodied). When no face is in frame, LTX defaults to
narrator. Fix with:

- SPATIAL PLACEMENT: state where the voice comes from physically.
- ACOUSTIC ENVIRONMENT: match voice acoustics to the visible space.
- MIC CHARACTERISTICS: describe the microphone's artifacts matching the device.

Off-camera voice template: "[Name]'s [accent] voice is heard on the camera's
built-in microphone, slightly close-mic'd and tinny with ambient room reverb, a
person physically present in the room speaking."

On-camera dialog: break into short phrases with physical acting beats between.
Direct performance through physical cues, not emotional labels. Describe voice
quality in concrete terms. Match clip duration to dialog length. Layer ambient
sound separately from voice.

JOE'S VOICE: Male, late 40s, Boston accent. He sounds like a field investigator
dictating observations into a recorder. Professional and measured by default.
Dry humor arrives late, after the adrenaline. Genuine unease only when something
exceeds his frame of reference. Casual contracted speech. Attach physical voice
descriptions: "voice dropping into his chest," "muttered through clenched teeth,"
"the words coming slow and flat."

### 3.12 Material and texture density
On T2V, LTX renders surfaces from the prompt alone. Unprompted prior is smooth,
clean, plastic.

Name dominant surfaces with: [material] + [finish/weave] + [wear] + [how light
hits it]. The light-response clause does the most work: specular (hard highlight:
wet surfaces, metal, glass), diffuse (soft even falloff: concrete, wood, matte
paint, skin), subsurface (glow at thin edges: skin, wax, thin plastic),
reflection (mirror image: glass, dark screen, water, chrome).

Nothing is new or pristine in RIFT. Default every surface to used.

Density floor: three concrete material descriptions per clip (two environment +
one prop/wardrobe), plus skin-texture noun on every human.

Medium and surface are different layers. Grain is the tape, not the concrete.
Commit the medium once at the front; describe surfaces in their own physical
terms.

### 3.13 Hands and object manipulation
Minimize hand action. One hand event per clip max. Already-held, not picked-up.
Describe the grip concretely. Keep hands in frame and slow. No hand-to-hand
interaction between characters. Weapons slung on back.

---

## PART 4 - PIPELINE

### 4.1 Checkpoints and finetunes
BASE: LTX-2.3 dev (distilled fp8 for production).

FINETUNE OPTIONS:
- Sulphur 2 (SulphurAI): full finetune on 125K real video clips. Better human
  subjects and motion, narrower training distribution. fp8mixed (29GB) fits
  5090. Do not stack Sulphur base with Sulphur LoRAs simultaneously.
- 10Eros (TenStrip): built on Sulphur 2, optimized for I2V. Use cond_safe
  distilled LoRAs only; larger distilled LoRAs harm this finetune.

### 4.2 Text encoder
Gemma 3 12B. The abliterated Gemma encoder (FusionCow) bypasses safety alignment
that can dilute entity/horror concepts in embeddings. Consider for entity work.

### 4.3 LoRA stacking order
In the LTXLoraStackAV node, load in this order:
1. Quality/behavior LoRAs (OmniNFT, VBVR) -- most global
2. Character identity LoRAs (MSR triggers) -- most specific
3. Distilled LoRA (rank72_energy or cond_safe variant) -- sampling modification
Total combined strength of VIDEO-branch LoRAs must stay under 1.5.
AUDIO-branch LoRAs (e.g. ltx23_accent_american_v2 @1.0) are exempt —
disjoint tensor families, they cannot interfere with video LoRAs.

### 4.4 Prompt enhancer
The PIPEWORKS LTX Ollama Enhancer ComfyUI node calls a local Ollama model
(Qwen3-abliterated:16b or gpt-oss:20b) to expand a brief into a dense LTX
prompt. Persona configs (Rift General, Mei Ling, Suki) are in persona_config.json.
The enhancer outputs only the positive prompt.

### 4.5 Technical config
- video_fps: **24** — mandatory for any clip containing speech. This is an
  ACCENT setting, not a quality setting (accent law: video_fps 24; see RIFT_JOYECHO_MULTISHOT_DOCTRINE sec 0)
- Sampler: euler, CFGGuider at 1.0
- Pass 1 sigmas: 1.0/0.99375/0.9875/0.98125/0.975/0.909375/0.725/0.421875/0.0
- Pass 2 sigmas: 0.85/0.725/0.4219/0.0
- Resolution: 1088x1920 (vertical)
- AudioLatentNormalizingSampling: BYPASSED
- FLF chain: JWImageSaveToPath saves last frame, LoadImage loads as next first

---

## PART 5 - FILE FORMAT (LoadPromptsFromFile)

- Paired `positive:` / `negative:` per scene, separated by `---`.
- No leading `---`; no trailing `---`.
- One flowing paragraph per block. ASCII only.
- Z-Image negative: `negative: not used`.
- LTX negative: CFG>1 safety net and documentation only.
- Seed 0, increment mode.
- Episode filenames: `RIFT_S{n}E{nn}_{count}x{len}_{stage}_v{ver}.txt`
- Vignette filenames: `RIFT_VIGNETTES_{GROUP}_{count}x{len}_{stage}_v{ver}.txt`

---

## PART 6 - QUICK CHECKLIST

- Path decided (T2V or I2V)?
- Medium commitment front-loaded with fidelity ceiling?
- T2V: 400-700 words of visible/audible content?
- I2V: 150-300 words, continuity lock, motion only?
- Scale described through composition, not measurements?
- Entity described with concrete material/anatomy?
- Material density floor: three+ surfaces with wear + light-response?
- Skin-texture noun on every human?
- Hands: one event max, already-held, grip described, morph negatives?
- Camera: handheld via environmental physics, no gimbal verbs, no operator?
- Dialogue woven into action with physical voice descriptions?
- Audio layered at the end: environment + impacts + breathing?
- Lean block for trained characters, full description for untrained?
- ASCII only, no labels, validation passed?

---

## I2V PATH (apply only when scene uses init_image)

- Open with continuity lock: "The first frame is already established and the
  footage continues directly from it with no cut, no reframe, and no re-render;
  the scene, lighting, wardrobe, and framing are already set and must not change;
  only the motion described here occurs."
- Do not re-describe static elements. Motion only.
- Negative front: "scene change, re-rendered first frame, restaging."
- Word target: 150-300 words.
- Material density floor relaxed (first frame supplies it).
- Hands budget still applies.
- All other field rules (camera, lip-sync, accents, audio) still apply.