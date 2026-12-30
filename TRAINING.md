# How JooSR is trained

This page describes the training. The code that does it is private. The exact settings of a posted network are on its model card.

## What a network sees

A network for games works on clips, not on single pictures. For each frame it reads the small picture the game drew, how far away things are, how they moved, and the picture it made for the previous frame. It also carries a small internal memory from one frame to the next.

It learns at five render sizes: 100%, 67%, 59%, 50% and 33% of the screen's width and height. One network handles all five.

## What it learns from

1. **Photographs of surfaces and places** from Poly Haven, 193 in all. They give the clips real textures and views.
2. **Five fonts**, to draw letters and signs.
3. **Clips we draw ourselves.** Our own programs draw short game-like scenes with those textures and fonts. Every clip has the small picture a game would hand over, the motion and distance data, and the true picture at full size.

[SOURCES.md](SOURCES.md) lists every photograph and font with its maker and licence. We do not hand out those files.

No picture, frame or output of any other upscaler is used, neither as an input nor as a target.

## What it is judged on

The network's picture is compared with the true picture. The loss is the total error that training tries to reduce. It has these parts, and each network's settings say how much each part counts:

- **Error.** How far each pixel's brightness is from the true one.
- **Edges and fine detail.** The error in sharp places counts again.
- **Steadiness.** The change from one frame to the next is compared with the true change. Matching the true change adds no error. Flicker and other unwanted changes do.
- **Colour**, and how steady the colour is. Only the newest runs have this part.

All of these are plain differences from the true picture. The training uses no adversarial loss, so there is no second network that rewards a picture for looking real.

## A large network first

We train a larger network first. It is meant as a teacher and will not be posted. The plan is that the three networks we post learn from the true pictures and from the larger network's answers.

## What we made ourselves

These tools are our own work. The code of the first three is private.

- **Clip makers.** They draw flat and layered scenes, cut-out shapes, thin objects, wires, signs, pages of text, cartoon looks, sprites and pixel art. Others draw hair, fur, plants and cloth moving in the wind. The newest ones add rough floors, soft shadows, shiny surfaces, noisy light, motion blur, focus blur, film grain and wrong motion data.
- **The gate.** Before training, it checks the hash of every file and the licence of every source. It also checks that no held-out test picture is in the set. It stops at the first thing that is wrong.
- **The trainer.** It feeds the clips at the five render sizes and keeps each part of the loss at its share. It can stop and go on later from its last saved state.

Two more tools come from the same maker. They are open under the MIT licence:

- **[gtbench](https://github.com/j0nsh1n/gtbench)** draws test pictures and clips whose faults are known exactly, and scores an upscaler against them. It measures flicker, shimmer, ghosting and how long a newly uncovered area stays wrong. We score our networks with it. We also use it to compare the training clips with the test clips, so that no test clip is trained on. We have further test scenes that we do not publish, so that they stay unseen.
- **[Grainspotter](https://github.com/j0nsh1n/grainspotter)** measures noise and artifacts in a single picture: stray pixels, banding, ringing, repeating patterns, and detail that was lost against a true picture. Each number comes with the checks it passed or failed. It is a separate tool, and JooSR's training does not depend on it.

## Hardware

Training runs on two desktop graphics cards, an AMD Radeon RX 9070 XT and an RX 7900 XT, with PyTorch on ROCm.
