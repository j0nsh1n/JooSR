# How JooSR was made

This page says how the networks and their training code were made, what was read, and what was not. It claims no more than our records show. The program that connects JooSR to games is private, and this page does not cover it.

## Who did what

AI agents researched public sources, proposed options and wrote the code. Jonathan Shin reviewed that information and those proposals, took from them the ideas for JooSR, decided its design and architecture, and guides the agents as they build it.

The licence covers whatever rights we hold. How far copyright protects work made with AI, or the numbers in a trained network, is not settled in every country.

## What we claim

- The networks and their training code are our own work, made from public documents, public papers and the files named on this page.
- No picture, frame or output of another upscaler was used to train a network. See [SOURCES.md](SOURCES.md).
- No weights of another upscaler's network were used.

This was not a clean room. We told the writers to keep to public sources and tried to keep private analysis of another upscaler away from them. That separation was not complete. See the limits below.

## What was read

- **Papers and standards.** The ones we followed are in [SOURCES.md](SOURCES.md#standards-and-papers-we-followed). A survey of public papers on super-resolution was made to choose directions. Formulas and facts were used, not code.
- **Kandinsky image and video super-resolution (MIT).** Source files were read on 2026-12-24 as a reference for how tiling, padding and picture handling can be done. In [kandinsky-image-sr](https://github.com/kandinskylab/kandinsky-image-sr) these were `tiling.py`, `image_processor.py` and part of `fast.py`, and `pipeline.py` and `png.py` were searched. In [kandinsky-video-sr](https://github.com/kandinskylab/kandinsky-video-sr) it was `source_padding.py`. Nothing was copied and no weights were downloaded.
- **Our own measurements of graphics cards.** They helped to decide which shader instructions to use. The agents either got files with the parts about other upscalers taken out, or were told which files hold no such parts.
- **Our own test tool, [gtbench](https://github.com/j0nsh1n/gtbench).** The copy we use for tests also runs other upscalers for comparison. Their source was never opened.

## Limits

- Other projects by the same person study an existing upscaler, including its inside. The agents who wrote code here were told not to read those notes and not to write code from them.
- Our written rules for that were in force from the first day, but they were never signed off as final.
- The first agent session that directed the work opened some of the private analysis files before those rules were explained to it. It then stopped writing shader or kernel code, and the next session kept that stop.
- Other agent sessions saw small parts of that material: notes, file listings, a few commit subjects and messages from other work.
- Our records do not name the writer of every file. So we cannot prove that nobody who had seen that private material wrote any of the code.
- The AI models that wrote the code may have been trained on public source code, including that of other upscalers. We did not knowingly copy any, but we cannot rule out that a model repeated some.
- We have made no patent search.
- We have not had these statements checked by a lawyer.
