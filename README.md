<h1 align="center">
  <picture>
    <source media="(max-width: 480px) and (prefers-color-scheme: dark)" srcset="assets/banner-narrow-dark.svg">
    <source media="(max-width: 480px)" srcset="assets/banner-narrow-light.svg">
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" alt="JooSR. Three wires hang from a pole. They are drawn as rows of points in nine colours, one colour for each of nine frames.">
  </picture>
</h1>

<h3 align="center">JooSR is an upscaler for games.<br>Your game draws fewer pixels. JooSR draws the rest.</h3>

<p align="center"><sub>The banner is a drawing, not output. Each colour is one frame. A single frame can miss parts of a thin wire, and the next frames catch other parts.</sub></p>

A game draws many pictures every second. Each one is a frame. When a game draws its frames smaller than your screen, the graphics card has less to draw. JooSR enlarges each frame to fill the screen again. It does not work on one frame alone. It uses what the game hands over with each frame, and it carries a memory from frame to frame.

**It is not out yet.** JooSR is experimental, and there is nothing to download. Three networks are planned. A network is the trained program that does the enlarging. The plan is that the three come out together as version 1.0, when they are good and work in games. There is no date. To hear when they are posted, watch this repository. It is the home of the networks.

## Contents

<table>
  <tr>
    <th align="left">If you play games</th>
    <th align="left">If you write code or do research</th>
  </tr>
  <tr>
    <td valign="top">

- [What it is meant to do](#what-it-is-meant-to-do)
- [Today](#today)
- [The five modes](#the-five-modes)
- [The three networks](#the-three-networks)
- [How it works](#how-it-works)

</td>
    <td valign="top">

- [What is open and what is not](#what-is-open-and-what-is-not)
- [Training](#training)
- [Data and licences](#data-and-licences)
- [How it was made](#how-it-was-made)
- [The measuring tools](#the-measuring-tools)
- [Not connected with other upscalers](#not-connected-with-other-upscalers)
- [Licence](#licence)

</td>
  </tr>
</table>

## What it is meant to do

This is the plan for version 1.0. It is a plan, not a promise.

1. You pick one of three networks to suit your graphics card.
2. You pick one of five modes. The mode sets how small the game draws its picture.
3. The game draws small. JooSR enlarges every frame to the size of your screen.

This page makes no claim about speed or picture quality. Each network gets a fact sheet, called a model card. The card says what was measured, on which graphics card, and what was not measured.

## Today

| Here today | Not here yet |
|---|---|
| This repository, the home of the networks | A trained network to download |
| The licence the networks will carry: [Apache License 2.0](LICENSE) | The model cards |
| How the networks are trained: [TRAINING.md](TRAINING.md) | A way to use JooSR in a game. The program for that exists, and so does its app, but both are private and not released |
| Every photograph and font the training uses: [SOURCES.md](SOURCES.md) | A date |
| Two open measuring tools: [gtbench](https://github.com/j0nsh1n/gtbench) and [Grainspotter](https://github.com/j0nsh1n/grainspotter) | |

## The five modes

<p align="center">
  <picture>
    <source media="(max-width: 700px) and (prefers-color-scheme: dark)" srcset="assets/modes-narrow-dark.svg">
    <source media="(max-width: 700px)" srcset="assets/modes-narrow-light.svg">
    <source media="(prefers-color-scheme: dark)" srcset="assets/modes-dark.svg">
    <img src="assets/modes-light.svg" alt="Five blocks of 144 points each, one for each mode. In Native AA all 144 points are lit, in Quality 64, in Balanced 49, in Performance 36, in Ultra Performance 16.">
  </picture>
</p>

<p align="center"><sub>This is a drawing. Each block is the same piece of your screen, 144 points. The game draws as many as are lit. JooSR makes the full number.</sub></p>

The mode sets how small the game draws its picture.

| Mode | The game draws, per side | Share of the pixels |
|---|---|---|
| Native AA | 100 % | all of them |
| Quality | 67 % | a little under half |
| Balanced | 59 % | about a third |
| Performance | 50 % | a quarter |
| Ultra Performance | 33 % | about a ninth |

Per side means width and height. At 50 % the game draws half the width and half the height. That makes a quarter of the pixels, and JooSR fills in the other three quarters.

In Native AA the game draws at full size and nothing is enlarged. AA is short for anti-aliasing, the smoothing of jagged edges.

Each network is planned to handle all five modes.

## The three networks

Three networks are planned. Here is what each one is meant for.

<p><picture><source media="(prefers-color-scheme: dark)" srcset="assets/ti-dark.svg"><img src="assets/ti-light.svg" width="60" align="left" alt="Ti, 22"></picture><strong>Titanium</strong><br>The lightest, for slower graphics cards.<br clear="left"></p>

<p><picture><source media="(prefers-color-scheme: dark)" srcset="assets/zr-dark.svg"><img src="assets/zr-light.svg" width="60" align="left" alt="Zr, 40"></picture><strong>Zirconium</strong><br>The middle one.<br clear="left"></p>

<p><picture><source media="(prefers-color-scheme: dark)" srcset="assets/hf-dark.svg"><img src="assets/hf-light.svg" width="60" align="left" alt="Hf, 72"></picture><strong>Hafnium</strong><br>The heaviest of the three, for the best picture.<br clear="left"></p>

Light and heavy mean how much work the graphics card does for each frame.

The names are three metals from one column of the periodic table, from the lightest atom to the heaviest. The small number on each tile is the metal's place in that table. It says nothing about the network.

None of the three is posted yet. This repository holds no program to use them in a game. The program that connects JooSR to games exists, and so does its app. Both are private and not released.

## How it works

<p align="center">
  <picture>
    <source media="(max-width: 700px) and (prefers-color-scheme: dark)" srcset="assets/how-narrow-dark.svg">
    <source media="(max-width: 700px)" srcset="assets/how-narrow-light.svg">
    <source media="(prefers-color-scheme: dark)" srcset="assets/how-dark.svg">
    <img src="assets/how-light.svg" alt="Four things come from the game and go into JooSR: 1 the small frame, 2 its shift, 3 the motion, 4 the distance. One full-size frame goes to your screen. Two loops of coloured points lead back into JooSR: 5 the last frame and 6 the memory.">
  </picture>
</p>

<p align="center"><sub>This drawing shows what is handed over for one frame. It shows no results. The coloured points mark what goes round.</sub></p>

For every frame, the game hands JooSR four things:

1. **The small frame.** The game drew it with fewer pixels than your screen has.
2. **Its shift.** The game moves its picture by less than a pixel from one frame to the next, and it tells JooSR by how much. So different frames catch different points of a thin wire.
3. **The motion.** The game says how things moved since the frame before.
4. **The distance.** The game says how far away things are. It knows, because it built the scene.

JooSR keeps two more things from the frame before:

5. **Its last frame.** This is the full-size frame that JooSR made one frame earlier.
6. **Its memory.** These are numbers that JooSR carries from one frame to the next.

From these six it draws the frame at full size. That frame goes to your screen. It also goes round and becomes number 5 for the next frame.

Nobody writes JooSR's rules by hand. It learns the job from short clips that look like games. Each clip comes with the true picture at full size, and training compares JooSR's answer with it.

## For developers and researchers

The networks are convolutional neural networks. This repository holds their licence, how they are trained and what they are trained on.

### What is open and what is not

| Part | State |
|---|---|
| The trained networks | Open under the [Apache License 2.0](LICENSE), from the day each one is posted here |
| The texts in this repository | Open under the same licence |
| How the networks are trained | Described in [TRAINING.md](TRAINING.md) |
| The datasets and fonts used | Listed with their makers and licences in [SOURCES.md](SOURCES.md) |
| Our own tools: the clip makers, the checks and the training code | Described in [TRAINING.md](TRAINING.md#what-we-made-ourselves). The code is private |
| The tools that score and inspect pictures | Open under the MIT licence, in repositories of their own: [gtbench](https://github.com/j0nsh1n/gtbench) and [Grainspotter](https://github.com/j0nsh1n/grainspotter) |
| The program that connects JooSR to games, and its app | Private |

So this is an open model. It is not a fully open source project.

### Training

- The networks learn from clips, not from single pictures. Our own programs draw the clips. They draw thin objects, wires, signs, pages of text, hair, fur, plants, cloth moving in the wind and more.
- Every clip holds the small picture a game would hand over, the motion and distance data, and the true picture at full size.
- Training feeds the clips at the five render sizes of the five modes. Each network is planned to handle all five.
- The loss is the total error that training tries to reduce. Its parts are error, edges and fine detail, and steadiness from frame to frame. The newest runs add a part for colour. All parts are plain differences from the true picture. There is no adversarial loss.
- We train a larger network first. It is meant as a teacher and will not be posted.
- Training runs on two desktop graphics cards, an AMD Radeon RX 9070 XT and an RX 7900 XT, with PyTorch on ROCm.

[TRAINING.md](TRAINING.md) has the full description. [models/](models/README.md) says what comes with every posted network: the licence text, a model card and the file hashes.

### Data and licences

The clips are built from 193 photographs of surfaces and places from Poly Haven, under CC0 1.0, and from five fonts under the SIL Open Font License 1.1. [SOURCES.md](SOURCES.md) lists every one with its maker and licence. The files themselves are not in this repository.

### How it was made

AI agents wrote the code. One person decided the design and guides the work. [HOW-IT-WAS-MADE.md](HOW-IT-WAS-MADE.md) says who did what, what was read, and where our records have limits.

### The measuring tools

Two tools from the same maker are open under the MIT licence, in repositories of their own.

- **[gtbench](https://github.com/j0nsh1n/gtbench)** draws test pictures and clips whose faults are known exactly, and scores an upscaler against them. It measures flicker, shimmer, ghosting and how long a newly uncovered area stays wrong. We score our networks with it.
- **[Grainspotter](https://github.com/j0nsh1n/grainspotter)** measures noise and artifacts in a single picture: stray pixels, banding, ringing, repeating patterns and lost detail. JooSR's training does not depend on it.

## Not connected with other upscalers

JooSR is not part of, based on or connected with any other upscaler. No picture, frame or output of another upscaler was used in training. [HOW-IT-WAS-MADE.md](HOW-IT-WAS-MADE.md) says what was read and where our records have limits.

## Licence

The networks and the texts in this repository are under the [Apache License 2.0](LICENSE). See also [NOTICE](NOTICE).

<sub>The lettering in the drawings is Gabarito, used under the SIL Open Font License 1.1.</sub>
