Every item here is a mistake made in a real analysis, usually more than once. None of them raised
an error at the time, and each produced a number that looked entirely reasonable. The figures are
measurements from the cases concerned, given so that a reader can judge whether the concern
applies to their own data rather than take it on trust. The sections group the traps by cause, since
most are one cause wearing different clothes. Where a check exists for something, it is named.

## A number does not carry its units, its axes or its angles

Linear acceleration from a phone is usually m/s², not g, since most logging apps report the
gravity-removed channels in SI units and only the raw gravity channels in g. One data dictionary
said g, the analysis multiplied by 9.80665, and every quantity of motion in a year-long study was
that factor too large, an error that outlived its own correction in two figure captions. Pass
`unit=` explicitly, and check that the norm of the *gravity* channels sits at 1.00 in g or near
9.81 in SI.

Recording the unit does not help if the consumer assumes one. A derived table carried `unit`
correctly per row, `mm` for optical collections, `m/s^2` for one accelerometer collection and `g`
for two others, and an analysis script hardcoded `unit="g"`, so everything from the m/s^2
collection came out 9.80665 times too large.

Rank statistics hide the error completely. When that bug was found every Spearman correlation in
the affected report was *unchanged*, ranks being invariant to a positive constant, and only the
magnitudes were wrong. Print a median in physical units, since quiet standing is a few mm/s and not
tens.

Angles are the same problem. `balance.axial_rayleigh` takes degrees and `circular.rayleigh_axial`
radians, and in their own units they agree with each other and with the textbook to 2e-16. Feeding
radians to the degrees function does not raise: every angle collapses towards zero and `R` runs
towards 1, which reads as an extremely concentrated axis and was reported for months as the two
functions disagreeing about the method.

The vertical axis is not always Z, and the system does not tell you which. OptiTrack's Motive
defaults to Y-up and Qualisys to Z-up, but Motive is configurable, and in this corpus the *same*
OptiTrack produced Y-up files at one championship and Z-up at another two years later. A standing
head marker sits at about 1.5–1.9 on whichever axis is vertical, in whatever unit is in force.

A Y/Z swap is a reflection and not a rotation. It mirrors the horizontal plane, so every sway
direction reverses sign and every rotational statistic inverts, while magnitude, speed, range and
quantity of motion are untouched. Use `X -> X, Y -> -Z_old, Z -> Y_old`, and check that quantity of
motion has not moved to floating-point precision, which it cannot, being the magnitude of a 3-D
speed. That one test separates a rotation from a reflection, a naive swap and a unit error.

## The channel is not the phenomenon

Each of these is a property of the channel you recorded rather than of the body you recorded it
from, and each reads as a fact about people.

Do not invert the median interval for a sampling rate. With timestamps rounded to milliseconds that
returns exactly 250 Hz for a 256 Hz recording, and 636 Hz for one arriving at 106. Count samples
over the elapsed span with `mm.measured_rate`.

A row rate is not a sensor rate, and a grid is neither. One phone logger writes a row whenever
*any* sensor updates, repeating the previous value in between, giving about 170 Hz of rows over a
50 Hz accelerometer with 89 per cent of rows duplicated, and resampled to a uniform 100 Hz file
nothing downstream can tell it is an upsample. Carry the measured sensor rate as its own column.

A fused channel runs at the speed of its slowest input. That logger's motion channel fuses
accelerometer, gyroscope and magnetometer; the accelerometer runs at 50 Hz, the gyroscope at 15,
and the fused channel at 15, while the raw channel underneath it is three times faster.

Its noise floor is then a device fingerprint that reads as a calibration difference, which is the
version of this that cost most. Below about 15 Hz the fusion has little signal left in a 0.2–5 Hz
band, so at standstill amplitudes it mostly reports its own floor, and that floor differs between
handsets. Two phones recording the same stillness came out 2.29× apart, written up as a device
factor, carrying a proposed correction of 2.11 with a sensitivity range and confounded with the
calendar; on the raw accelerometer the same comparison is 0.855, pointing the other way. Three
separate results in one project were measuring that floor: that device factor, a fourfold
head-over-chest gradient that is really 1.12, and a pilot's 1.52 device ratio that is really 1.11.
The bias is largest where the measurement is smallest, so no single correction factor can work.

Do not settle it by argument. Whether the raw channel is tilt-contaminated is testable with the
gyroscope that did the fusing: reconstruct the tilt-induced acceleration from the measured angular
rate and see whether removing it moves the raw channel toward the fused one. On one chest recording
it was 6 per cent of the raw channel's band-limited content and removing it moved nothing; on the
head of the same body it was a third. Which channel is right also depends on the measure, since the
raw one carries gravity, so a lean inflates band-limited *speed* about fourfold and *jerk* only
about 1.5×, tilt being low-frequency and jerk high-frequency. `mm.read_phone` returns the
accelerometer by default; `channel="fused"` asks for the other.

An accelerometer bundled with another sensor is specified for that sensor's purpose. The Delsys EMG
units in a 2017 standstill recording carry a three-axis accelerometer quantised to a step of
0.0395 m/s², identical on all twelve axes, so each axis holds between eight and forty-nine distinct
values across 720000 samples while the muscle channel beside it holds about fifty thousand. The
band-limited head acceleration being measured has a median of 0.033 m/s², so one quantisation step
is larger than the entire signal and attributing a sensor to a person from those accelerometers is
impossible in principle; the symptom is a correlation of 0.03 that reads exactly like a real null.
Check the quantisation step against the amplitude you need before planning anything on a secondary
channel.

Never upsample. An analysis that upsampled 20 Hz data to 25 Hz produced multifractal widths up to
6.6 where the plausible range is about 1, and nothing failed. `mm.to_rate` raises instead.

Plain interpolation is not a resampler even when it goes downward. Putting 256 Hz chest
accelerometer axes onto a respiration belt's 25.6 Hz clock with `np.interp` performs no low-pass
first, so everything above the new Nyquist folds into the band below it, and it was measured doing
exactly that: the folded sensor noise landed in the cardiac band, the band the comparison was
about, before an anti-aliased FIR decimation replaced the interpolation. Interpolation is for
filling a short gap on a clock you are keeping; a rate change needs the low-pass, which is what
`mm.to_rate` does — and it refuses to upsample besides. (2026-08-13.)

Two filter conventions differ by about 15 per cent, a 10 Hz low-pass keeping the slow postural
drift where the 0.2–5 Hz band-pass does not. Both are legitimate and quoting a number without
saying which is not. An accelerometer can only use the band-pass, and a 10 Hz low-pass cannot be
computed at 20 Hz at all, the cutoff being Nyquist there.

Do not optimise a band edge on one statistic and then report another. Sweeping the lower edge on
medians gives an optimum at 0.2 Hz, where the between-dataset spread is 2.1 per cent and the mean's
is 4.6, while at 0.3 Hz it is the reverse. A lower edge also needs a longer recording, the filter
transient being 27 seconds at each end at 0.3 Hz and 40 at 0.2, so below about two minutes at
0.2 Hz there is no clean interior at all. Check the edge against integration drift, which is what
it is for: the mean-to-median speed ratio climbs when drift leaks through, and it sits at 2.00 at
0.3 Hz and 2.07 at 0.2, flat enough to be safe.

Flag the partial final bin, since including it once inflated a deposited series three- to
fourteenfold. `QomResult.binned` marks it `partial`, marks the filter-contaminated ends
`filter_transient`, and flags every bin of a recording too short for its band.

## Absence is informative, and averaging hides it

A missing sample is not a smaller sample. It is a value the pipeline invents, by interpolation or
by averaging, and the invented value biases the result in a direction you can predict.

![Path length and median quantity of motion on a synthetic recording with nine short runs of frames written as zero triplets: the path length rises tenfold while the median rises fourteen per cent](https://raw.githubusercontent.com/fourMs/micromotion/main/docs/img/zero-triplets.png)

The picture is the argument for reporting a median and for reading gaps as `NaN`. One tenth of
one per cent of frames written as `(0, 0, 0)` — nine bursts of four — multiplies the path length
by ten, from 3.41 m to 34.00 m, while the median quantity of motion moves 14 per cent, from 2.29
to 2.60 mm/s. Each gap is a pair of teleports out to the origin and back, and a path length sums
every one of them at full weight. The median is not immune, only far less sensitive; nothing
here makes a contaminated recording safe to use.

Some absences arrive as plausible numbers. Each of these is a sentinel that has been read as data,
and the readers convert all of them to `NaN`:

- an optical marker "at the origin", where a zero coordinate triplet is a gap code
- a centre of pressure at exactly (0.5, 0.5), the middle of a board with nobody on it
- a respiration sample at 0 or 1023, the converter's rails rather than the waveform
- exact-zero accelerometer rows at the start of a phone recording

Read markers by name, never by position, since marker order need not match a dataset's own
documentation: in one collection six files broke the documented 22-marker order and a positional
quick-start mis-assigned markers in every one of them. `mm.read` returns names. Check for duplicated
names too, since one file labelled two different participants, standing 1.2 m apart, with the same
name, and every name-keyed reader silently kept one and dropped the other, including
`csv.DictReader`, the MoCap Toolbox and R's `read.delim`.

Repair gaps before averaging markers, not after. A "head" built from three head markers looks
harmless, but if the gaps are still encoded as `0.000 0.000 0.000` the mean of two real coordinates
and one zero triplet is a perfectly finite point that no later gap check will flag, and most
pipelines repair at the end, which is exactly too late. The bias is multiplicative, since markers
on one segment move together: with `n` markers of which `k` are dead the average moves at
`(n - k) / n` of the true amplitude, so one dead marker of three is exactly two thirds. Partial
gaps push the other way, each gap frame dragging the average half a metre toward the origin and
back, which *inflates* the measure. Both faces were live in one 86-session collection for years: 22
files had head-marker gaps and four had a marker never tracked at all, reading 33.3 per cent low
for as long as the collection existed. Correcting it moved 19 files by more than half a per cent,
the largest by 79 per cent, and maximum quantity of motion fell from 38.9 to 15.2 mm/s. Nobody
noticed because the median moved by one per cent, and `mm.validate.marker_average(markers)` now
checks a set before you combine it.

The same bias one level up cost as much. `group_qom` averages the per-marker speed over every
marker that produced a series, and that set is fixed for the whole recording, so occlusion does not
remove a marker from the divisor: `band_limited_qom` interpolates the gaps first, an occluded
stretch becomes a straight line contributing almost no speed, and the group's motion tracks how
much the cameras saw. On twelve synthetic markers sharing a trajectory with half of them blanked
for the middle third, the figure falls 16.4 per cent and the group speed series correlates +0.703
with the per-frame count of visible markers, against −0.005 unoccluded; a real dance recording with
a median of 14 of 32 markers visible showed the same signature at +0.44 to +0.62. The asymmetry is
what catches people: a marker absent *entirely* is dropped from the divisor, one absent *part of
the time* is not, and that is the common case.

`group_qom` defaults to `normalize="visible"`, which excludes each marker at the frames where it
was absent and lands within 0.8 per cent of the unoccluded value. `normalize="worn"` performs the
unmasked computation, for reproducing a figure that used it, so say which was used. Two things
the masking has to get right: the mask has to move with decimation, since the default band
decimates anything at 200 Hz or above and a mask left at the input rate masks the wrong frames,
which is worse than not masking; and a guard band around each gap for filter ringing is not
needed, 10, 25 or 50 samples changing the result by under one per cent.

An event that has not happened yet is also absent, and dropping it biases in one direction. A
settling-time loop must do something when the signal never reaches its baseline, and leaving the
value as NaN and taking a median of the rest is biased, because the recordings that never settle
are the slowest. Measured, 49 of 315 daily recordings never reached the criterion inside their
480 s window; the median of the 266 that did is 190 s, and carrying the other 49 as right-censored
gives a Kaplan-Meier median of 209 s, 9.7 per cent higher. A case that had not settled by the end
of its window still tells you the settling time exceeds the window. Where two datasets have
different observation lengths the censoring differs too, so a ratio of two medians across them is
not comparable and a model carrying the censoring is.

A format can lose the end of a recording without saying so. C3D stops at 65 535 frames, the count
being a 16-bit field, so a conversion through C3D truncates at 327.7 s of a 360 s recording, and
seven sessions were nearly deposited that way, complete-looking and missing their last thirty-two
seconds. Prefer a direct export, and treat a frame count of exactly 65 535 or 65 536 as a bug,
which is what `mm.validate.frame_count` does.

## Which statistic you report is the finding

Do not compare a mean against a median, and say which you used. On a year of daily standstill,
holding pipeline, band and integration fixed and changing only the statistic, mean and median rank
the 365 days at a correlation of 0.44, and the mean runs 1.59 times the median typically and 6.8
times at worst. They answered the study's headline question differently: across the year the median
declines (rho = -0.17, p = 0.003) and the mean does not move at all (rho = +0.01, p = 0.83). The
mean follows the occasional fidget, the median the baseline sway, and a paper was dropped on the
mean's answer.

A robust statistic is robust to your data defects too, so a corpus that only ever reports medians
will not discover them. Optical sessions often track a tripod or microphone stand as a reference,
and it lands in the same table as the people: in one edition 16 of 132 "recordings" were the
tripod, dragging the mean quantity of motion down 12 per cent while barely moving the median. Such
a marker also measures the noise floor, which two independent sites here agree is about 0.12 mm/s,
roughly 42x below the human signal, so anything below ~0.25 mm/s in an optical standstill recording
is instrumentation rather than a person.

Excluding them by name is not enough, because the name list is never finished. A harmonised layer
excluded `static`, `floor`, `board` and `Corner*`, and the same corpus also uses `St01`-`St04`,
`St1`-`St3`, `ST1`, `ST2` and `Tripod`; eighty-four tripod recordings sat in it as participants for
months, 37 per cent of one edition, whose median moved from 4.05 to 4.87 mm/s when they were
removed while its mean moved from 3.12 to 4.90. Pair the name rule with a physical one, since no
human reads below about 1 mm/s in a standstill recording, the 84 markers spanned 0.024 to 0.306 and
the 649 people spanned 2.33 to 17.71, and that order of magnitude of empty space is what makes the
name rule trustworthy. Notice also what found them: every median in that project had ignored the
tripods successfully for months, and the first log-scale statistic anyone ran reported a ratio of
4.45 between two editions whose medians agreed to 20 per cent.

A claimed maximum that equals a measured median is a median. "The band change moves quantity of
motion by at most 2.3 per cent" justified marking eighteen reports stale rather than re-running
them; across 466 person-recordings it is a median of 1.3 per cent, a ninetieth percentile of 3.2
and a maximum of 9.1, so 19 per cent of recordings exceed the "bound" and the largest exceeds it
fourfold. A rebuild had just reported a median of 2.31 per cent for one collection, which is the
"bound" to three significant figures, and such a coincidence usually means a median measured on one
collection and written down as though it held for all. State which statistic a figure is, and on
what population.

A sample taken off the front of a sorted list is a sample of the beginning. A settling-time
measurement capped each collection at 60 recordings with `paths[:60]` on a sorted list, which for a
year of daily recordings is days 001 to 060, the opening two months, on the handset that was
replaced on day 35, and the figure was quoted as the year's settling time and used to justify a
trim. Re-measured on an evenly spread sample it moved from 38 s to 35, which is the point: a bias
this quiet would have been invisible had it been larger. Take every k-th, and print the cap.

A share of spectral power does not carry its denominator, so a quoted share without both bands
named is not a number yet. Four figures for the share of standstill motion — 38, 43, 45 and 58 per
cent — circulated in one project's writing and were cited against one another as though they
measured the same thing. Traced to their origins, each was a hand-rolled fraction of band power
with a different, sometimes unstated, denominator: the 58 reproduces only under its own
0.10–3.0 Hz denominator, the 38 and 43 reproduce under no stated definition at all, and the 45
cannot be traced to any measurement. The two bands are half the label; the other half is the
quantity, since acceleration power and position power weight the spectrum by a factor of frequency
to the fourth relative to each other, so a share of one is not even approximately a share of the
other from the same sensor on the same body. Quote a share with the quantity, the sensor and
placement, and both bands, or not at all. `mm.band_share` makes the two bands mandatory and
keyword-only, and raises when the numerator reaches outside the denominator, which is the case
where the "share" can exceed 1. (2026-08-13.)

A null without a bound is not a finding, since not detecting an effect says nothing about its size
unless you say what size you could have detected. The smallest detectable effect is a property of
the design: at 80 per cent power and alpha 0.05 a correlation study needs about n = 85 to detect
r = 0.30, and at n = 16 nothing below about r = 0.65 is reachable. A Bayes factor then says which
hypothesis the data favours. Across seven nulls in one corpus six were genuinely supported once
computed this way and one was not, split entirely by sample size rather than by subject: n = 696
gave BF01 = 19.9 with anything above r = 0.11 excluded, while n = 16 gave BF01 = 2.9 with a floor
of r = 0.65, which described the study and not the bodies. Where several nulls are presented as one
repeated finding, check they are equally supported before letting the weakest borrow the strength
of the strongest.

## Statistics that are confidently wrong

Some estimators do not merely add noise. They return a number wrong in a fixed direction whenever
the data have a particular shape, and that shape is usually the case being studied. The first two
below were believed for months before anyone measured them.

An axial Rayleigh test can return NEGATIVE p-values. Zar's small-Z series, a first-order
correction valid for small `Z`, goes negative once `Z² − 2Z` exceeds `4n`, which is to say
whenever the axis is strongly preferred, exactly the case the test exists to detect. It reached
published output, in a report that printed a negative probability for every one of six
championship editions. `balance.axial_rayleigh` now takes its p-value from `circular.rayleigh`,
so the package carries one Rayleigh approximation rather than two. An approximation with a stated
validity range will not announce when it has been left, and a probability outside [0, 1] is the
visible tip of that.

A spectral `respiratory_peak` does not measure breathing, for a reason that applies to any slow
rhythm. A periodogram of belt or body motion is red, so a breathing bump sits on a much larger
downward slope, and the maximum of a decreasing function over an interval is its left endpoint.
Against sixteen thoracic belts it returned a median 7.5 breaths per minute where the belts' own
timing gave 16.8, and ranked participants at Spearman −0.32, carrying no information about who
breathed faster. Four repairs were measured and all four rejected: raising the band floor to 0.20 Hz,
band-passing before the periodogram, taking the most prominent local maximum instead of the global
one, and dividing out a fitted power law. Two symptoms: values landing exactly on the band's lower
edge, and a rank correlation near zero against any independent measure of the same thing.
`cardiac_peak` is fine, its band sitting above the slope where the ballistocardiac impulse is a
real peak.

The second of those repairs used to be listed here as impossible in principle, on the grounds that
the maximum inside a band is unaffected by filtering inside that same band. It is affected, and the
correction matters more than the original claim did. A Butterworth is not flat inside its own
passband: its skirt rises through the bottom of the band, and multiplying a falling spectrum by
that rising skirt moves the maximum up. Over a 0.12–0.40 Hz band on twenty synthetic 1/f series the
unfiltered maximum sits at 1.11 times the lower edge, a fourth-order zero-phase band-pass moves it
to 1.25 and a second-order one to 1.39. So band-passing first does not rescue the estimate — the
answer is the band edge either way — but it does move it a fifth further from the edge, which makes
it harder to recognise. (2026-08-14.)

An estimate does not have to sit ON a search boundary to BE the boundary, and the version that does
not is the common one. Take the largest peak between two frequencies and you always get an answer,
including when there is nothing between them; what you get then is a property of the band you drew.
The obvious symptom is a column of values reading exactly 6.0 breaths a minute or exactly 0.7 Hz,
and a check for values piled up on an extreme finds it. The other symptom is a spread of ordinary
values, none of them equal to the edge, that happen to average 1.3 times it — and every equality
check passes that. A remote-photoplethysmography pipeline band-passed a colour signal between 0.7
and 4 Hz, reported the largest peak inside, and returned 1.24 to 1.33 times its own lower edge over
a year of daily recordings; moving that edge from 0.5 to 1.5 Hz dragged the reported heart rate
from 40 to 116 beats a minute, and it never correlated with a worn reference above 0.21 at any
setting. Not one of its values was on a boundary.

The diagnostics such an estimate ships with do not help, and the reason is worth knowing: on a
falling spectrum the artefact scores WELL on them. The peak's height over the band median and the
share of power in the band both peak at the bottom of a band drawn above the knee, so raising
either threshold selects the artefact rather than excluding it. Rejecting the edge bin does not
help either — on a monotone slope the maximum simply moves to the next bin, and one corpus's 662 of
930 values on the edge became 198 of 268 one bin along.

The test is to move the boundary and see whether the answer follows. A genuine rhythm returns the
same frequency at every edge below it; an estimate that is the edge returns a near-constant
multiple of whatever edge it is given. `mm.band_edge_sweep(signals, fs, band)` does the sweep and
fits both hypotheses, so there is no threshold to argue about, and it covers both symptoms at once:
a value sitting on the edge is the same result with `factor` at 1.0. Give it a collection and a
`reference` and it also asks whether the estimate correlates with an independent measurement of the
same quantity at any edge, which is the question that settles it. The estimator is a parameter,
because the pipeline under suspicion is usually not a function in this package. One limit: push the
swept edges above the rhythm and everything follows them, correctly, so keep the sweep below the
frequency you expect.

This package's own finders were audited against that test and four of them carry it. On 1/f series
with nothing in a 0.7–2.2 Hz band, `cardiac_peak` returns 1.05 times the lower edge,
`mm.dominant_frequency` 1.07, `mm.instantaneous_rate` 1.00 and `mm.respiration_rate` 1.41; only
`cardiac_peak` ever lands exactly on the edge, on 10 of 40 series, and the other three on none of
40. They still return those values, because published figures came out of them, and since 1.12.0
they warn and name the multiple. `mm.spectral_peak` returns NaN on all of them and is the one to
prefer when writing something new. `respiration_rate` is worst because it band-passes to the band
it then searches, which is the shape described in the paragraph above. (2026-08-14.)

The same edge bites at the level of microhertz. A band is drawn in round numbers and a Welch grid
comes from whatever rate the reader measured, so at 256.0000027 Hz and 30 s the bin that would be
2.0 Hz is 2.00000002 Hz, outside a closed 1–2 Hz band under a bare `f <= 2`. The bin below it
becomes the band's last, and the peak rule's interior test then refuses a rhythm sitting there.
Ten of 160 standstill bouts lost a heart beating at 118 a minute this way, every one of them in the
single performer whose heart sat at the ceiling, and nothing in the output said so; it came to
light only because a sibling analysis at the stated 256 Hz gave 64 bouts where this gave 54.
`peak_from_spectrum` now allows one part in a million on each edge (`mm.spectral.EDGE_RTOL`), far
below any bin spacing in use. The habit that would have caught it first is older than the fix: when
one analysis re-measures another's quantity, reproduce the other's count on the same grid before
believing any difference between the two. (2026-10-31.)

Never cross-correlate two drifting signals directly. Over 200 pairs of *independent* random walks
the best-lag correlation had a median of 0.47, exceeded 0.5 forty per cent of the time and reached
0.98; `mm.xcorr_lag` differences its inputs by default and the same pairs then never exceed 0.16. A
sharp peak is not evidence either, and two peak-sharpness measures were tried and both get it
backwards, since a drifting series correlates highly with itself at every nearby lag so its true
peak looks unremarkable, while white noise gives a flat curve whose maximum looks strikingly sharp.

An offset derived from a noisy channel is a noisy offset, and it propagates downstream. Two
devices on one body were aligned by cross-correlating their cardiac curves, giving 126 s;
computed from the accelerometer the answer is 134 s, and at 126 s the two sensors' motion appeared
uncorrelated, written up as "these placements measure unrelated things", where at 134 s they
correlate at 0.63. Check an offset with a second, independent signal. A documented clap time is
only ground truth for the pair of clocks it was measured in: the 126 s was in the *camera's*
timeline, and a report claimed it confirmed the derived figure "to the second", but camera and
device were started independently and only one recorded its absolute start, so the agreement
was a coincidence.

Do not test a group stilling statistic against 0.5. People standing still are not a coin flip,
since movement decays after any excursion, so at a randomly chosen moment rather more than half a
group is already slowing down and a test against a half finds an effect in any recording. Use
`sliding_null`, which computes the same statistic at every moment of the same recording. Do not
average pairwise correlations to answer "did they move together", since that loses the timing,
which is usually the question, and `coincidence_test` keeps it. And do not shuffle samples to build
a group null, since that destroys each person's own rhythm along with the alignment; shift each
person by an independent bounded offset instead, so individual structure survives and only
alignment breaks.

## The same value written in two places drifts

A constant, a version, a band edge or a verdict that lives in two files will eventually exist in
two versions, and nothing fails when it does.

One hardcoded constant can manufacture a significant result. A script analysing a collection
recorded at two different sampling rates carried `FS = 20.0` and applied it to every file, so the
100 Hz half was scaled by 20 instead of 100 and band-passed at the wrong frequencies, reading about
five times too still. The consequence was not a wrong number, it was a *finding*: the mis-scaled
batch had both lower apparent motion and shorter inter-person spacing, so a proximity hypothesis,
asking whether people standing closer together stand stiller, came out at Spearman +0.382,
p = 0.0009, where within each batch separately it was non-significant and of opposite sign. It was
a line drawn between two clusters, and corrected the effect is +0.144, p = 0.25. When a pooled
correlation is much stronger than any of its subgroups, suspect Simpson's paradox before
celebrating.

The environment is part of the result. One machine was found running an old release whose `BAND`
was a band the corpus had abandoned; anything reading `mm.BAND` there computed at the wrong band
silently, and the constant that would have raised did not exist in that release. Before trusting
a batch of results, print `mm.__version__` and `mm.BAND`. An editable install reports stale
packaging metadata, so `importlib.metadata.version` can disagree with `__version__`, and the
latter is right.

The version string itself lives in two places. `pyproject.toml` and `__init__.py` both carry it,
and a release bumping one and not the other ships a package reporting the previous version, so
anything recording "produced with micromotion X" records the wrong X. Assert they agree in a test.

A docstring is documentation that ships. Two `qom` docstrings named an upper band edge the code
had already moved away from, and those strings render straight into the generated API page; one
contradicted itself in the same paragraph, its note saying defaults follow `filters.BAND` while
its parameter list quoted a literal. A test already checked that every default equals `BAND` and
passed throughout, because it read signatures and never read prose. State the constant by name,
and where the number has to be given, have something compare it against the code.

Numbers hardcoded into a figure drift away from the caption. A figure script that declares itself
"self-contained (no data files)" and embeds its values will eventually contradict the text around
it; one here plotted a 6.8 mm/s reference line under a caption corrected to 5.0, and an audit found
37 of 38 generated figures older than either their generator or the data layer. Read the values at
draw time and print them, so the caption can be checked without opening the PDF, and make figures a
prerequisite in the build, since `make` tracking only `.tex` files means a regenerated plot never
triggers a rebuild.

A verdict written as a constant string cannot be falsified by re-running the code. One script
printed `(flat -> NO habituation)` and titled its figure `FLAT ... (no habituation)` as literal
text, whatever the statistics came out as; they came out r = −0.114, p = 0.038, and the same number
was cited elsewhere in the same project as evidence *for* the effect. Both files were right about
the arithmetic, and the contradiction was invisible because re-running could never change the
sentence.

A report and the file it was generated from can disagree, a report being a snapshot where the stats
file beside it is regenerated. One report here said N = 637 where its own stats file said 639,
because the report was three weeks older, and the report was the version quoted into a book
chapter. Neither file is wrong on its face, and only the pair is. Say in the report which file is
authoritative, and better, have the report generated by the script that writes the numbers.

A definition copied for good reasons is still a fork. An archival record must run for someone who
has only that folder, so it cannot import the toolbox that defines the measurement, and the
band-pass, the derivative and the gap handling are written out inside the record. That is the right
call and nothing keeps the fork in step: change a constant in the toolbox and the copies compute
the old definition, while each record's own check imports its own generator, so the record stays
internally consistent as it drifts from the corpus. Compare the two numerically rather than
textually, on signals with content outside the band, and make a copy that contributes no comparison
a failure rather than a pass. Writing that check found three things nobody had written down: two
records filter along the last axis rather than the first and cannot take a 2-D array at all, one
takes acceleration in m/s² where the others take g, and one integrates with the trapezoid rule
where the others use the rectangle, a systematic fraction of a per cent apart. All three are
legitimate and none was recorded anywhere. Watch also for constants inert at the rates you test,
since a Nyquist margin does nothing when the band ceiling sits far below Nyquist.
[Recipes](Recipes) has the comparison as code.

A package can disagree with itself, and the function written to stop the disagreement can be the
one that cannot express it. There are two ways to turn a power spectrum into the power in a band:
integrate it, with the trapezoid rule that half-weights the two edge bins, or add up the bins the
band mask selects. And there are two ways to read the band edges: closed, so that a bin exactly at
the upper edge is inside, or half-open, so that it is not. Four combinations, four different
numbers, all of them defensible. This toolbox shipped two of the four — a share function using
trapezoid over closed bands, and an older band-fraction function summing bins over half-open ones —
and neither docstring mentioned the other, so nothing anywhere said the two were not comparable.
It surfaced when three analysis scripts were moved onto the share function and every one of them
came back with different numbers: a published share went from 58 to 59 per cent, another from 16.6
to 15.1, a ratio from 3.1 to 3.2, and 18 of the 24 numbers in one table moved. The migration was
abandoned and the function grew the parameters instead.

The differences are larger than "a quadrature detail" suggests, and the reason they hid so long is
worth knowing. On chest-worn accelerometer recordings of people standing still, holding the band
mask fixed so that only the quadrature rule changed, a respiratory share moved by up to 0.034
absolute on a share of about 0.16 — over a fifth of the value. Closure cost a further 0.025
absolute, and it costs that much because analysts pick round band edges: at a 60 s analysis window
the spectrum has bins every 1/60 Hz, so 0.40, 0.70, 2.20, 3.0, 5.0 and 8.0 Hz all land exactly on a
bin rather than between two, and closing the interval adds a whole bin at the numerator's upper
edge and another at the denominator's, which do not cancel. What hides all of this is that the two
conventions agree exactly where the spectrum is flat across the band — the trapezoid's
half-weighted end bins remove precisely one bin's worth — so a check on white noise or a clean tone
finds nothing. The disagreement is driven by the slope inside the band, which is steepest at the
low-frequency end of any body-worn sensor's spectrum, exactly where the respiratory share is read.
Quote a share with its quantity, its sensor and placement, both bands, and the arithmetic:
`mm.band_share` now takes `integrate=` and `interval=`, so a call site can say which of the four it
means, and `integrate="sum", interval="half_open"` reproduces the bin-summed convention on the same
spectrum to floating point. (2026-08-13.)

Fixing data at source breaks everything that compensated for it. A known wrinkle gets worked around
downstream, and the workarounds are invisible until you fix the data: one edition's Y-up frame had
been compensated in ten separate analysis scripts through a `VERT={"2019": 1}` mapping, and in the
toolbox itself through a `Y_UP_COLLECTIONS` constant. Rotating the files without finding all eleven
would have converted eleven correct analyses into eleven wrong ones, silently, since the
compensation and the fix cancel to something plausible either way. Grep for the compensation before
changing the data and empty it in the same commit, then find a value that must be identical before
and after and check it: here, one edition's row in a demographics table was byte-identical across
the change, which only holds if both halves are right.

## A check that cannot fail reads as coverage

A check is code, and nothing checks it. Everything below reported success or silence while
measuring nothing, and all of it was found the same way, by feeding the check the exact input it
was built to reject. If a check shares a constant with the code it checks, take the constant from
that code rather than copying it.

Four checks in one project passed for weeks while measuring nothing useful:

- A book-evidence audit reported zero unmatched claims out of 189. Every claim is stated at one to
  three significant figures and the evidence base is megabytes of tables, so everything matched by
  chance; invented numbers of the same shape matched 100 per cent of the time.
- A record's self-check had a step headed "do the derived tables follow from the raw data?" that
  checked row counts and segment overlaps. It answered a different question under the right
  heading, and two records sat on a superseded filter band for four days with it passing.
- A reproduction check imported a generator and then band-passed with the band written out as
  literals, so it held its own copy of the constant. Change the band in the generator and the check
  recomputed the old numbers, matched the stored table, and reported success. It caught a corrupted
  value and a missing file, so it was not obviously broken.
- A cross-check against a spreadsheet asked for two columns the spreadsheet had not carried since
  it was restructured. It raised whenever the drive was attached and returned empty whenever it was
  not, so it had only ever been quiet when there was nothing to check.

A check calibrated to one phrasing reports every other phrasing as silence, and that is the harder
mirror case to act on, because its output looks like a worklist. A documentation checker reported
23 defects across a set of archival records, eleven of them records that "never state how many
people were recorded", and ten of the 23 were not defects. The fact was in the record's opening
sentence in a form the pattern could not see: it required a digit before a noun, so "recordings of
two people" and "four performers" were invisible, and it required that order, so
"Participants: ~58" was invisible too. A second check accepted only standstill vocabulary, so it
asked equipment-validation records to describe a task they never had, their subjects being a marker
on a stand or twenty sensors tapped together on a bench. The cost is that the obvious response,
adding the missing sentence, writes a redundant fact into a record that already stated it while
feeling like a repair. Whenever a pattern is widened, confirm it can still fail by removing the
fact from a real file.

A check that reads the first line of a file has not read the file. An audit meant to stop internal
working paths shipping inside archival records read one line of each table, reasoning that a column
of free text can contain anything and reading all of it finds the corpus rather than the defect.
But a table can open with a `#` comment block, so its prose starts on line 2: twenty-seven
deposited tables named an internal folder inside such a block, and the audit had reported them
clean every time it ran. A second check on the same tree, found the same day, took a preamble line
as the header row and filed the comment text as a defined term, so a dictionary with a preamble
documented nothing at all. Header, preamble and body are three things, and a format that allows a
preamble will eventually have one.

An empty result is not an error. Several of this project's longest-lived bugs were a glob that
matched nothing:

- a balance-board script globbed `*.tsv` after the files were renamed `.txt`, and produced an empty
  analysis rather than a failure, for weeks, while its old output was still being cited;
- two championship scripts globbed `*.csv` for an edition re-exported to `.tsv`, and dropped that
  whole edition from a cross-edition comparison without a word;
- a Sverm figure globbed a folder that had been reorganised into subfolders, and failed with an
  `IndexError` deep in the plotting, which looks like a bug in the figure and not a missing path.

Joins go the same way. In one afternoon a glob returned zero files after a folder restructure, a
second returned zero after a file-extension rename, and a table join matched 1616 of 30639 rows
because two files spelled the same track as `Drums 90` and `DRUMS90bpm`. None raised, and each
produced a plausible, smaller result. Raise on an empty file list, since
`if not files: raise SystemExit(...)` turns a silent wrong answer into a stack trace for one line,
and after any join assert the count you expect.

A lookup that matches nothing looks exactly like a lookup with nothing to find. A table of measured
analysis windows was keyed on `(record, file, subject)`, and the reader consuming it changed what
it put in `file`, one row per session becoming thirteen rows per session each with a segment
suffix, so every key stopped matching. Nothing failed, a window that does not match being simply
not applied, and the file sat there looking current while none of its 160 rows received the trim it
described. The mirror image arrived by the same route, a record added to the reader after the
windows were built having no windows at all while everything beside it did, and that asymmetry sat
inside a headline comparison with one side trimmed and the other not. Neither is visible from
either file alone, and both are one line to detect, by counting how many rows actually joined.

A summary that counts more than the artefact holds is describing itself. A sweep printed a
fifty-report summary while its output table held forty-seven, because the branch handling reports
with nothing to run returned early and skipped the write. The same job had earlier lost every
result it produced when it was interrupted, in a script whose docstring said it was safe to
interrupt: true of the work and false of the results, which were written once at the end. For
anything long enough to be interrupted, persist after each unit and resume from what is there.

A gate in only one place is not a gate. A scan computed a wideband jerk for every recording whether
or not its rate could carry the band, leaving the check to the consumer, and the obvious consumer
filter, "the value is not null", readmitted every recording the gate was meant to exclude, because
the scan had produced a number for all of them. Enforce deliverability where the value is produced
*and* where it is consumed, and test against the measured sensor rate rather than against nullity.

A setting that looks like coverage and runs nothing is worse than no setting. A doctest asserting
a stale band could not fail either: doctests were not collected, and turning on
`--doctest-modules` alone still collected nothing, because `testpaths` scoped the run to `tests`
while the doctests live in `src`.

Reliability can certify an artefact. A jerk value computed on a 100 Hz grid over a 15 Hz sensor
scored 0.983 on split-half reliability, first half of a recording against the second, the second
highest of any collection in the corpus, and that was read as proof the measure was not amplified
noise. It was the reliability of the upsampling: interpolation is deterministic, so its artefacts
repeat perfectly between the halves, and the honest value, from a channel that could carry the
band, was 0.909, which is *lower*. Reliability tells you a measure is stable, not that it measures
the thing you named it after. An odd-against-even-windows statistic *within* a recording does not
share the failure mode, since interpolation kinks contribute equally to both halves.

## A record is not what its label says

Check that a standstill recording is standstill throughout, since exports get trimmed by hand or
not at all, and what survives at the edges is people walking into position and settling. Of 1464
recordings in one corpus, 680 move at more than twice their settled level at an edge, and one ends
at 1608 mm/s against a settled 3.06, which is walking, where a whole-recording median hides it
completely. `mm.validate.edge_motion` finds them and `mm.validate.settling_time` says how much to
trim. A fixed trim is a guess: one collection trims twelve seconds for a synchronisation clap where
the measurement says twenty-five at the median and thirty-five at the ninetieth percentile. And a
ratio test needs an absolute floor, since on a near-motionless reference marker twice the settled
level is still nothing, and two flags in one corpus are 2x on 0.1 mm/s.

A record's title tells you which paper it was filed under, not what is in it. One published dataset
is titled after a methods paper comparing two motion-capture systems, and its description calls it
technical comparison data, where what it holds is the primary data of a dance experiment: three
takes of nine to ten people, one head marker each, at 200 Hz, plus twenty inertial units recording
continuously for two hours. The methods paper says as much in passing, that the experimental
results "will be published elsewhere", and elsewhere is two other papers the record does not cite.
Even the people who deposited it remembered it as a bench test of sensors, because that is what its
heading says.

The motion settles it in minutes, and the tests generalise to any record whose framing you doubt.
Sustained speed against the device's own noise floor separates a body from an object: these
markers hold 175 to 470 mm/s for ten minutes where a static marker at that rate reads 2.5 on the
same unfiltered measure. Pairwise separation separates several bodies from one rigid object being
moved: these sit 0.7 to 3.8 m apart with the spacing varying by 10 to 31 per cent, where a rig
holds its spacing. And a shared spectral peak separates people responding to a common stimulus from
anything else: 26 of 29 marker-takes peak at 123 to 126 BPM in vertical motion, which is a dance
track, and ten separated points cannot share a tempo by accident. Do this before quoting a record's
contents from its title, and especially before writing that description into something citable.

Two labels on the recording constrain comparability more than any filter choice. Task instruction
dominates everything: in one corpus "stand as still as possible" gives 4.4 mm/s, "stand in a
relaxed posture" 4.8, "you may sway" 39–42, and a performance including walking 13.8, and no
filtering makes those comparable. Placement changes what the number is about, since a head marker
and a chest sensor correlate at 0.06 while two units on the same skull correlate at 0.93. A
body-worn accelerometer additionally cannot separate leaning from moving, and measured against a
gyroscope, tilt inflates the figure by 1.56×; `mm.tilt_fraction` quantifies it when a gyroscope is
present.
