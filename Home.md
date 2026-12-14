![Synthetic examples of micromotion output: a mocapgram of twelve markers, band-limited speed, a sway path with its 95% ellipse, stabilogram diffusion, respiration phases and axial circular statistics of sway axes](https://raw.githubusercontent.com/fourMs/micromotion/main/docs/img/micromotion_readme.png)

The micromotion wiki holds practical notes that change independently of a release, and notes too
specific or too opinionated for the reference documentation.

The reference documentation covers installation, the API and every method with its citation, at
[fourms.github.io/micromotion](https://fourms.github.io/micromotion/). Start there when new. The
wiki is for when something has gone wrong, or for why a default is what it is.

## The four pages

| Page | What is on it | Read it when |
|---|---|---|
| [Traps](Traps) | mistakes made in real analyses, grouped by cause, with the measurements from each case | a number looks plausible and something feels wrong |
| [Recipes](Recipes) | worked examples for questions that come up repeatedly | there is a task to do and a starting point would help |
| [Design decisions](Open-questions) | where a default came from, what is still unsettled, and where this package deliberately disagrees with another | a figure is about to be published, or numbers are being compared against someone else's |
| This page | the map, the one-paragraph summary, and how to contribute | first visit |

Traps and Design decisions cover some of the same ground from opposite directions. Traps says
what goes wrong and how to avoid it. Design decisions says which choice the package made and
why. Where both touch a subject, Traps carries the measurements and Design decisions links to
them.

## The one-paragraph summary

Quantity of motion is the average speed of a body part, band-limited to 0.2–5 Hz (`mm.BAND`),
in millimetres per second. Jerk and other high derivatives use `mm.WIDEBAND`, 0.2–10 Hz,
wherever the sampling rate can deliver it. Compute it with `mm.qom(data, fs, kind=..., unit=...)`.
Read files with `mm.read(path)`, which dispatches on content, not on the file extension.
Validate before trusting anything: `mm.validate.validate_series(...)`. Compare across datasets
only after `mm.to_rate(x, fs, mm.HARMONISED_RATE)`, and only within a matching body placement
and a matching task instruction, since those two constrain comparability far more than any
filter choice does. The last section of [Traps](Traps) gives the measured spread across
instructions and placements.

A first run needs no data file, since the package bundles a synthetic recording:

```python
import micromotion as mm

rec = mm.examples.standstill_record()          # a synthetic head marker, 6 minutes at 100 Hz
result = mm.qom(rec.data, rec.fs, kind=rec.kind, unit=rec.unit)
print(result.median_mm_s, result.mean_mm_s)    # mm/s
```

![The same body motion read as optical position at 100 Hz, as worn acceleration, and as position at 50 Hz: three bars at 2.29, 2.35 and 2.29 mm/s](https://raw.githubusercontent.com/fourMs/micromotion/main/docs/img/one-measure.png)

One synthetic body motion read as optical position, as worn acceleration, and at half the
sampling rate gives medians within 2.6% of each other. This is why micromotion is one
package and not three.

The three series come from one trajectory, so nothing differs except the pipeline. The figure is
therefore a poor guide to whether two real recordings can be compared. Placement and instruction
move a real number far more than the pipeline does.

## Version

`pip install micromotion`. The current version is the one on
[PyPI](https://pypi.org/project/micromotion/) and in the repository's `pyproject.toml`. It is
deliberately not named here, since a wiki page cannot be kept in step with a release. Print
`mm.__version__` and `mm.BAND` before trusting a batch of results, since the environment is part
of the result.

## Contributing

Issues and pull requests at [fourMs/micromotion](https://github.com/fourMs/micromotion). A case
where a default here gives a misleading answer is the most useful kind of issue to file, since
most of the defaults exist because someone hit exactly that.

## The other fourMs toolboxes

Separate packages with separate release cycles, built to be used together and sharing several
implementations, so the same measure computed in two of them agrees.

micromotion owns circular statistics for the family.
`ambiscape.circstats.circ_corr` is a re-export of `micromotion.circular.circ_corr`, not a second
copy, so a caller who swaps the import gets the same type and the same number. ambiscape imports it lazily and declares it as its `circular` extra, so ambiscape still
installs without micromotion. Only `entrain.directional_correlation` needs it.

| Toolbox | What it is for | Docs |
|---|---|---|
| [Musical Gestures Toolbox](https://github.com/fourMs/MGT-python) (`musicalgestures`) | video and audio: motiongrams, videograms, motion analysis from ordinary video | [wiki](https://github.com/fourMs/MGT-python/wiki) |
| [ambiscape](https://github.com/fourMs/ambiscape) | soundscapes: the sonic ambience of a place | [wiki](https://github.com/fourMs/ambiscape/wiki) |
| [musiscape](https://github.com/fourMs/musiscape) | music collections: comparing many tracks and albums | [wiki](https://github.com/fourMs/musiscape/wiki) |


## Citing micromotion

The package is archived on Zenodo. Cite the concept DOI, which always resolves to the newest
version: [10.5281/zenodo.21953120](https://doi.org/10.5281/zenodo.21953120).

Where the exact behaviour matters, name the version that was run as well. The version DOIs are
listed on the [Zenodo record](https://doi.org/10.5281/zenodo.21953120). `CITATION.cff` in the
repository carries the same information in machine-readable form.

## Reuse and boundaries

The README lists the parts of this toolbox that work on their own, under "Reusable parts", and states what the toolbox does not do, with the packages that do it. To combine micromotion with a toolbox outside the fourMs family, convert at the boundary. A pandas DataFrame is the common currency, and Kinetics Toolkit's `TimeSeries` and MNE's `Raw` both convert to and from one.
