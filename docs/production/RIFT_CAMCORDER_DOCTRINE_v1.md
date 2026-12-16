# RIFT CAMCORDER DOCTRINE v1
### Writing found-footage prompts that read as a real 1999-2003 home movie

Replaces the style guidance at `LLMENHANCE_SYSTEM_PROMPT_H3.txt:18`.
Sourced from genre research (Local 58, Mandela Catalogue, Kane Pixels, Skinamarink,
Blair Witch, [REC]) and Sony Handycam service/manual documentation. 2026-08-07.

---

## 0. THE GOVERNING IDEA

The camera is not an **object** in the world — but it IS the grammatical
subject of **motion** sentences. These are two different rules, and conflating
them broke prompts in both directions (2026-08 reconciliation vs the official
MiniMax guide, VIDEO_PROMPT_WRITING_GUIDE_base_en.md §4.3):

**(a) Motion sentences use the official trained grammar, verbatim.** H3 was
trained on "The camera <motion-verb> ..." — `The camera pushes in with small
amplitude at slow speed`, `The camera pans right`, `The camera holds a static
shot`, `The camera shakes slightly`. This phrasing is a control token, exactly
like the voiceover formula: paraphrasing it into painterly prose ("the aisle
swings closer in uneven strides") *weakens* motion control. Keep the official
sentences and let the WORLD around them carry the found-footage texture.

**(b) The camera as a THING is forbidden.** Its brand or model in the action
lines, the operator described holding it, a character handling it as a prop,
"she looks into the lens" as an object in space — any of these makes the model
render a third-person shot of somebody filming, and the illusion is gone.

    WRONG  He steadies the Sony Handycam against his chest. The operator
           lifts the camera over the shelf. She reaches toward the lens.
    RIGHT  The camera pushes in at slow speed on the cardboard sign, the
           frame bobbing with each step, letters softening and snapping back
           as focus hunts. A breath catches, close to the microphone.

The operator is **heard, never seen and never described.** Breath, footsteps,
voice, a hand entering frame — yes. A body, a face, an age, a description — no.
The moment the prompt describes the operator, the model renders a third-person
shot of somebody holding a camcorder, and the illusion is gone.

---

## 1. PICK THE GENRE FIRST. IT DECIDES WHETHER AN OPERATOR EXISTS.

> **Found footage is overheard. Analog horror is addressed.**

| | Found footage | Analog horror | Ambient horror |
|---|---|---|---|
| Who made this | a person, for their own reasons | an institution, **for you** | nobody |
| Operator | **yes** — breath, voice, late reactions | **none** | **none** |
| Camera | handheld, motivated | studio / tripod / security / off-air | furniture: fixed, or slow drift |
| Address | you are overhearing | second person, imperative | you are simply present |
| Horror lives in | what happens on the tape | the corruption of the transmission | the place and the elapsed time |

**Never mix two of these inside one scene** unless the mixing is itself the
event. A supermarket PA making an addressed announcement *and* a breathing
operator is two grammars in one shot — pick one. If the horror is a broadcast
speaking to the viewer, nobody is holding the camera.

Series-level mixing is correct and good; shot-level mixing is the tell.

---

## 2. ONE BLOCK = ONE CONTINUOUS TAKE

A camcorder records until someone presses stop. **No cuts inside a block.**
`[Shot 2] At 00:06.500, the shot cuts to a close-up` is television grammar and
it is the single largest reason generated footage stops reading as a home movie.

Use one `[Shot 1]` per block. Move the camera, or let the world move. If a
scene genuinely needs a break, that break happens **between** blocks and is a
tape stop/start — see §4 crash record.

The slow, boring stretch before anything happens is not filler. It is the
instrument: it establishes what correct looks like so the wrong thing is
legible. Skinamarink holds 20-30 seconds on nothing. Give a beat room.

---

## 3. PICK ONE ARTIFACT STACK AND STAY INSIDE IT

Analog tape and digital tape fail in completely different ways. Mixing their
artifacts is the giveaway. **Never write "Hi8" and "35mm film grain" together —
tape has no film grain.**

### Stack A — Hi8 analog camcorder (CCD-TRV series)
Sharp-ish brightness, mushy color (Hi8 is S-VHS-grade luma bolted to VHS-grade
chroma). Available: head-switching hash along the very bottom edge, brief white
dropout dashes, chroma bleeding a few pixels past the edges of saturated reds,
crawling colored dots along high-saturation borders, tracking bands rolling up
through the picture, crash-record color band at each stop/start.

### Stack B — Digital8 / MiniDV (DCR-TRV series)
**Clean tape.** Roughly one dropout per hour. Soft because the sensor is tiny,
not because the tape is bad. Available: red edges breaking into blocky
horizontal stair-steps (4:1:1 chroma), faint stair-stepping on diagonals,
shimmering speckle clinging to lettering. **No** tracking noise, **no** head
switching, **no** snow — digital tape fails into frozen blocks, never static.

### Both stacks share (it's the lens and CCD, not the tape)
- **Vertical smear** — the signature Handycam artifact: a bright point's
  highlight streaks vertically. RENDER WARNING (verified 2026-08-07): phrase it
  as a brief QUALITY, never a frame-spanning OBJECT. "A hard vertical band of
  white runs from the top edge to the bottom" rendered as a literal glowing bar
  bisecting the picture for thirty seconds. Write "the bulb's highlight streaks
  vertically for a beat" and anchor it to the moment the light crosses frame.
- **Blooming** — a bulb becomes a shapeless white blob bigger than its fixture.
- **Edge halos** — a soft image with a thin bright outline traced along
  high-contrast boundaries. Soft picture, hard edges. Very characteristic.
- **Interlace combing** — on fast movement, a swinging arm splits into
  horizontal comb teeth showing two positions at once. Motion is sampled 60×/sec,
  so panning feels fluid and "video," never filmic.
- **Chroma noise in shadows** — drifting red and green confetti in the dark
  areas, coarser than the white grain, alive and moving.
- **Softness at the sensor** — no pore-level skin, no fabric weave, no
  individual hairs. Even in bright sun. Even on MiniDV.

**NEVER: comet tails / trailing smears behind moving lights.** That is a
1960s-70s Vidicon *tube* artifact, not a CCD one. Handycams smear vertically.

### Degradation must be episodic, not constant
The most-repeated warning in the genre literature: real tape is mostly
watchable. Permanent tracking noise and constant chroma bleed read as a plugin.
Let the picture be clean, and let it fail **when the wrong thing is near.**
Correlated degradation is storytelling; uniform degradation is a filter.

---

## 4. THE THINGS THAT ARE ALWAYS WRONG

**No REC dot. No battery icon. No tape icon. No counter. No focus brackets.**
Sony's own manual states it flatly: *"The indicators are not recorded on tape."*
They exist in the viewfinder only. A burned-in red REC dot is a 2010s
smartphone/DSLR convention retro-fitted onto the 90s, and it is the most common
anachronism in this aesthetic.

**Date stamp — the rule that almost nobody gets right:**

| Fiction | What's in the picture |
|---|---|
| Hi8 CCD-TRV original | Date/time **only if the operator pressed DATE/TIME.** AUTO DATE (factory default ON) burns it in for the **first 10 seconds of a take, then it disappears.** Format: `JUL 4 2001` / `5:30:00PM` |
| Digital8 / MiniDV, direct transfer | **Nothing. Completely clean frame.** These models cannot superimpose — date/time is metadata, painted on only at playback |
| Any tape dubbed to VHS with DISPLAY on | Stamp burned in for the whole clip — but then it also carries a generation of analog decay on top |

The 10-second AUTO DATE stamp is a very strong authenticity signal and is free.
A permanent corner timestamp on a "2001 MiniDV" clip is a continuity error
unless the fiction includes a VHS dub.

**4:3, not vertical.** A period camcorder is 4:3. For vertical delivery, letter
the 4:3 frame inside 9:16 (pillarboxed, or filmed off a CRT). This reads as
*more* authentic, not less. Do not write "Vertical camcorder footage."

**Pick one year and hold it.** Not "1999-era" in block 1 and "1980s" in block 3.

---

## 5. OPERATOR BEHAVIOR

Cinematic handheld is stabilized, composed and motivated. Amateur handheld is
uncorrected on **every** axis and the operator is always reacting **late**.
"More shake" is the wrong knob — a gimbal fails only on vertical bounce, which
is why gimbal footage reads as a floating head. Amateur footage has roll drift,
tilt sag and pan overshoot at the same time.

Fix the operator's competence level in block 1 and never violate it.

- Framing drifts off-center; heads get cropped; the horizon sits three degrees
  off and **stays** off.
- A noise off-frame produces a whip pan that **overshoots**, corrects back, and
  briefly loses the subject entirely.
- Walking: vertical footstep bounce every stride, the lens sagging toward the
  floor between steps, arm swing rolling the horizon.
- Auto-exposure hunts: the room dims for half a second then blooms back up when
  the frame swings past a window. A face goes chalk-white stepping out of a
  doorway, then settles over about a second.
- Auto white balance drifts: skin sliding from orange toward sickly green-blue
  moving from lamplight to window light, correcting a beat too late.
- Autofocus hunts: the **whole frame** goes soft, pulses past sharp, comes back,
  settles. Not a subject-only rack.
- Electronic stabilizer creeps: the frame resists the first instant of a fast
  pan then slides to catch up and settles late.
- The camera gets lowered while still rolling — carpet and shoes at a canted
  angle while conversation continues off-frame at full volume.
- **Subjects know the camera is there.** A kid mugs down the lens. An adult
  glances over, goes stiff, looks away. A hand rises to cover the lens. This is
  what most decisively separates home video from drama.
- Shooting someone in front of a window means a featureless silhouette against
  blown-out white. Amateurs don't correct for this.

**Justify the camera before the horror.** Kane Pixels' Backrooms opens with the
operator shooting an ordinary, banal skit — *and then* reality fails. The camera
is never switched on because horror started; horror starts because the camera
was already on. Almost no RIFT scene currently does this. It solves found
footage's oldest problem before anyone can ask it.

---

## 6. NIGHTSHOT — ONLY IN TRUE DARKNESS, AND IT BRINGS ITS OWN GRAMMAR

Most night scenes should **not** be night vision. Blair Witch has none — its
night footage is underexposed color with a hot on-camera light falling off into
grain. Paranormal Activity has none either; the green-night-vision memory of
both films is retro-fitted from ghost-hunting TV.

When NightShot *is* used, all of the following are mandatory together:

- **Roughly 3 metres of reach, then absolute black.** Not dim — nothing. A
  bright pool on whatever is close, and a hard falloff into a void where things
  can sit unseen. This is the dread mechanic; use it.
- **No other light sources in frame.** The iris is forced wide open, so any real
  light blows out completely. A NightShot scene with working overheads is
  physically impossible.
- **Highlights wash toward white**, not toward saturated green. Camcorder IR is
  a tint over a near-grayscale image; brighter means *whiter*. Goggle green
  (saturated, circular vignette, brighter = greener) is a different device
  entirely and is wrong for a camcorder.
- Autofocus is materially worse — the frame pulses in and out and may never
  settle.
- Retinal eyeshine on anything with eyes.

Note: the green cast is a Sony processing choice, not a property of infrared —
the raw signal is red-dominant and Sony scales the channels. Treat green as a
deliberate stylistic call, not a documentary fact.

---

## 7. AUDIO

The microphone is bolted to the same plastic shell as the tape transport, the
zoom motor and the autofocus motor. That single fact generates every defect.

- **AGC pumping** — the most recognizable tell. Room hiss swells up during
  silences then ducks hard the instant anyone speaks. A shout and a whisper
  arrive at the same loudness.
- **The operator is 20-25 dB louder than everyone else** — mouth inches behind
  the mic, subject fifteen feet away. Operator booming and slightly clipped;
  everyone else thin, distant, swimming in room tone.
- Distant voices arrive hollow and swimmy with hard slap off the walls.
- Thin boxy midrange, no low end, soft top. Hi8 consumer decks are **mono**;
  Digital8/MiniDV are stereo but very narrow.
- Faint continuous tape-transport whir under everything; servo chatter whenever
  the zoom moves; handling thumps and plastic creak from fingers on the body.
- Wind is a low-frequency thump that saturates the mic and ducks everything
  underneath it.

`non_diegetic_music: N/A` always. No score, ever. Music only if a device in the
world is playing it.

---

## 8. WHAT NOT TO SHOW

- **Never the face** of the thing. Abstraction, motion blur, one to three
  seconds, partially occluded.
- **Never name or explain the source.** Naming it spoils it.
- The wrong detail should be a **substitution or an absence** — a missing door,
  different floor tiles, blank labels — not something added to frame. A monster
  is an answer; a wrong detail is an unresolvable question.
- **Do not push in on the anomaly.** The viewer must find it. Emphasis converts
  dread into a reveal and discharges it.
- No screamers. The form's whole premise is delayed low-amplitude dread; a
  jump scare spends the accumulated pressure for nothing.
- End brief, vague, interrupted.

---

## 9. THE STYLE OPENING — DIRECTION, NOT A TEMPLATE

**There is no house sentence.** An earlier draft of this doctrine shipped four
paste-ready openers; 27 of 46 scenes then opened with the byte-identical string,
which is the exact failure the doctrine was written to fix, just with better
vocabulary. Canned openers do not survive contact with a corpus.

What the opening must **establish** — phrased fresh for each scene:

1. **Aspect** — the footage is 4:3 sitting inside the vertical frame.
2. **Format and year** — one specific camcorder era, held for the whole scene.
3. **How the camera is held or placed** — in a hand, on a tripod, propped on
   furniture, left running unattended, or a screen being filmed off.
4. **Two or three artifacts that this scene will actually show**, chosen from
   §3's repertoire by what is physically in the frame.

That last point is the one that matters. Artifacts are consequences, not
decoration: a bare bulb in shot earns the vertical smear, a dim room earns the
chroma confetti, a bright evenly-lit aisle earns neither and should say
something else instead. Reciting the same three defects on every scene is how a
set ends up sounding machine-made — and it is worse than naming none, because
it teaches the reader the artifacts are wallpaper rather than evidence.

The same rule governs everything else in this document. The WRONG/RIGHT pairs
in §0, the operator behaviours in §5, the audio tells in §7 — all of those are
*ranges to draw from*, never lines to paste. Two scenes sharing a location, a
format and a mood should still not share a sentence. If a block could be pasted
into another scene unchanged, it is too generic to be doing its job.

The only things that stay literal are the ones H3 actually parses: the three
field names, `[Shot 1]`, the `<d>[English] …</d>` tags, `N/A`, and the official
camera-motion vocabulary (`Static Shot`, `Shake Slightly`, `Push In`, …). Those
are the model's language. Everything else is yours.

---

## 10. THE SHORT VERSION

1. Decide found footage / analog horror / ambient. Operator exists only in the first.
2. One continuous take per block. No internal cuts.
3. One artifact stack. Hi8 **or** MiniDV, never both. Never "film grain" on tape.
4. No REC dot, no battery, no counter — ever. Date only per §4.
5. 4:3 letterboxed into vertical. One year, held.
6. The operator is heard, never described.
7. Degradation is episodic and correlated with the threat.
8. The camera was already on before the horror started.
9. The wrong detail is a subtraction, and nobody points at it.
10. No score. No screamer. Brief, vague, interrupted.
