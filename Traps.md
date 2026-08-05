Every item here is a mistake we have made in a real analysis, usually more than once. None of them
raised an error at the time, and each produced a number that looked entirely reasonable. The
figures are measurements from the cases concerned, given so you can judge whether the concern
applies to your own data rather than take it on trust.

Where a check exists for something, it is named.

## Units

Linear acceleration from a phone is usually m/s², not g. Most phone logging apps report the
gravity-removed channels in SI units and only the raw gravity channels in g. One data dictionary
said g, the analysis multiplied by 9.80665, and every quantity of motion in a year-long study was
that factor too large; the error outlived its own correction in two figure captions. Pass `unit=`
explicitly, or let the reader set it. Sanity check: the norm of the *gravity* channels should sit
at 1.00 if they are in g, and near 9.81 if they are not.

A harmonised layer that records the unit does not save you if the consumer assumes one. The
same error came back in a different shape. A derived table carried `unit` correctly per row, with
`mm` for optical collections, `m/s^2` for one accelerometer collection and `g` for two others, and
an analysis script hardcoded `unit="g"` when reading it. Everything from the m/s^2 collection came
out 9.80665 times too large. Read the unit from the data beside the numbers; a column that exists
and is ignored is no better than one that was never written.

And a units error can survive indefinitely inside a rank-based analysis. When that bug was
found, every Spearman correlation in the affected report was *unchanged*, because a rank statistic
is invariant to multiplication by a positive constant. Only the reported magnitudes were wrong.
That is a comfort and a warning: correlations will not tell you your units are broken, so if a
pipeline reports only rank statistics, nothing in it is checking your scale. Print a median in
physical units somewhere, and compare it against what the phenomenon should be, since quiet
standing is a few mm/s and not tens.

Silent emptiness is the failure mode to design against. In one afternoon a glob returned zero
files after a folder restructure, a second returned zero after a file-extension rename, and a
table join matched 1616 of 30639 rows because two files spelled the same track as `Drums 90` and
`DRUMS90bpm`. None raised. Each produced a plausible, smaller result. After any glob or join,
assert the count you expect, and fail loudly when it is not there.

## Sampling rates

Do not invert the median interval. Where timestamps are rounded to milliseconds, that
returns exactly 250 Hz for a 256 Hz recording, and 636 Hz for one arriving at 106. Count
samples over the elapsed span with `mm.measured_rate`.

A row rate is not a sensor rate, and a grid is neither. One phone logger writes a row whenever
*any* sensor updates, repeating the previous value in between, which gives about 170 Hz of rows
over a 50 Hz accelerometer, with 89 per cent of rows duplicated. Resample that to a uniform 100 Hz file and
nothing downstream can tell it is an upsample. Carry the measured sensor rate as its own column.

A fused channel runs at the speed of its slowest input. That logger's motion channel is linear
acceleration, derived by fusing accelerometer, gyroscope and magnetometer. The accelerometer runs
at 50 Hz, the gyroscope at 15, and the fused channel at 15. The ceiling is a property of the
channel recorded, not of the hardware, and the same instrument has a raw channel three times faster
underneath it.

**A fused channel's noise floor is a device fingerprint, and it will read as a calibration
difference.** This is the sharpest version of the trap and it cost most. Below about 15 Hz the
fusion has little signal left in a 0.2–5 Hz band, so what it reports at standstill amplitudes is
mostly its own floor — and that floor differs between handsets. Two phones recording the same
stillness came out 2.29× apart, which was written up as a device factor, carried a proposed
correction of 2.11 with a sensitivity range, and was confounded with the calendar. On the raw
accelerometer the same comparison is 0.855, pointing the other way. Three separate results in one
project turned out to be measuring that floor: a device factor, a fourfold head-over-chest gradient
that is really 1.12, and a pilot's 1.52 device ratio that is really 1.11.

The tell is that the bias is largest where the measurement is smallest, so no single correction
factor can work. If a device difference grows as the signal shrinks, suspect the channel before the
hardware.

Do not settle it by argument. The claim that the raw channel is tilt-contaminated and the fusion
removes that is testable with the gyroscope that did the fusing: reconstruct the tilt-induced
acceleration from the measured angular rate and see whether removing it moves the raw channel
toward the fused one. On one chest recording it accounted for 6 per cent of the raw channel's
band-limited content and removing it moved nothing. On the head of the same body it accounted for a
third. Measure it per placement.

Which channel is right still depends on the measure: the raw one carries gravity, so a lean
inflates band-limited *speed* about fourfold but inflates *jerk* only about 1.5×, because tilt is
low-frequency and jerk is high-frequency. `mm.read_phone` returns the accelerometer from 0.15.0;
before that it returned the fused channel silently.

Never upsample. An analysis that upsampled 20 Hz data to 25 Hz produced multifractal
widths up to 6.6 where the plausible range is about 1. Nothing failed. `mm.to_rate` raises
instead.

## Filters

Two conventions are in circulation and differ by about 15 per cent. A 10 Hz low-pass keeps
the slow postural drift; the 0.2–10 Hz band-pass does not. Both are legitimate; quoting a
number without saying which is not. An accelerometer can only use the band-pass.

A 10 Hz low-pass cannot be computed at 20 Hz, since the cutoff is Nyquist there and no
transition band remains.

## Sentinels

Each of these is a plausible-looking number that is not a measurement, and each has been read
as data:

- an optical marker "at the origin"—a zero coordinate triplet is a gap code
- a centre of pressure at exactly (0.5, 0.5)—that is the middle of a board with nobody on it
- a respiration sample at 0 or 1023—the converter's rails, not the waveform
- exact-zero accelerometer rows at the start of a phone recording

The readers convert all of them to `NaN`.

## Markers

Read by name, never by position. Marker order is not guaranteed to match a dataset's own
documentation: in one collection six files broke the documented 22-marker order, and a positional
quick-start mis-assigned markers in every one of them. `mm.read` returns names.

Check for duplicated marker names too. One file labelled two different participants, standing
1.2 m apart, with the same name. Every name-keyed reader silently kept one and dropped the other,
including `csv.DictReader`, the MoCap Toolbox and R's `read.delim`.

Repair gaps before averaging markers, not after. Averaging several markers into one position, a
"head" built from three head markers say, is routine and looks harmless. It is not, if the gaps
are still encoded as `0.000 0.000 0.000`, because the average destroys the evidence: the mean of
two real coordinates and one zero triplet is a perfectly finite point, and no later gap check will
flag it. Most pipelines repair at the end, which is exactly too late.

The bias is clean and multiplicative, because markers on one segment move together. With `n`
markers of which `k` are dead, the average moves at `(n - k) / n` of the true amplitude, so one
dead marker of three is exactly two thirds and a third of the motion disappears. Partial gaps
push the other way: each gap frame drags the average half a metre toward the origin and back,
which *inflates* the measure.

Both faces of this were live in one 86-session collection for years. 22 files had head-marker gaps,
four had a marker never tracked at all, and correcting it moved 19 files by more than half a per
cent, the largest by 79 per cent. Maximum quantity of motion fell from 38.9 to 15.2 mm/s.

The reason nobody noticed: the median moved by one per cent. A robust statistic is robust to
this too. Do not read a stable headline number as evidence that the recordings underneath it are
sound. `mm.validate.marker_average(markers)` checks a marker set before you combine it.

## Alignment

An offset derived from a noisy channel is a noisy offset, and it propagates into everything
downstream. Two instruments on one body were aligned by cross-correlating their cardiac curves,
which gave 126 s. Computed instead from the accelerometer the answer is 134 s, and at 126 s the two
sensors' motion appeared uncorrelated — a result that was written up as "these placements measure
unrelated things". At 134 s they correlate at 0.63. Check an offset with a second, independent
signal before building an argument on what it shows.

A documented clap time is only ground truth for the pair of clocks it was measured in. The 126 s
above was in the *camera's* timeline, and a report claimed it confirmed the derived figure "to the
second". The camera and the other instrument were started independently and only one recorded its
absolute start, so the two numbers were never comparable and the agreement was a coincidence.

Never cross-correlate two drifting signals directly. Over 200 pairs of *independent*
random walks, the best-lag correlation had a median of 0.47, exceeded 0.5 forty per cent of
the time and reached 0.98. `mm.xcorr_lag` differences its inputs by default; the same pairs
then never exceed 0.16.

A sharp correlation peak is not evidence. Two peak-sharpness measures were tried and both get it
backwards. A drifting series correlates highly with itself at every nearby lag, so its true peak
looks unremarkable, while white noise gives a flat curve whose maximum looks strikingly sharp.

## Binning

Flag the partial final bin. Including it once inflated a deposited series three- to
fourteenfold. `QomResult.binned` marks it `partial`, and marks the filter-contaminated ends
`filter_transient`.

## Statistics that return an impossible value

A wrong number that is out of range is the lucky case, because it can be spotted. Two of these
turned up in the package in August 2026, and both had been believed for months.

`axial_rayleigh` returned NEGATIVE p-values before 0.13.0. It used Zar's small-Z series, which is a
first-order correction valid for small `Z` and goes negative once `Z² − 2Z` exceeds `4n`, which is
to say whenever the axis is strongly preferred, and that is exactly the case the test exists to
detect. It had reached published output, since a report printed a negative probability for every one
of six championship editions. We fixed it by taking the p-value from `circular.rayleigh`, so that
the package carries one Rayleigh approximation rather than two.

The general form: an approximation with a stated validity range will not tell you when you have left
it. If a formula was derived for small values and you are applying it to large ones, check the
output against its own definition, since a probability outside [0, 1] is the visible tip of that.

## A spectral peak on a red spectrum

`respiratory_peak` did not measure breathing before 0.13.0, and this is worth understanding rather
than just avoiding, because it applies to any slow rhythm.

A periodogram of belt or body motion is red: power falls with frequency. A breathing bump therefore
sits on a much larger downward slope, and the maximum of a decreasing function over an interval is
its left endpoint. Measured against sixteen thoracic belts, the spectral version returned a median
7.5 breaths per minute against the belts' own timing of 16.8, and ranked participants at Spearman
−0.32, which is worse than useless, since it carried no information about who breathed faster.

We measured four repairs and rejected all four: raising the band floor to 0.20 Hz, band-passing
before the periodogram, taking the most prominent local maximum instead of the global one, and
dividing out a fitted power law. The second is worth remembering on its own, since band-passing
cannot help, because the maximum inside a band is unaffected by filtering inside that same band.
People propose it anyway.

Two symptoms to recognise: values landing exactly on the band's lower edge, and a rank correlation
near zero against any independent measure of the same thing. `cardiac_peak` does not have this
problem, because its band sits above the slope and the ballistocardiac impulse is a real peak.

## Degrees or radians

`balance.axial_rayleigh` takes degrees. `circular.rayleigh_axial` takes radians. Given their own
units they agree with each other and with the textbook to 2e-16.

Feeding radians to the degrees function does not raise. It converts already-small numbers a second
time, collapsing every angle towards zero, and `R` runs towards 1, which reads as an extremely
concentrated axis. That was reported for months as the two functions disagreeing about the method.
An implausibly high resultant length is the symptom.

## The environment is part of the result

An installation turned up in August 2026 with `micromotion` 0.8.2 in it, carrying
`BAND = (0.2, 10.0)`, a band the corpus had abandoned. Anything reading `mm.BAND` there would have
computed at the wrong band silently, and only `mm.WIDEBAND` would have raised, because it did not
exist yet.

Before trusting a batch of results, print `mm.__version__` and `mm.BAND`. Note that an editable
install reports stale packaging metadata, so `importlib.metadata.version` can disagree with
`__version__`; the latter is right.

## The statistic is not a detail

Do not compare a mean against a median, and say which you used. On a year of daily
standstill, holding pipeline, band and integration fixed and changing only the statistic, the
mean and the median rank the 365 days at a correlation of 0.44. The mean runs 1.59 times the
median typically and 6.8 times at worst. They answered the study's headline question
differently: across the year the median declines (rho = -0.17, p = 0.003) and the mean does not
move at all (rho = +0.01, p = 0.83). The mean follows the occasional fidget, the median the
baseline sway. A paper was dropped on the mean's answer.

## Deposited data is not always what it says

Check that a standstill recording is standstill throughout. Exports get trimmed by hand, or
not at all, and what survives at the edges is people walking into position and settling. Of 1464
recordings in one corpus, 680 move at more than twice their settled level at an edge, and one
ends at 1608 mm/s against a settled 3.06, which is walking. A whole-recording median hides it completely.
`mm.validate.edge_motion` finds them and `mm.validate.settling_time` says how much to trim.

A fixed trim is a guess. One collection trims twelve seconds for a synchronisation clap. The
measurement says twenty-five at the median and thirty-five at the ninetieth percentile.

A ratio test needs an absolute floor. On a near-motionless reference marker, twice the
settled level is still nothing. Two flags in one corpus are 2x on 0.1 mm/s.

A record's title tells you which paper it was filed under, not what is in it. One published
dataset is titled after a methods paper comparing two motion-capture systems, and its description
calls it technical comparison data. What it actually holds is the primary data of a dance
experiment: three takes of nine to ten people, one head marker each, at 200 Hz, plus twenty
inertial units recording continuously for two hours. The methods paper says as much in passing,
that the experimental results "will be published elsewhere", and elsewhere is two other papers
that the record does not cite. Even the people who deposited it remembered it as a bench test of
sensors, because that is what its heading says.

The motion settles it in minutes, and the tests generalise to any record whose framing you doubt.
Sustained speed against the instrument's own noise floor separates a body from an object: these
markers hold 175 to 470 mm/s for ten minutes where a static marker at that rate reads 2.5 on the
same unfiltered measure. Pairwise separation separates several bodies from one rigid object being
moved: these sit 0.7 to 3.8 m apart with the spacing varying by 10 to 31 per cent, where a rig
holds its spacing. And a shared spectral peak separates people responding to a common stimulus
from anything else: 26 of 29 marker-takes peak at 123 to 126 BPM in vertical motion, which is a
dance track, and ten separated points cannot share a tempo by accident.

Do this before quoting a record's contents from its title, and especially before writing that
description into something citable.

## Conversions that lose data silently

C3D stops at 65 535 frames. The count is a 16-bit field, so a conversion through C3D
truncates at 327.7 s of a 360 s recording and says nothing. Seven sessions were nearly deposited
that way, complete-looking and missing their last thirty-two seconds. Prefer a direct export, and
treat a frame count of exactly 65 535 or 65 536 as a bug rather than a coincidence, which is what
`mm.validate.frame_count` does.

## Comparisons that look fine and are not

Task instruction dominates everything. In one corpus: "stand as still as possible" gives
4.4 mm/s, "stand in a relaxed posture" 4.8, "you may sway" 39–42, and a performance including
walking 13.8. No filtering makes those comparable.

Placement changes what the number is about. A head marker and a chest sensor correlate at
0.06, while two units on the same skull correlate at 0.93.

A body-worn accelerometer cannot separate leaning from moving. Measured against a
gyroscope, tilt inflates the figure by 1.56×. `mm.tilt_fraction` quantifies it when a
gyroscope is present.

## Group statistics

Do not test a group stilling statistic against 0.5. People standing still are not a coin
flip: movement decays after any excursion, so at a randomly chosen moment rather more than half
of a group is already slowing down. Testing against a half finds an effect in any recording.
Use `sliding_null`, which computes the same statistic at every moment of the same recording.

Do not average pairwise correlations to answer "did they move together". That loses the
timing, which is usually the question. `coincidence_test` keeps it.

Do not shuffle samples to build a group null. That destroys each person's own rhythm along
with the alignment, so it tests a hypothesis nobody holds. Shift each person by an independent
bounded offset instead: individual structure survives, only alignment breaks.

## Bands and statistics interact

Do not optimise a band edge on one statistic and then report another. Sweeping the lower
edge on medians gives an optimum at 0.2 Hz, where the between-dataset spread is 2.1 per cent
and the mean's is 4.6. At 0.3 Hz it is the reverse. Whichever you tune on is the one to report.

A lower band edge needs a longer recording. The filter transient scales with it: 27 seconds
at each end at 0.3 Hz, 40 at 0.2. Below about two minutes at 0.2 Hz there is no clean interior
at all, and `QomResult.binned` will flag every bin.

Check a lower edge against integration drift before adopting it. That is what the edge is
for. The mean-to-median speed ratio is a cheap proxy: it climbs when drift leaks through. It
sits at 2.00 at 0.3 Hz and 2.07 at 0.2, which is flat enough to be safe.

## Coordinate frames

The vertical axis is not always Z, and the system does not tell you which. OptiTrack's Motive
defaults to Y-up and Qualisys to Z-up, but Motive is configurable, and in this corpus the *same*
OptiTrack produced Y-up files at one championship and Z-up at another two years later. The frame is
a property of how the rig was configured that day. Check the data: a standing head marker sits at
about 1.5–1.9 in whatever unit is in force, on whichever axis is vertical.

A Y/Z swap is not a rotation. Swapping two axes is a *reflection*: it mirrors the horizontal
plane, so every sway direction reverses sign and every rotational statistic inverts, while every
magnitude, speed, range and quantity of motion stays exactly as it was and gives no hint at all.
Use `X -> X, Y -> -Z_old, Z -> Y_old`, which preserves handedness.

The check is that QoM must not move. Quantity of motion is the magnitude of a 3-D speed, so it
is invariant under rotation: it must come out unchanged to floating-point precision. That one test
separates a rotation from a reflection, from a naive swap, and from a unit error, all of which
otherwise produce data that looks entirely reasonable.

## Fixing data at source breaks everything that compensated for it

If a dataset has a known wrinkle, the wrinkle gets worked around downstream, and those workarounds
are invisible until you fix the data. One edition's Y-up frame had been compensated in ten
separate analysis scripts through a `VERT={"2019": 1}` mapping, and in the toolbox itself through a
`Y_UP_COLLECTIONS` constant. Rotating the files without finding all eleven would have converted
eleven correct analyses into eleven wrong ones, and silently at that, since the compensation and
the fix cancel to something plausible either way.

Grep for the compensation before changing the data, and empty it in the same commit. Then find
a value that must be identical before and after and check it: here, one edition's row in a
demographics table was byte-identical across the change, which only holds if both halves are right.

## An empty result is not an error

Several of this project's longest-lived bugs were a glob that matched nothing:

- a balance-board script globbed `*.tsv` after the files were renamed `.txt`, and produced an empty
  analysis rather than a failure, for weeks, while its old output was still being cited;
- two championship scripts globbed `*.csv` for an edition re-exported to `.tsv`, and dropped that
  whole edition from a cross-edition comparison without a word;
- a Sverm figure globbed a folder that had been reorganised into subfolders, and failed with an
  `IndexError` deep in the plotting, which looks like a bug in the figure and not a missing path.

Raise on an empty file list. `if not files: raise SystemExit(...)` costs one line and turns a silent
wrong answer into a stack trace.

## Static reference markers are not participants

Optical sessions often track a tripod or a microphone stand as a reference. It is a marker like any
other, and it lands in the same table as the people. In one edition 16 of 132 "recordings" were the
tripod; they drag the mean QoM down 12 per cent while barely moving the median, which is exactly the
pattern that survives a sanity check.

They are also useful, since a static marker measures the noise floor. Two independent sites here
agree it is about 0.12 mm/s, roughly 42x below the human signal, so anything below ~0.25 mm/s in an
optical standstill recording is instrumentation rather than a person.

**Excluding them by name is not enough, because the name list is never finished.** A harmonised
layer excluded `static`, `floor`, `board` and `Corner*`, and the same corpus also uses `St01`-`St04`,
`St1`-`St3`, `ST1`, `ST2` and `Tripod`. Eighty-four tripod recordings sat in it as participants for
months, 37 per cent of one edition. Medians hid it exactly as described above: that edition's median
moved from 4.05 to 4.87 mm/s when they were removed, while its mean moved from 3.12 to 4.90.

Two things follow. Pair the name rule with a physical one and check them against each other: no
human reads below about 1 mm/s in a standstill recording, the 84 markers spanned 0.024 to 0.306 and
the 649 people spanned 2.33 to 17.71, and an order of magnitude of empty space between the two
populations is what makes the name rule trustworthy. When they ever disagree, one of them is wrong.

And notice what finds it. Every median in that project had been ignoring the tripods successfully
for months. What exposed them was the first log-scale statistic anyone ran, which reported a ratio
of 4.45 between two editions whose medians agreed to 20 per cent. A robust statistic is robust to
your data defects too, which means a corpus that only ever reports medians will not discover them.

## Settling times are time-to-event data, and the slow cases are the ones you drop

A settling-time loop that scans for the moment a signal reaches its baseline has to do something
when the moment never arrives. Leaving the value as NaN and taking a median of the rest is the
obvious choice and it is biased, because the recordings that never settle are the slowest ones.

Measured: 49 of 315 daily recordings never reached the criterion inside their 480 s window. The
median of the 266 that did is 190 s; carrying the other 49 as right-censored gives a Kaplan-Meier
median of 209 s, 9.7 per cent higher. The bias has a direction as well as a size, and it always
points the same way.

The fix is Kaplan-Meier rather than a median, and the check is that a case which had not settled by
the end of its window still tells you the settling time exceeds the window. That is information, and
dropping it is what produces the bias. Where two datasets have different observation lengths, the
censoring differs too, so a ratio of two medians across them is not comparable and a model carrying
the censoring is.

## A null without a bound is not a finding

Reporting that an effect was not detected says nothing about its size unless you also say what size
you could have detected. Two cheap numbers make the difference, and neither needs new data.

The smallest detectable effect is a property of the design: at 80 per cent power and alpha 0.05, a
correlation study needs about n = 85 to detect r = 0.30, and at n = 16 nothing below about r = 0.65
is reachable. A Bayes factor then says which hypothesis the data favours rather than only whether
the null survived.

Across seven nulls in one corpus, six were genuinely supported once computed this way and one was
not, and the split was entirely by sample size rather than by subject: n = 696 gave BF01 = 19.9 with
anything above r = 0.11 excluded, while n = 16 gave BF01 = 2.9 with a floor of r = 0.65. The second
described the study and not the bodies. If several nulls are being presented together as one
repeated finding, check that they are equally supported before letting the weakest borrow the
strength of the strongest.

## A report and the file it was generated from can disagree

A written report is a snapshot; the stats file beside it is regenerated. They drift. One report here
said N = 637 where its own stats file said 639, because the report was three weeks older, and the
report was the version quoted into a book chapter. Neither file is wrong on its face, and only the
pair is.

Say in the report which file is authoritative, and re-run before citing. Better, have the report
generated by the same script that writes the numbers.

## A group mean over markers is not a mean over the markers you can see

`group_qom` averages the per-marker speed over every marker that produced a series, and that set is
fixed for the whole recording. Occlusion does not remove a marker from the divisor, because
`band_limited_qom` interpolates the gaps first, so an occluded stretch becomes a straight line
contributing almost no speed while the denominator stays the same. The group's motion therefore
tracks how much the cameras saw.

Measured, on twelve synthetic markers sharing a trajectory with half of them blanked for the middle
third: the figure falls 16.4 per cent, and the group speed series correlates +0.703 with the
per-frame count of visible markers, against −0.005 on the same data unoccluded. The same signature
was found in a real dance recording where a median of 14 of 32 markers were visible, correlating
+0.44 to +0.62.

The asymmetry is the part that catches people. A marker that is absent *entirely* is dropped from
the divisor. A marker that is absent *part of the time* is not, and that is the common case. Note
that `validate.marker_average` documents the identical bias one level up, for spatial averaging,
and records that four recordings read 33.3 per cent low for years before anyone noticed.

Fixed in micromotion 1.0. `group_qom` now defaults to `normalize="visible"`, which excludes each
marker at the frames where that marker was absent, and lands within 0.8 per cent of the unoccluded
value. `normalize="worn"` performs the old computation, for reproducing a figure published before
1.0. The number changed, so say which you used.

Two things the fix had to get right, both worth knowing if you write something similar. The mask has
to move with decimation: the default band decimates anything at 200 Hz or above, and a presence mask
left at the input rate masks the wrong frames, which is worse than not masking. And a guard band
around each gap, for filter ringing, turns out not to be needed: 10, 25 or 50 samples change the
result by under one per cent.

## A docstring is documentation that ships, and nothing was checking it

Two `qom` docstrings told readers the upper band edge defaulted to 15.0 Hz for five days after it
became 5.0, and those strings render straight into the generated API page, so the published
documentation described a band the code did not use. One docstring contradicted itself in the same
paragraph, its note saying defaults follow `filters.BAND` while its parameter list quoted a literal.

A test already checked that every default equals `BAND`. It passed throughout, because it read
signatures and never read prose. The lesson is not "write better docstrings" but that a docstring
stating a number is a claim and needs the same treatment as any other: state the constant by name,
and if you must give the number, have something compare it against the code.

The doctest that asserted the old band could not fail either. Doctests were not collected, and
turning on `--doctest-modules` alone still collected nothing, because `testpaths` scoped the run to
`tests` while the doctests live in `src`. A setting that looks like coverage and runs nothing is
worse than no setting.

## Numbers hardcoded into a figure drift away from the caption

A figure script that declares itself "self-contained (no data files)" and embeds its values will
eventually contradict the text around it. One here plotted a 6.8 mm/s reference line under a caption
that had been corrected to 5.0, and nothing noticed because nothing connected them. An audit found
37 of 38 generated figures older than either their generator or the data layer.

Read the values at draw time and print them, so the caption can be checked without opening the PDF.
And make figures a prerequisite in the build: `make` tracking only `.tex` files means a regenerated
plot never triggers a rebuild.

## Reliability can certify an artefact

A jerk value computed on a 100 Hz grid over a 15 Hz sensor scored 0.983 on split-half reliability,
first half of a recording against the second. That was the second highest of any collection in the
corpus, and it was read as proof the measure was not amplified noise.

It was the reliability of the upsampling. Interpolation is deterministic, so its artefacts repeat
perfectly between the halves of a recording. The honest value, from a channel that could carry the
band, was 0.909, which is *lower*. A deterministic artefact is the most stable thing in any
pipeline.

Reliability tells you a measure is stable, not that it measures the thing you named it after. An
odd-against-even-windows statistic *within* a recording does not share the failure mode, because
interpolation kinks contribute equally to both halves.

## A verdict written as a constant string

One script printed `(flat -> NO habituation)` and titled its figure `FLAT ... (no habituation)` as
literal text, whatever the statistics came out as. They came out r = −0.114, p = 0.038, and the
same number was cited elsewhere in the same project as evidence *for* the effect. Both files were
right about the arithmetic, and the contradiction was invisible because re-running the script could
never change the sentence.

Derive verdict text from the value. A conclusion that cannot be falsified by re-running the code is
not a result.

## A deliverability gate in only one place is not a gate

A scan computed a wideband jerk for every recording whether or not its rate could carry the band,
leaving the check to the consumer. The obvious consumer filter, "the value is not null",
readmitted every recording the gate was meant to exclude, because the scan had produced a number
for all of them.

Enforce deliverability where the value is produced *and* where it is consumed, and test against the
measured sensor rate rather than against nullity.

## One hardcoded constant can manufacture a significant result

A script analysing a collection recorded at two different sampling rates carried `FS = 20.0` and
applied it to every file. The 100 Hz half was scaled by 20 instead of 100 and band-passed at the
wrong frequencies, so it read about five times too still.

The consequence was not a wrong number, it was a *finding*. The mis-scaled batch had both lower
apparent motion and shorter inter-person spacing, so a proximity hypothesis, asking whether people
standing closer together stand stiller, came out at Spearman +0.382, p = 0.0009. Within each batch
separately the correlation was non-significant and of opposite sign. It was a line drawn
between two clusters. Corrected, the effect is +0.144, p = 0.25.

Read the rate from each file. And when a pooled correlation is much stronger than any of its
subgroups, suspect Simpson's paradox before celebrating.

## The version string lives in two places

`pyproject.toml` and `__init__.py` both carry it, and a release that bumps one and not the other
ships a package reporting the previous version. Anything recording "produced with micromotion X"
then records the wrong X. Assert they agree in a test.

## A checker that has never failed is not evidence

Four separate checks in this project passed for weeks while measuring nothing useful, and all four
were found the same way: by feeding them the exact input they were built to reject.

- A book-evidence audit reported zero unmatched claims out of 189. Every claim is stated at one to
  three significant figures and the evidence base is megabytes of tables, so everything matched by
  chance. Measured properly, invented numbers of the same shape matched 100 per cent of the time.
- A record's self-check had a step headed "do the derived tables follow from the raw data?" that
  checked row counts and segment overlaps. It answered a different question under the right
  heading, and two records sat on a superseded filter band for four days with it passing.
- A reproduction check imported a generator and then band-passed with the band written out as
  literals, so it held its own copy of the constant. Change the band in the generator and the check
  recomputed the old numbers, matched the stored table, and reported success. It caught a corrupted
  value and a missing file, so it was not obviously broken.
- A cross-check against a spreadsheet asked for two columns the spreadsheet had not carried since it
  was restructured. It raised whenever the drive was attached and returned empty whenever it was
  not, so it had only ever been quiet when there was nothing to check.

Before trusting a check, break the thing it watches and confirm it says so. If it shares a constant
with the code it checks, take the constant from that code rather than copying it.

## A check calibrated to one phrasing reports every other phrasing as silence

The trap above is a check that never fails. This is its mirror, and it is the easier of the two to
act on wrongly, because its output looks like a worklist rather than like nothing.

A documentation checker reported 23 defects across a set of archival records, eleven of them
records that "never state how many people were recorded". Ten of the 23 were not defects. The fact
was in the record's opening sentence, in a form the pattern could not see. It required a digit
before a noun, so "recordings of two people" and "four performers" were invisible; it required
that order, so "Participants: ~58" was invisible too. A second check asked whether the task was
stated but accepted only standstill vocabulary, so it asked equipment-validation records to
describe a task they never had, their subjects being a marker on a stand or twenty sensors tapped
together on a bench.

The cost is not the wasted reading. It is that the obvious response, adding the missing sentence,
writes a redundant fact into a record that already stated it while feeling like a repair.

Two habits help. Before acting on a report that a fact is absent, open one flagged item and look
for the fact; if it is there, the finding is about the checker. And whenever a pattern is widened,
confirm it can still fail by removing the fact from a real file and watching the check flag it,
because a pattern loosened until the report goes quiet is a pattern that matches anything.

## A claimed maximum that equals a measured median is a median

"The band change moves quantity of motion by at most 2.3 per cent" was the stated justification for
marking eighteen reports as stale rather than re-running them. Measured across 466 person-recordings
it is a median of 1.3 per cent, a ninetieth percentile of 3.2, and a maximum of 9.1 — so 19 per cent
of recordings exceed the "bound" and the largest exceeds it fourfold.

The tell was available before anyone measured. A rebuild had just reported a median of 2.31 per cent
for one collection, which is the "bound" to three significant figures. When a claimed maximum
coincides with a measured median, it is a median that lost its label, usually by being measured on
one collection and then written down as though it held for all of them.

State which statistic a figure is, and on what population. "At most" is a promise.

## A sample taken off the front of a sorted list is a sample of the beginning

A settling-time measurement capped each collection at 60 recordings with `paths[:60]` on a sorted
list. For a year of daily recordings that is days 001 to 060 — the opening two months, on the
handset that was replaced on day 35 — and the resulting figure was quoted as the year's settling
time and used to justify a trim. Re-measured on an evenly spread sample it moved from 38 s to 35.

The conclusion survived, which is the point: this is not a dramatic failure, it is a quiet bias that
would have been invisible if it had been larger. Sorted lists are usually sorted by something
meaningful — time, participant, edition — so the first N is a subgroup, not a sample. Take every
k-th, and print the cap, because a truncation that never appears in the output reads as coverage.

## A summary that counts more than the artefact holds

A sweep printed a fifty-report summary while its output table held forty-seven, because the branch
handling reports with nothing to run returned early and skipped the write. The same job had earlier
lost every result it had produced when it was interrupted, in a script whose docstring said it was
safe to interrupt: that was true of the work and false of the results, which were written once at
the end.

Check a summary against the file it claims to describe, not against itself. And for anything long
enough to be interrupted, persist after each unit and resume from what is there — a job that keeps
hours of results only in memory is not resumable, whatever it says about itself.

## A check that reads the first line of a file has not read the file

An audit whose job was to stop internal working paths shipping inside archival records read one line
of each table, on the sound reasoning that a column of free text can contain anything and reading
all of it finds the corpus rather than the defect. What the reasoning missed is that a table can
open with a `#` comment block, so its prose starts on line 2. Twenty-seven deposited tables named an
internal folder inside such a block, and the audit had reported them clean every time it ran.

A second check on the same tree had the same blind spot in the same kind of file, found the same
day: it took a preamble line as the header row and filed the comment text as a defined term, so a
dictionary with a preamble documented nothing at all.

When a check reads part of a file, write down which part and why, then ask whether the file has a
shape that puts the interesting content outside it. Header, preamble and body are three things, and
a format that allows a preamble will eventually have one.

## A lookup that matches nothing looks exactly like a lookup with nothing to find

A table of measured analysis windows was keyed on `(record, file, subject)`. The reader that
consumed it changed what it put in `file` — one row per session became thirteen rows per session,
each with a segment suffix — and every key stopped matching. Nothing failed. A window that does not
match is simply not applied, so the file sat there looking current while none of the 160 rows
received the trim it described.

The mirror image arrived by the same route: a record added to the reader after the windows were
built had no windows at all, while everything beside it did. That asymmetry sat inside a headline
comparison, with one side trimmed and the other not.

Neither is visible from either file alone, and both are one line to detect: count how many rows
actually joined. A join that silently drops to zero is the most expensive kind of silence, because
the output stays plausible.

## A definition copied for good reasons is still a fork

An archival record must run for someone who has only that folder, so it may not import the toolbox
that defines the measurement; the band-pass, the derivative and the gap handling are written out
inside the record. That is the right call and it creates a fork that nothing keeps in step.

The failure is quiet in both directions. Change a constant in the toolbox and the copies go on
computing the old definition; each record's own check imports its own generator, so the record stays
internally consistent while drifting away from the corpus it belongs to. Nothing fails, and neither
side can see it.

Compare the two numerically rather than textually, on signals with content outside the band, and
make a copy that contributes no comparison a failure rather than a pass. Writing that check found
three things nobody had written down: two records filter along the last axis rather than the first
and cannot take a 2-D array at all; one takes acceleration in m/s² where the others take g; and one
integrates with the trapezoid rule where the others use the rectangle, a systematic fraction of a
per cent apart. All three are legitimate. None was recorded anywhere.

Watch for constants that are inert at the rates you test. A Nyquist margin does nothing when the
band ceiling sits far below Nyquist, so drift in it is invisible at every rate the corpus uses, and
the comparison has to be run where the definitions actually differ rather than only where the data
happens to live.
