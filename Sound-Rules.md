# Sound Rules – how words become sound

The Dada Sonifier is not a black box. Every sound you hear follows a rule, and every rule is a few lines of Python in [`generate_sound.py`](https://github.com/Kultkat/dada-sonifier/blob/prototypes4dada/generate_sound.py). This page lists all of them, so you can predict what you'll hear, play the instrument on purpose, and change the rules yourself.

> Branch: `prototypes4dada`. Function names are given in `code` so you can search for them in VS Code (⌘⇧F).

---

## The journey of one phrase

You type a phrase and press Enter. Then:

| # | What happens | You hear | Layer / slider |
|---|---|---|---|
| 1 | Your phrase is spoken by a fixed voice (Samantha) | your words, with vowel effects | **VOICE Vol** + **VOICE FX** |
| 2 | The drone moves to a new place | the background slowly shifts | **DRONE** |
| 3 | Every word of your phrase becomes a chord | chords, clicks, drums | **CHORDS/SEMANTIC** |
| 4 | The model thinks | the drone rises and swells while you wait | **DRONE** |
| 5 | A "thinking" model's hidden reasoning | a fast, low, out-of-tune murmur | **LLM RESPONSE** |
| 6 | The model's reply is spoken by the next voice in the rotation | the reply, with vowel effects | **VOICE Vol** + **VOICE FX** |
| 7 | Some words of the reply become chords | lower, slower chords | **LLM RESPONSE** |
| 8 | Network ON: the reply goes to another computer | …which starts again at step 2 | – |

---

## 1 · Letters → notes (the chords)

`build_and_play_chord()`

- **Every letter is a note.** `a` = C4 (MIDI 60), `b` = C♯4, `c` = D4 … one semitone per letter … `z` = C♯6 (MIDI 85).
- **The root of a word's chord** is one *random letter of the word*, played one octave lower.
- **Chord type** is chosen at random:

  | chance | chord |
  |---|---|
  | 35 % | major (0 4 7) |
  | 30 % | minor (0 3 7) |
  | 20 % | major 7 (0 4 7 11) |
  | 15 % | minor 7 (0 3 7 10) |

- **Long words sound long:** duration = letters × 0.8 s (min 2 s, max 15 s). A word fades in over 0.12 s and fades out over the last 45 %.
- **Short words are soft, long words ring like bells.** Every note gets one of 6 instruments: plucked string (`Blit`), soft pad (two detuned sines), filtered noise, FM bell, dark FM bass, detuned supersaw. *Which* one is still chance, but the word length tilts the dice. "Brightness" goes from 0 (3 letters or fewer) to 1 (10 letters or more):

  | word | mostly | attack | bell / pluck |
  |---|---|---|---|
  | short ("sun", "we") | soft pads, breathy noise | slow swell (up to 0.7 s) | almost never, and soft |
  | medium ("forest") | a mix | medium | sometimes |
  | long ("ununterbrochen") | FM bells, plucks, supersaw | quick (0.12 s) | often, and metallic |

  The FM bells and the bass also get more metallic overtones (FM index 1.5 → 7.5) the longer the word is.
- **Every note gets a random position** between left and right speaker.
- All chords share one **echo + reverb**.
- The words of your phrase start **0.12 s apart**, so they overlap into a cloud.

**Try:** "zzz" (high, short, soft) versus "aaaaaaaaaaaa" (low, long, ringing).

## 2 · Special words

`semantic_sonify()`, `analyze_semantics()`

| If your phrase contains… | rule | effect |
|---|---|---|
| **beat, kick, slap, drum, drums, rock, snare, bass, clap, tom** | percussion word | instead of a chord, 2–6 drum hits (kick / snare / clap / tom / slap); the drone gets a little louder |
| a word that is **more than 45 % hard letters** (t k p d q r g), e.g. "trk", "kept" | hard word | 1–4 metallic FM clicks before the chord |
| **low, deep, bass** | octave | all chords of the phrase one octave **lower** |
| **high, air, light** | octave | all chords one octave **higher** |
| **micro, microtonal, quarter** | microtonal | every note detuned by up to ±6 cents (it beats and wobbles) |
| **sea, ocean, wave** | scene "sea" | drone volume → 0.85 |
| **tree, forest, leaf, leaves** | scene "forest" | drone volume → 0.72 |
| **machine, metal, industrial** | scene "industrial" | drone volume → 0.9 |

The model's **reply** can change the scene too: sea / ocean / wave, forest / tree / leaves, machine / engine / factory (`keywords_from_model_text()`).

## 3 · The drone (the room)

`evolve_drone()`, `_WaitingTension`

- 7 slow sine oscillators plus a little filtered noise ("air conditioning"). They are tuned to the base frequency × 1, 1.5, 2, 0.5, 1.618, 2.618 or 3 (octaves, fifths and the golden ratio).
- **Every computer has its own drone.** The base frequency (38–48 Hz) and the first voice are calculated from the **name of the loaded model**. Gemma, Qwen and DeepSeek each have their own colour.
- **Every phrase moves the drone:** a small step up or down (−0.5 … +0.7 semitone, kept between 35 and 55 Hz), with an 8-second glide.
- **Waiting is audible:** while the model thinks, the drone creeps up a minor third over 25 s and gets louder. When the answer comes, it settles back in 2 s and moves on.

## 4 · The model's thinking

`sonify_thinking()`

Reasoning models (Gemma 4, Qwen 3.5, DeepSeek-R1) think before they answer. That hidden text is **not spoken**. It becomes a murmur:
- up to 16 words of the reasoning (words longer than 3 letters, spread over the whole text);
- low octave, microtonal, very short chords, 0.35 s apart.

The longer a model thinks, the more of its reasoning you hear underneath.

## 5 · The voices and the vowel effects

`analyze_text_for_effects()`, `play_tts_wav_via_pyo()`

- **Your phrase** is spoken by a fixed voice (Samantha, 150 words/min).
- **The reply** is spoken by the next voice in the rotation (◄ ► buttons), more slowly (120 words/min).
- **The vowels choose the effects.** A vowel "counts" when it is **more frequent than in average English text**:

  | vowel | average English | effect when the sentence has more |
  |---|---|---|
  | **E** | 12.7 % | **echo**: a short slapback (180 / 230 ms) with about 2 repeats |
  | **O** | 7.5 % | **big reverb**: a larger room |
  | **A** | 8.2 % | **vibrato**: the voice wobbles (5.5 Hz) |
  | **I** | 7.0 % | **ghost voice**: a quiet second voice a fifth below |

  Every sentence always gets a light reverb, so the voice sits in the room.

- The **VOICE FX** slider sets *how much* of these effects you hear: **0** = dry, **1** = default (clear speech), **2** = wild. The label next to it shows which vowels switched which effects on for the last phrase.

**Try:** "Look, a good old moon" (O-rich → big room) versus "Eeeeeek, the deep green sea" (E-rich → echo).

### Languages

The **language dropdown** (above *Chords ON*) chooses the language of the whole conversation:
- The model is told to **answer in that language**.
- The reply voices rotate through that language's voices (German, for example, has 9 voices: Anna, Eddy, Flo, Grandma, Grandpa, Helena, Martin, Reed, Rocko, Sandy, Shelley …).
- **The singing voices (Good News, Bad News, Cellos, Organ, Bells) sing in every language.** They only exist in English, so they sing German or French text with an English accent.
- Your own phrase is spoken by the first speaking voice of that language.
- **Mix (random):** every reply comes in a different, randomly chosen language with a matching voice.
- Every computer can have its own language. In a network conversation, each machine answers the others in its own language.

All of this uses the voices built into macOS (about 40 languages), so it needs no download and almost no CPU. The vowel effects work the same way in every language, but the special words (drum, ocean, low …) are English only.

## 6 · The reply as chords

`sonify_model_response()`

- Every **8th word** of the reply (words with more than 2 letters) becomes a chord, using the same letter rules as above.
- One octave lower, 1.2 s apart, on the **LLM RESPONSE** layer.
- **CHORDS ON/OFF** switches this off.

## 7 · Sound design: the model writes code

`design_and_play_sound()`

If your phrase contains **"create a sound", "design a sound", "make a sound", "generate a sound", "build a sound", "synthesize", "sound like a", "sound like an"** or **"custom sound"**, the model does not chat. It **writes Python code** (pyo) for that sound, and the code is run immediately.
- It may only use a fixed list of instruments (`PYO_CHEATSHEET`).
- If the code fails, the error goes back to the model **once** for a repair.
- If that fails too, a built-in keyword synth plays instead (next section).

**Try:** "make a sound like a trumpet in the rain".

## 8 · The keyword synth (fallback)

`execute_sound_commands()`

| words | sound |
|---|---|
| trumpet, brass, horn | buzzy `Blit` |
| bell, chime, shimmer | FM bell |
| bass, deep, low, rumble | low supersaw |
| rain, patter, drops | filtered noise |
| string, violin, bow | warm supersaw |
| flute, wind, airy | sine + breathy noise |
| drum, kick, percuss | falling FM sweep |
| (anything else) | warm sine |

A number with "Hz" sets the pitch (default 220 Hz). "short" / "quick" makes it 0.5 s, "long" / "sustained" 4 s. Every sound gets echo and reverb.

## 9 · The network: computers talking to each other

`dada_net.py`

- Every computer says "I'm here" on the local network every 3 s. The list at the top right shows who is there and which model they run.
- **Network ON:** after your computer has spoken its reply, it waits 3 s and sends the reply to **one other computer, chosen at random**. For that computer, the reply is a new input. It does not speak your words again; it answers. The conversation keeps going until someone switches the Network off.
- **Click a computer** in the list to send *your* typed phrase straight to that computer (a "ping").
- A computer that is busy answering skips a conversation turn that arrives in the meantime, so conversations merge instead of piling up. A ping from a person always waits its turn.

---

## The circle: what the colour rings mean

`ring_sizes()`, `draw_light_ring()`, `draw_legend()`

In the middle of the screen, every layer has its own smooth disc of coloured **light**, in the same colour as its slider. Each disc has a bright rim that fades toward the centre. The discs are **added** like coloured spotlights, so where they overlap **new colours appear**: violet on orange turns mauve, pink and turquoise make lavender, orange and turquoise make pale green. The legend at the top left shows the live number behind every disc.

| ring | colour | size (radius in pixels) | meaning |
|---|---|---|---|
| **DRONE** | orange | 30 + 90 × drone level | the drone's volume right now: your slider, the scene words, and the rise while the model thinks |
| **LLM THINKING** | violet, pulsing | 30 + 8 × seconds | grows as long as the language model is working on an answer (or writing sound code) and disappears when it answers |
| **YOUR WORDS** | pink | 22 × sounds playing × slider | how many chords / drums / clicks from *your* phrase are sounding |
| **MODEL SOUNDS** | turquoise | 22 × sounds playing × slider | how many sounds made *from the model's answer* are sounding: reply chords, thinking murmur, designed sounds |
| **VOICE** | light blue | 70 × voices speaking × slider | appears while a voice speaks (2 voices = twice as big) |
| **CPU** | ring line, green → yellow → red | 40 + 2 × CPU % | how hard the computer works: green = relaxed, yellow ≈ 50 %, red = at the limit. It glides to the new value over about half a second instead of jumping. |

So one phrase draws a little story: pink (your words) → violet growing (the model thinks) → violet gone, turquoise and blue (the model answers, speaks and plays).

## The sliders

| slider | controls |
|---|---|
| **VOICE Vol** | volume of all spoken voices |
| **VOICE FX** | amount of the vowel effects (0 dry … 2 wild) |
| **BACKGROUND DRONE** | the drone (scene words move it too) |
| **CHORDS/SEMANTIC** | your words: chords, drums, clicks |
| **LLM RESPONSE** | the model: reply chords, thinking murmur, designed sounds |

Volume sliders go from 0 to 1.5 (1.00 = normal); the number next to each slider shows that value.

## Settings without code (environment variables)

Put them in `dada.local.env` (one per line, e.g. `export DADA_VOICE_FX=0.5`):

| variable | default | meaning |
|---|---|---|
| `DADA_NAME` | host name | name shown to the other computers |
| `DADA_NET` | 1 | network on at start |
| `DADA_NET_HOPS` | 0 | turns before a conversation stops (0 = never) |
| `DADA_NET_GAP` | 3 | seconds before passing a reply on |
| `DADA_LANG` | en | starting language: en, de, fr, es, it, pt, nl, sv, fi, pl, tr, ru, ja, zh, ko or mix |
| `DADA_VOICE_FX` | 1 | starting value of the VOICE FX slider |
| `DADA_SPEAK_INPUT` | 1 | speak what you type |
| `DADA_INPUT_VOICE` | Samantha | voice for your words (`say -v ?` lists them) |
| `DADA_MAX_REPLY` | 240 | longest reply in characters |
| `DADA_THINK_SECONDS` | 15 | how long a model may think before it is asked to answer directly |
| `DADA_STAGE2` | 0 | 1 = after every reply, also design a sound with code |

---

## Open ends: rules waiting for you

These exist in the code but **do nothing yet**. They are good first projects:

- **Colour:** warm / cold / metal is detected (`info["color"]`) but no chord uses it. Idea: warm = more pads, cold = more bells, metal = more FM.
- **Speed:** fast / slow only works with `DADA_LLM_ANALYZE=1`. Idea: let "fast" / "slow" in your phrase change `tempo_scale`.
- **Mix words:** `POLY_TRIGGERS` (mix, blend, combine, together, poly, melt) is defined but never used.
- **Punctuation:** `inhale()` was meant to make . ! ? into breaths/rests and is switched off.
- **Other vowels:** U and Y have no effect. What should U do?

Copy the rules into your own folder in `prototypes4dada/` and change them. That is the workshop.
