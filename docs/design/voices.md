# How the characters' voices are made

The Long Noon's people "talk" in mumble speech: short vowel sounds, synthesized live as each line types out. No
voice is recorded, and nothing is added to the download. Every sound is built on the spot in the browser's Web
Audio API, from two inputs: the text of the line, and a small profile for whoever is speaking.

The idea and the method follow a devlog on mumble speech the owner shared on 2026-10-30. That devlog describes
three common ways to do it:

1. a beep per letter;
2. a few grunts per character, played in a random order;
3. a sound per letter of the alphabet, played fast.

The game uses a fourth, closer to real speech: **one formant-filtered vowel per syllable, pitched by the
punctuation.**

## Where it lives

| File | What it does |
|---|---|
| `src/game/voice.ts` | Everything about the voice: the profiles (`VOICES`), the line planner (`planLine`), the synthesizer (`utter`), the typing rhythm (`pauseAfter`) |
| `src/engine/ui.ts` | The dialogue box's typewriter: one timer that shows a character, reports it (`onType`), and waits (`pace` × `speed`) |
| `src/game/sound.ts` | `Sound.voice()`: plans a line once, plays a syllable when its letter appears; the voices' own volume bus |
| `src/main.ts` | Wires them together (`ui.onType`, `ui.pace`) and applies the player's options |
| `src/game/settings.ts` | The Voices volume and the text speed |

## The pipeline at a glance

```
a line of dialogue ("Machines don't come past the ramp. Usually.")
        │
        ▼
the typewriter (ui.ts) ── shows one character, then waits pauseAfter(...) × text speed
        │  for every character shown: onType(speaker, line, index)
        ▼
Sound.voice() ── first time it sees this line: planLine(line) → a map of index → syllable
        │  is this index the start of a syllable?  no → silence.  yes ↓
        ▼
utter(audio, voicesBus, noise, voiceOf(speaker), syllable)
        │  buzz + breath → three vowel bands → tone shaping → envelope
        ▼
the Voices bus → the master volume → the speakers
```

Because each sound is triggered by its own letter appearing, the voice can never drift away from the text. Press
to finish a line early and the voice simply stops, since there are no letters left to type.

## Step 1: the typing rhythm

The typewriter is a single timer. After each character it waits a length of time that depends on that character
(`pauseAfter`). So the text has a rhythm before any sound plays, and pauses where a person would stop to breathe.

| After | Wait (× the base) |
|---|---|
| a letter or a space | 1 |
| a comma, semicolon, colon or dash, followed by a space | 3 |
| a full stop, question mark or exclamation mark, at the end of a sentence | 6 |
| the last dot of "..." | 4 |
| "…" (the single ellipsis character) | 9 |

- **The base** is 30 ms, divided by the speaker's `rate`. A chatterbox (Kit, rate 1.25) types at 24 ms a letter;
  a drawl (Abuelo Nacho, rate 0.75) at 40 ms.
- **The player's text speed** (Options) multiplies every wait: Slow ×1.6, Normal ×1, Fast ×0.5.
- **At once** shows each line whole, straight away, with no voice.

Example: Chuy's line "Machines don't come past the ramp. Usually." takes about 1.4 seconds to type.

## Step 2: reading the line

`planLine(text)` turns a line into a map from character index to syllable. It runs once per line; the result is
cached while the line types.

### Phrases

The line is split into phrases at punctuation (`, ; : — . ? ! …`). Each phrase keeps its closing marks, because
they shape its tune (step 3).

### Where a sound starts

English has roughly one vowel sound per syllable, so a sound starts **only where a group of vowels starts**:

- A vowel letter (a, e, i, o, u, y, and the accented á é í ó ú ü) starts a syllable when the letter before it is
  not a vowel.
- The letters that follow it in the same vowel group (the "ai" in SAID, the "ou" in "house") are part of the same
  sound.
- **"y" at the start of a word is a consonant** ("you", "yes", "yucca"): the vowel after it starts the sound, so
  "you" is *u*. Inside a word "y" is a vowel ("usually" ends on *i*, "they" is one *e*).
- **A silent final "e" stays silent.** A lone "e" that ends a word longer than three letters, when the word has
  already had a syllable, makes no sound. "come" gets one sound, not two.

All other letters stay quiet. That takes the voice from about 30 sounds a second (one per letter) down to about
10, the pace of fast, chatty talk. Consonants were tried as little puffs of noise in the devlog and sounded like
clicks, so vowels alone carry it.

### Which vowel

The vowel group's first letters pick one of five vowels:

| Letters | Vowel played |
|---|---|
| a | *a* (as in "father") |
| e | *e* (as in "bed") |
| i, y | *i* (as in "beet") |
| o | *o* (as in "boat") |
| u | *u* (as in "boot") |
| "oo", "ou" | *u* |
| "ee", "ea", "ie" | *i* |
| "ai", "ay", "ei" | *e* |
| "oa" | *o* |

Accents are folded away first (á → a). So the same line always sounds the same, and names take on a shape:
"Hermana Lupe" always comes out *e – a – a – u* (the final e of "Lupe" is read as silent, by the rule above).

## Step 3: the tune

Each syllable gets a pitch, a multiplier on the speaker's own pitch, from its place in its phrase and the
phrase's closing mark:

- **The fall:** through a phrase the pitch drifts down from 1.05 to 0.94, and starts again at each comma. That
  rise and drift is what makes a babble sound like sentences.
- **A question (?):** the last word of the phrase rises. Each of its syllables gets +0.12 or more, ending around
  +0.24.
- **An exclamation (!):** the phrase starts higher (1.14) and falls further (to 0.98).
- **Trailing dots (... or …):** the voice fades to about half its loudness by the end, and sinks a little.
- **A word in CAPITALS:** it's a shout, pitched ×1.22 and played ×1.55 louder.

None of this is written by hand for any line. It all comes from punctuation that was already in the dialogue.

### Worked examples

Each pitch below is the planner's real output (before the speaker's own range, step 4):

| Line | Syllables and pitch |
|---|---|
| "Machines don't come past the ramp. Usually." | *a* 1.05, *i* 1.03, *e* 1.02, *o* 1.00, *o* 0.99, *a* 0.97, *e* 0.96, *a* 0.94, then the new phrase: *u* 1.05, *u* 1.00, *i* 0.94 |
| "Kit? Where did you go?" | *i* **1.17** (the rise on "Kit?"), *e* 1.05, *i* 1.01, *u* 0.98 ("you"), *o* **1.18** (the rise on "go?") |
| "I SAID it was fine..." | *i* 1.05, *e* **1.24** and loud (the shout), then *i* 0.98, *a* 0.94, *i* 0.90, fading to under half |

## Step 4: making one sound

`utter()` builds each syllable from Web Audio nodes, then throws them away when it ends. A voice is modelled the
way a real one works: **a buzz** (the vocal folds) passed through **a tube** (the throat and mouth), which makes
some pitches louder than others. A vowel is just a shape of the tube: *a* and *i* are the same buzz with the mouth
held differently.

### 1. The buzz

An oscillator, a sawtooth by default: rich in overtones, like vocal folds. Machines use a square wave, which is
harsher and more electronic, and any voice can name its own wave (MERCY-style `sine`: too smooth to be human).

Its pitch:

```
pitch = f0 × (1 + (syllable pitch − 1) × range) × lilt × nudge
```

- **f0** is the speaker's own pitch: about 110 Hz for a grown man, 210 for a woman, 300 for a child.
- **range** sets how much of the tune they use: 0.3 is flat and controlled, 1.5 is all over the place. Machines
  default to 0, flat, unless their profile gives them a range.
- **lilt** is a sing-song: each syllable is pushed up or down a little in turn (`1 + lilt × sin(k × 1.9)`).
- **nudge** is a random ±2.5%. No two buzzes are quite alike, because a perfectly even voice sounds like a robot.
  Machines get no nudge.

Over the length of the sound, the pitch is drawn as a curve of 12 points:

- **every voice sags** 3% from start to end, as a voice does;
- **wobble** adds a slow sine to the pitch: about twice a second for age (Abuelo Nacho), faster for a shiver or a
  fever (`wobbleHz` 5 to 6). It follows the clock, so it carries smoothly from one syllable to the next;
- **rasp** jitters each point at random: a rough voice never holds a pitch.

### 2. Gravel (rasp)

With `rasp`, a second sawtooth an octave below joins the buzz, at up to 55% of its strength. It's the sound of
the vocal folds catching every other cycle: Don Beto, the Drovers, a smoker's throat.

### 3. Breath and whisper

Soft white noise is mixed under the buzz. `breath` sets how much, `rasp` adds a little more, and `whisper` turns
the buzz down (to 8% at full whisper) and the air up. Güero, who is always practising being invisible, is mostly
air. Machines have no breath.

### 4. The tube: three vowel bands

The buzz and the breath pass through three band-pass filters at the vowel's first three formants: the pitches
the mouth makes louder. The numbers are a grown man's averages, from the classic speech research of Peterson and
Barney:

| Vowel | F1 (Hz) | F2 (Hz) | F3 (Hz) |
|---|---|---|---|
| *a* | 730 | 1090 | 2440 |
| *e* | 530 | 1840 | 2480 |
| *i* | 270 | 2290 | 3010 |
| *o* | 570 | 840 | 2410 |
| *u* | 300 | 870 | 2240 |

The bands are about 90, 110 and 160 Hz wide, at strengths 1, 1 and 0.6.

**`tract` scales all three together.** A shorter tube moves every band up at once, which is the difference
between a different person and the same man straining at a higher pitch:

- 1.0 is a grown man; under 1 is a big man (Pastor Abel, 0.91);
- about 1.15 is a woman;
- about 1.3 is a child (Little Juno, 1.38).

**A mouth half shut** (`closed`) pulls the bands toward each other, so the vowels blur into a mutter (Rubén, the
scavengers).

**Through the nose** (`nasal`) adds a low hum near 260 Hz, takes some strength from the first band, and cuts a
hollow near 1 kHz.

### 5. Tone

A low-pass filter softens the top: at 4.2 kHz normally, 1.9 kHz with a closed mouth, and moved by `bright` (under
1 is dark and warm, over 1 is sharp).

**Through a visor or a speaker** (`radio`) only the middle gets through (450 Hz to 2.7 kHz), overdriven and
soft-clipped: thin and a little broken. Used for the Noonriders and the Keeper's cracked speaker.

### 6. The shape in time

Each sound is about 130 ms long, a little shorter for a fast talker (`0.13 / √rate`). It **swells** over 30 ms,
**holds**, and **lets go** at the end. It doesn't strike and die away, which made the first try sound like a steel
drum.

Each sound also runs a little longer than the gap before the next one, so the syllables overlap into one stream
of babble.

The loudness is `0.075 × vol × the syllable's gain` (shouts and trailing dots change the gain).

### 7. Failing machines

A machine with `dropout` skips that share of its syllables at random, so its speech breaks up.

## The profile, field by field

| Field | Range | What it does | Example |
|---|---|---|---|
| `f0` | 60–400 Hz | The buzz's pitch | Papá 114, Juno 214, Little Juno 340 |
| `tract` | 0.85–1.4 | Tube length: moves all the vowel bands together | Pastor Abel 0.91, Kit 1.25 |
| `breath` | 0–0.8 | Air in the voice | Abuelo Nacho 0.38 |
| `rasp` | 0–1 | Gravel: an octave-down catch and a rough pitch | Don Beto 0.35 |
| `nasal` | 0–1 | Through the nose | the scavenger 0.45 |
| `whisper` | 0–1 | Trades buzz for air | Güero 0.55 |
| `wobble` | 0–0.08 | A slow wave in the pitch (a fraction of it) | Abuela Toña 0.05 |
| `wobbleHz` | 1–8 | How fast it wobbles: 2 is age, 5–6 is a shiver | the Keeper 3.2 |
| `rate` | 0.5–1.6 | Speed of the typing and the sounds | Kit 1.25, Nacho 0.75 |
| `range` | 0–2 | How far the tune moves | Memo 0.55 (flat), Kit 1.45 (lively) |
| `lilt` | 0–0.12 | Sing-song between syllables | Doña Chayo 0.06 |
| `bright` | 0.6–1.5 | The top end | Pastor Abel 0.85 (warm), Kit 1.15 |
| `closed` | yes/no | A mouth half shut | Rubén |
| `radio` | yes/no | Through a visor or speaker | the Noonrider |
| `machine` | yes/no | Square buzz, no breath, no nudge, flat by default | NIM, the Keeper |
| `wave` | sawtooth/square/triangle/sine | Overrides the buzz's wave | the Keeper: sine |
| `dropout` | 0–0.6 | Sounds that drop out | (ONE, in the catalog) |
| `vol` | 0.4–1.6 | Loudness against the others | Doña Chayo 1.15 |

## The cast's voices

Set in `VOICES`, from who each person is (`tools/cast.json`, the dialogue):

| Who | Voice |
|---|---|
| Juno | 214 Hz, a woman's tube; a touch flat for her age, steady |
| Kit | 292 Hz, a boy's tube; fast, lively, bright |
| Little Juno | 340 Hz, a small child's tube, lively |
| Tavo, Nina | children: Tavo quick and bright, Nina even with a lilt |
| Güero | a child, half a whisper, quiet |
| Hermana Lupe | an old woman: slow, warm, a slow wobble |
| Abuela Toña | very old: slow, breathy, a strong wobble, a little lilt |
| Don Beto | an old man with gravel, slow, telling a story (wide range) |
| Abuelo Nacho | very old: slow, breathy, a strong wobble, a little gravel |
| Doña Chayo | the trader: sing-song, through the nose, quick, loud |
| Doña Fina | plain and even |
| Doña Marta | glad of you: lilting, bright, lively, a slight wobble |
| Doña Inés | soft, breathy, half a whisper |
| Mamá | warm, a slight lilt |
| Papá | a tired man: breathy, a little flat, a little slow |
| Rubén | a quiet man: low, mouth half shut, flat, soft |
| Memo | laconic: flat, a little gravel |
| Chuy | the lookout: quick, a little nasal, bright |
| Benny | young: bright, lively, quick |
| Pastor Abel | a tall man: low, dark and warm, slow |
| The scavenger, Neto | mutterers: mouth half shut, through the nose |
| The Noonrider | through his visor: thin, broken, flat, a little gravel |
| NIM | a machine, but a bright child of one: square buzz, high, lively |
| The Keeper | a cracked speaker keening: a sine wave, high, wobbling, through a speaker |

**Anyone not in the table** gets a fixed voice from their name: a hash of the name picks a grown man or woman and
sets the pitch, tube, breath, rate and range. So a new villager never sounds like a default, and always sounds
the same.

**The narrator** has no voice. Narration plays a very soft tick at each syllable, so the text still has a pulse.

## Mixing and the options

- Voices play on **their own bus**, apart from the music and the effects, so Options has a separate **Voices**
  volume.
- **Loudness follows the square of the notch** (0 to 10), so the steps sound even. 8 of 10 is the level the game
  was tuned at.
- Everything goes through **Everything** (master).
- **Text speed** changes the waits but not the sound. At once means no voice.

## Adding or tuning a voice

1. Add a line to `VOICES` in `src/game/voice.ts`, keyed by the name the dialogue uses, e.g.
   `Chuy: { f0: 138, tract: 1.03, rate: 1.15, nasal: 0.2, bright: 1.1 },`.
2. Or use the **voice catalog**, a private page. It has every person in the game and in the story file's proposed
   cast:
   - each one types a line in its voice over a trace of its pitch;
   - sliders tune it live;
   - **Copy** gives the exact line to paste into `VOICES`.

   The proposed cast's voices stay on that page, out of the public repository, until those people are in the game.
3. A quick guide to starting values:
   - **pitch and tube** from age and build;
   - **then character:** rasp for a hard life, nasal for a haggler, whisper for the timid, rate and range for
     temperament, wobble for age, `radio` for anyone heard through something.

## What it costs

- **Download:** nothing. There are no audio files; the code is about 300 lines.
- **Per syllable:** about 10 to 16 short-lived Web Audio nodes:
  - an oscillator, and a second one for rasp;
  - a noise source;
  - three or four filters, gains, a tone filter;
  - the radio chain, for some voices.

  About 10 syllables a second, each gone after 150 ms, is light even on phones.
- **Planning a line** is a single pass over the text, done once per line.

## Limits, and ideas for later

- **Vowels only.** There are no consonants by design; it reads as mumbling, not words.
- **Spelling, not sound.** The vowel comes from the letters, so English spelling's oddities come through ("mayor"
  is one sound, not two). Spanish words come through well, since their spelling matches their sound.
  (Until 2026-12-31, "you" came out silent: the "ou" after a word's first "y" was taken for the rest of a vowel
  group. Fixed.)
- **One set of formants.** Every voice uses the same five vowels from one study; accents and languages aren't
  modelled.
- **No per-line acting yet.** Emotion comes only from punctuation and capitals. A later idea is a mark in the
  dialogue for "whispered", "angry" or "crying" that shifts the profile for one line.
- **Sound effects at a letter.** The devlog's idea of a sound fired at an exact letter (a cat's purr mid-line)
  isn't built; the typing timer already makes it simple to add.
