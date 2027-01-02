<p align="right"><a href="README.md">Slovensky</a></p>

<p align="center"><a href="https://hlas.marv.sk/en/"><img src="img/uvod_en.svg" width="100%" alt="This voice is not human. KAI Voice Emotion 1.2.0. The spiral is the imprint of a real sentence spoken by the model."></a></p>

<h3 align="center"><a href="https://hlas.marv.sk/en/">▶ Click the imprint and listen</a></h3>

<p align="center">A Slovak voice from scratch: our own code, our own weights, one MacBook and sixteen hours.</p>

## It growled. It hissed. It crackled.

I needed a voice for commercial videos. Recording everything myself is slow, and I found nothing that fit.

So I made one. First it growled, then it hissed. It jumped from note to note and finally sounded like sparks from a welding torch.

Today it talks normally, and since version **1.1.0** more clearly too. Version **1.2.0** took extra lessons in the Slovak words it used to trip over. [The whole story takes 33 seconds](https://youtube.com/shorts/nbOGpn3OtKk) and **the model narrates it itself**, in Slovak, still as version 1.0.0.

### What you can try

- **Guess five English sentences** the voice never saw while learning
- **Hear the same sentence before and after** its English lessons
- **Click a word** and the voice starts there
- **Mix a voice** out of tone and breath
- **Play four versions** of the same sentence one after another

It is all on [one page](https://hlas.marv.sk/en/), nothing to install.

## Where it stands

| | |
|---|---|
| **Slovak** | version 1.2.0, trained on cleaned recordings |
| **English** | version 0.3, a separate model, learned from 101 recorded sentences |
| **Voice** | one male voice |
| **Sound** | 24 kHz |
| **Size** | about 13 million parameters |
| **It can** | everyday sentences, questions, pace, melody and common foreign words |
| **It cannot yet** | emotions, digits |

## How good is the English?

It got 120 sentences it had never seen, one try each, and a speech recogniser wrote down what it heard.

| | Written down exactly |
|---|---|
| Slovak voice, no English lessons | 30 of 120 |
| After 28 recorded sentences | 68 of 120 |
| After 44, English 0.1 | 85 of 120 |
| After 89, English 0.2 | 90 of 120 |
| **After 101, English 0.3, speaking 15 % slower** | **101 of 120** |

The last step up comes from slowing down: at the same slower pace English 0.2 got 102. Version 0.3 says “the” and “without” better, and that was judged by ear.

It has an accent and still trips over some words. The Slovak voice is a separate model and did not change.

## Would you like this voice?

The model and the training code are not here, this is a showcase. If you need a voice for a video or a product, get in touch through **[marv.sk](https://marv.sk/en/#napiste)**.

---

<sub>© 2026 Marv Technologies s. r. o., all rights reserved, [licence in Slovak](LICENSE.md). The samples were made by AI. They may not be used to train another voice or to impersonate a real person. The basis of its Slovak: the free [Lili](https://github.com/OHF-Voice/voice-datasets) dataset (CC0, Open Home Foundation / Nabu Casa).</sub>
