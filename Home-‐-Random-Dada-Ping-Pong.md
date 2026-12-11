Welcome to the dada-sonifier wiki!
Random Dada Ping Pong
A Semantic Dada Sonifier for Two Local LLMs

    ## "The Dadaist does not paint — he pings. And the Pong is the world answering back."

Dada and AI are the same gesture, eighty years apart. Both are allergic to optimization. Both mistrust the finished work. Both prefer the accident, the cut-up, the mis-translation, the machine that says something it was never asked to say. Dada took a newspaper and scissors to the alphabet of the 20th century; the large language model takes a corpus and recombines it — not to arrive at truth, but to arrive at surprise. When Tristan Tzara pulled words from a hat, he was doing what a sampler does. When Hugo Ball stood on stage in a cubist costume chanting sound-poetry, he was sonifying latent space before it had a name. The Dadaists didn't invent nonsense. They invented the refusal to let meaning be efficient — which is also the first instruction a good local model gives you when you stop asking it to summarize.

# This repository is that refusal, in code.

Random Dada Ping Pong is a pair of Mac minis (M4, 16 GB each) running local LLMs, a Python/pygame interface, and a sonification engine that turns language into sound — and then refuses to stop. You type a phrase. One model analyzes it, one model designs new synth code on the fly, a voice speaks the reply, and chords are drawn from the words. Meanwhile the other machine is already working on the next thing. There is no waiting. There is no output. There is only the rhythm of the Ping and the Pong, human-to-machine, machine-to-human, and — on the last day — machine-to-machine, as two M4s talk to each other and sonify each other's minds.

The project is deliberately local. No cloud, no API keys, no telemetry. The models live on the machines; the sound is synthesized in real time (no samples); the microphone is off unless you turn it on. The internet is not required to make it sing.

It is a counter-ritual to the 9-to-5. Its natural habitat is an off-site room, three days, a group of people who are willing to be interrupted by their own machines. It is designed to be used in parallel: two computers per pair, two LLMs, one task in each hand. The point is not to produce the best result faster. The point is to turn latency into a creative material — to compose with the wait, the mishearing, the hallucination, the glitch, the pause for breath.
What it actually does (under the hood)

## A four-stage pipeline runs on each line of input:

    Response — a small local model (Qwen / DeepSeek via LM Studio) analyzes your text for tone, speed, octave, and scene, and writes a short poetic reply.

    Sound design — a coding model writes new synthesis code for the instruments and moods you mentioned. That code is executed live. The sonifier grows new voices as you talk to it.

    Voice — the reply is spoken by text-to-speech and routed through vowel-chosen effects (E → echo, A → vibrato, I → pitch shift, O → reverb). Each reply uses a different voice from a rotating set.

    Chords — every third word of the reply becomes a chord, with punctuation as rests. This gives the piece rhythm.

Underneath it all, a background drone holds the room. Four sliders let you mix Voice, Drone, Semantic (input chords), and Process (response sonification) while the piece is playing. A ball floats across the screen. A CPU meter pulses. The recording button saves the session.

## Why it belongs in an art school

Because it is an instrument, not a tool. It does not help you finish anything. It helps you start — again and again, in the wrong direction, at the wrong tempo, with a voice you didn't choose and a chord you didn't write. The students who get the most out of it are the ones who stop trying to steer it.
Running it

See [ABOUT.md](https://about.md/) for the four-stage pipeline, [README.md](https://readme.md/) for setup, and [QUICK_REFERENCE.md](https://quick_reference.md/) for the current controls. The two-M4 ping-pong setup used in the workshop is in [docs/TWO_M4_PINGPONG.md](https://docs/TWO_M4_PINGPONG.md) (forthcoming).

Requires: two Apple Silicon Macs (M4 or better, 16 GB RAM), LM Studio with local models, Python 3.11+, and a willingness to lose an argument with your own computer.

Concept: Kaspar König · Workshop: "Random Dada Ping Pong", AF_+Network_Film 2, HSLU, 14–18 December 2026, with Maja Gehrig.