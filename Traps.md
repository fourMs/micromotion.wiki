Every item here is a mistake that has been made in a real analysis, usually more than once. None
of them raised an error at the time; each produced a number that looked entirely reasonable. The
figures are measurements from the cases concerned, given so you can judge whether the concern
applies to your own data rather than take it on trust.

Where a check exists for something, it is named.

## Units

**Linear acceleration from a phone is usually m/s², not g.** Most phone logging apps report the
gravity-removed channels in SI units and only the raw gravity channels in g. One data dictionary
said g, the analysis multiplied by 9.80665, and every quantity of motion in a year-long study was
that factor too large; the error outlived its own correction in two figure captions. Pass `unit=`
explicitly, or let the reader set it. Sanity check: the norm of the *gravity* channels should sit
at 1.00 if they are in g, and near 9.81 if they are not.

**A harmonised layer that records the unit does not save you if the consumer assumes one.** The
same error came back in a different shape: a derived table carried `unit` correctly per row --
`mm` for optical collections, `m/s^2` for one accelerometer collection, `g` for two others -- and
an analysis script hardcoded `unit="g"` when reading it. Everything from the m/s^2 collection came
out 9.80665 times too large. Read the unit from the data beside the numbers; a column that exists
and is ignored is no better than one that was never written.

**And a units error can survive indefinitely inside a rank-based analysis.** When that bug was
found, every Spearman correlation in the affected report was *unchanged*, because a rank statistic
is invariant to multiplication by a positive constant. Only the reported magnitudes were wrong.
That is a comfort and a warning: correlations will not tell you your units are broken, so if a
pipeline reports only rank statistics, nothing in it is checking your scale. Print a median in
physical units somewhere, and compare it against what the phenomenon should be -- quiet standing
is a few mm/s, not tens.

**Silent emptiness is the failure mode to design against.** In one afternoon a glob returned zero
files after a folder restructure, a second returned zero after a file-extension rename, and a
table join matched 1616 of 30639 rows because two files spelled the same track as `Drums 90` and
`DRUMS90bpm`. None raised. Each produced a plausible, smaller result. After any glob or join,
assert the count you expect, and fail loudly when it is not there.

## Sampling rates

**Do not invert the median interval.** Where timestamps are rounded to milliseconds, that
returns exactly 250 Hz for a 256 Hz recording, and 636 Hz for one arriving at 106. Count
samples over the elapsed span — `mm.measured_rate`.

**A row rate is not a sensor rate.** One phone logger writes a row whenever *any* sensor
updates, repeating the previous accelerometer value in between: 100 Hz of rows, 16.7 Hz of
actual accelerometer updates.

**Never upsample.** An analysis that upsampled 20 Hz data to 25 Hz produced multifractal
widths up to 6.6 where the plausible range is about 1. Nothing failed. `mm.to_rate` raises
instead.

## Filters

**Two conventions are in circulation and differ by about 15 per cent.** A 10 Hz low-pass keeps
the slow postural drift; the 0.2–10 Hz band-pass does not. Both are legitimate; quoting a
number without saying which is not. An accelerometer can only use the band-pass.

**A 10 Hz low-pass cannot be computed at 20 Hz** — the cutoff is Nyquist there and no
transition band remains.

## Sentinels

Each of these is a plausible-looking number that is not a measurement, and each has been read
as data:

- an optical marker "at the origin" — a zero coordinate triplet is a gap code
- a centre of pressure at exactly (0.5, 0.5) — that is the middle of a board with nobody on it
- a respiration sample at 0 or 1023 — the converter's rails, not the waveform
- exact-zero accelerometer rows at the start of a phone recording

The readers convert all of them to `NaN`.

## Markers

**Read by name, never by position.** Marker order is not guaranteed to match a dataset's own
documentation: in one collection six files broke the documented 22-marker order, and a positional
quick-start mis-assigned markers in every one of them. `mm.read` returns names.

**Check for duplicated marker names too.** One file labelled two different participants, standing
1.2 m apart, with the same name. Every name-keyed reader — `csv.DictReader`, the MoCap Toolbox,
R's `read.delim` — silently kept one and dropped the other.

**Repair gaps before averaging markers, not after.** Averaging several markers into one
position -- a "head" from three head markers -- is routine and looks harmless. It is not, if the
gaps are still encoded as `0.000 0.000 0.000`, because the average destroys the evidence: the
mean of two real coordinates and one zero triplet is a perfectly finite point, and no later gap
check will flag it. Most pipelines repair at the end, which is exactly too late.

The bias is clean and multiplicative, because markers on one segment move together. With `n`
markers of which `k` are dead, the average moves at `(n - k) / n` of the true amplitude -- one
dead marker of three is exactly **two thirds**, so a third of the motion disappears. Partial gaps
push the other way: each gap frame drags the average half a metre toward the origin and back,
which *inflates* the measure.

Both faces of this were live in one 86-session collection for years. 22 files had head-marker gaps,
four had a marker never tracked at all, and correcting it moved 19 files by more than half a per
cent -- the largest by 79 per cent. Maximum quantity of motion fell from 38.9 to 15.2 mm/s.

The reason nobody noticed: **the median moved by one per cent.** A robust statistic is robust to
this too. Do not read a stable headline number as evidence that the recordings underneath it are
sound. `mm.validate.marker_average(markers)` checks a marker set before you combine it.

## Alignment

**Never cross-correlate two drifting signals directly.** Over 200 pairs of *independent*
random walks, the best-lag correlation had a median of 0.47, exceeded 0.5 forty per cent of
the time and reached 0.98. `mm.xcorr_lag` differences its inputs by default; the same pairs
then never exceed 0.16.

**A sharp correlation peak is not evidence.** Two peak-sharpness measures were tried and both
get it backwards — a drifting series correlates highly with itself at every nearby lag, so its
true peak looks unremarkable, while white noise gives a flat curve whose maximum looks
strikingly sharp.

## Binning

**Flag the partial final bin.** Including it once inflated a deposited series three- to
fourteenfold. `QomResult.binned` marks it `partial`, and marks the filter-contaminated ends
`filter_transient`.

## The statistic is not a detail

**Do not compare a mean against a median, and say which you used.** On a year of daily
standstill, holding pipeline, band and integration fixed and changing only the statistic, the
mean and the median rank the 365 days at a correlation of 0.44. The mean runs 1.59 times the
median typically and 6.8 times at worst. They answered the study's headline question
differently: across the year the median declines (rho = -0.17, p = 0.003) and the mean does not
move at all (rho = +0.01, p = 0.83). The mean follows the occasional fidget, the median the
baseline sway. A paper was dropped on the mean's answer.

## Deposited data is not always what it says

**Check that a standstill recording is standstill throughout.** Exports get trimmed by hand, or
not at all, and what survives at the edges is people walking into position and settling. Of 1464
recordings in one corpus, 680 move at more than twice their settled level at an edge, and one
ends at 1608 mm/s against a settled 3.06 — walking. A whole-recording median hides it completely.
`mm.validate.edge_motion` finds them and `mm.validate.settling_time` says how much to trim.

**A fixed trim is a guess.** One collection trims twelve seconds for a synchronisation clap. The
measurement says twenty-five at the median and thirty-five at the ninetieth percentile.

**A ratio test needs an absolute floor.** On a near-motionless reference marker, twice the
settled level is still nothing. Two flags in one corpus are 2x on 0.1 mm/s.

## Conversions that lose data silently

**C3D stops at 65 535 frames.** The count is a 16-bit field, so a conversion through C3D
truncates at 327.7 s of a 360 s recording and says nothing. Seven sessions were nearly deposited
that way, complete-looking, missing their last thirty-two seconds. Prefer a direct export, and
treat a frame count of exactly 65 535 or 65 536 as a bug rather than a coincidence —
`mm.validate.frame_count` does.

## Comparisons that look fine and are not

**Task instruction dominates everything.** In one corpus: "stand as still as possible" gives
4.4 mm/s, "stand in a relaxed posture" 4.8, "you may sway" 39–42, and a performance including
walking 13.8. No filtering makes those comparable.

**Placement changes what the number is about.** A head marker and a chest sensor correlate at
0.06, while two units on the same skull correlate at 0.93.

**A body-worn accelerometer cannot separate leaning from moving.** Measured against a
gyroscope, tilt inflates the figure by 1.56×. `mm.tilt_fraction` quantifies it when a
gyroscope is present.

## Group statistics

**Do not test a group stilling statistic against 0.5.** People standing still are not a coin
flip: movement decays after any excursion, so at a randomly chosen moment rather more than half
of a group is already slowing down. Testing against a half finds an effect in any recording.
Use `sliding_null`, which computes the same statistic at every moment of the same recording.

**Do not average pairwise correlations to answer "did they move together".** That loses the
timing, which is usually the question. `coincidence_test` keeps it.

**Do not shuffle samples to build a group null.** That destroys each person's own rhythm along
with the alignment, so it tests a hypothesis nobody holds. Shift each person by an independent
bounded offset instead: individual structure survives, only alignment breaks.

## Bands and statistics interact

**Do not optimise a band edge on one statistic and then report another.** Sweeping the lower
edge on medians gives an optimum at 0.2 Hz, where the between-dataset spread is 2.1 per cent
and the mean's is 4.6. At 0.3 Hz it is the reverse. Whichever you tune on is the one to report.

**A lower band edge needs a longer recording.** The filter transient scales with it: 27 seconds
at each end at 0.3 Hz, 40 at 0.2. Below about two minutes at 0.2 Hz there is no clean interior
at all, and `QomResult.binned` will flag every bin.

**Check a lower edge against integration drift before adopting it.** That is what the edge is
for. The mean-to-median speed ratio is a cheap proxy: it climbs when drift leaks through. It
sits at 2.00 at 0.3 Hz and 2.07 at 0.2, which is flat enough to be safe.
