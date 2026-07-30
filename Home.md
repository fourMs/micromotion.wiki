Practical notes, recipes and traps. The reference documentation lives with the code at
[fourMs.github.io/micromotion](https://fourms.github.io/micromotion/); this wiki is for
things that change independently of a release.

## Pages

- **[Traps](Traps)** — mistakes this corpus has actually made, and how the package prevents them
- **[Recipes](Recipes)** — worked examples for common questions
- **[Open questions](Open-questions)** — unresolved decisions affecting reported numbers

## The one-paragraph summary

Quantity of motion is the average speed of a body part, band-limited to 0.2–10 Hz, in
millimetres per second. Compute it with `mm.qom(data, fs, kind=...)`. Read files with
`mm.read(path)`, which dispatches on content. Compare across datasets only after
`mm.to_rate(x, fs, mm.HARMONISED_RATE)` — 100 Hz, or `mm.COMMON_RATE` at 20 Hz if a 20 Hz
collection has to be included, which costs up to 10 per cent per recording. And only within a
matching body placement and a matching task instruction.

Before trusting any of it, run `mm.validate.validate_series` over the input.

## Status

**Version 0.7.0, on PyPI** — `pip install micromotion`. The band question that held up the first
release is settled at 0.2–10 Hz; see [Open questions](Open-questions).
