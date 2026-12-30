# JooSR

**State: experimental. No trained network is posted yet.**

JooSR is a family of small neural networks that enlarge the frames of games, and pictures and video. This repository is the home of the networks. It holds their licence, their model cards, how they are trained and what they are trained on.

## What is open and what is not

| Part | State |
|---|---|
| The trained networks | Open under the [Apache License 2.0](LICENSE), from the day each one is posted here |
| How they are trained | Described in [TRAINING.md](TRAINING.md) |
| The datasets and fonts used | Listed with their makers and licences in [SOURCES.md](SOURCES.md) |
| Our own tools: the clip makers, the checks and the training code | Described in [TRAINING.md](TRAINING.md#what-we-made-ourselves). The code is private |
| The tools that score and inspect pictures | Open under the MIT licence, in repositories of their own: [gtbench](https://github.com/j0nsh1n/gtbench) and [Grainspotter](https://github.com/j0nsh1n/grainspotter) |
| The program that connects JooSR to games, and its app | Private |

So this is an open model. It is not a fully open source project.

## Planned networks

| Name | Meant for |
|---|---|
| Titanium | the lightest, for slower graphics cards |
| Zirconium | the middle one |
| Hafnium | the heaviest of the three, for the best picture |

They are planned to come out together as version 1.0. There is no date. Each one gets a model card that says what was measured, on which card, and what was not. See [models/](models/README.md).

## Not connected with other upscalers

JooSR is not part of, based on or connected with any other upscaler. No picture, frame or output of another upscaler was used in training. [HOW-IT-WAS-MADE.md](HOW-IT-WAS-MADE.md) says what was read and where our records have limits.
