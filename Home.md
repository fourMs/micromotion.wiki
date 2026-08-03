Practical notes for people using micromotion: things that are useful to know but that change
independently of a release, and things too specific or too opinionated for the reference
documentation.

The reference documentation, which covers installation, the API, and an explanation of every
method with its citation, lives at
[fourms.github.io/micromotion](https://fourms.github.io/micromotion/). Start there if you are
new. Come here when something has gone wrong, or when you want to know why a default is what it is.

## Pages

- [Traps](Traps)—mistakes that have been made in real analyses, and how to avoid them. Most
  produce a plausible number rather than an error, which is what makes them worth listing.
- [Recipes](Recipes)—worked examples for questions that come up repeatedly.
- [Design decisions](Open-questions)—where a default came from, what is still unsettled, and
  where this package deliberately disagrees with another.

## The one-paragraph summary

Since 0.15.0 `read_phone` returns the phone's accelerometer rather than its fused channel, which
is a breaking change and a correctness fix; `channel_rate` measures how often a channel actually
advances, as opposed to how often the file has a row for it. Since 0.13.0 the package also
carries two things that are not measurements: `feature_vector`, the
canonical eleven descriptors per recording, and `equivalence`, for stating that an effect is absent
rather than failing to show it is present. Both have pages in the reference documentation.

Quantity of motion is the average speed of a body part, band-limited to 0.2–5 Hz (`mm.BAND`),
in millimetres per second. Jerk and other high derivatives use `mm.WIDEBAND`, 0.2–10 Hz, wherever
the sampling rate can deliver it. Compute it with `mm.qom(data, fs, kind=...)`. Read files with `mm.read(path)`, which
dispatches on content rather than on the file extension. Validate before you trust:
`mm.validate.validate_series(...)`. Compare across datasets only after
`mm.to_rate(x, fs, mm.HARMONISED_RATE)`, and only within a matching body placement and a matching
task instruction, since those two constrain comparability far more than any filter choice does.

## Two things that surprise most new users

The task instruction dominates everything. In one corpus, "stand as still as possible" gave
4.4 mm/s, "stand in a relaxed posture" 4.8, "you may sway if you wish" 39–42, and a performance
that included walking 13.8. No filtering makes those comparable, and no amount of methodological
care rescues a comparison across them.

Placement changes what the number is about. A head marker and a chest-worn sensor on the same
person correlate at about 0.06. Two units on the same skull correlate at 0.93. A body-worn
accelerometer additionally cannot separate leaning from moving without a gyroscope, and measured
against one, tilt inflated the figure by 1.56×.

## Version

`pip install micromotion`. The current version is the one on
[PyPI](https://pypi.org/project/micromotion/) and in the repository's `pyproject.toml`. We
deliberately do not name it on this page, because it said 0.7.0 for five releases after 0.7.0.

## Contributing

Issues and pull requests at [fourMs/micromotion](https://github.com/fourMs/micromotion). If you
find a case where a default here gives a misleading answer, that is the most useful kind of issue
to file, since most of the defaults exist because someone hit exactly that.

## The other fourMs toolboxes

Separate packages with separate release cycles, built to be used together and sharing
several implementations, so the same measure computed in two of them agrees.

| Toolbox | What it is for | Docs |
|---|---|---|
| [Musical Gestures Toolbox](https://github.com/fourMs/MGT-python) (`musicalgestures`) | video and audio: motiongrams, videograms, motion analysis from ordinary video | [wiki](https://github.com/fourMs/MGT-python/wiki) |
| [ambiscape](https://github.com/fourMs/ambiscape) | soundscapes: the sonic ambience of a place | [wiki](https://github.com/fourMs/ambiscape/wiki) |
| [musiscape](https://github.com/fourMs/musiscape) | music collections: comparing many tracks and albums | [wiki](https://github.com/fourMs/musiscape/wiki) |
