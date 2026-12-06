Where a default in micromotion came from, what is still unsettled, and where the package
deliberately disagrees with another. Every entry affects numbers that may be reported, so none is
settled silently.

Read these entries before publishing a figure computed with micromotion, or before comparing its
numbers against someone else's. [Traps](Traps) says what goes wrong and carries the measurements
from each case. The entries here say which choice was made and why.

## Mean or median—genuinely open, and it has changed an outcome

micromotion returns both and forces neither, because neither is universally right. On a year of
daily standstill the two rank the days at a correlation of 0.44, the mean running 1.59× the
median typically and 6.8× at worst, and they disagree about whether the year shows any change at
all: median rho = −0.17, p = 0.003, against mean rho = +0.01, p = 0.83. A paper was dropped on
the mean's answer and would not have been on the median's.

The median is the more defensible choice where a recording contains rare large events, and the
band sweep below was tuned on medians, so reporting the mean afterwards would mean optimising a
parameter on one statistic and reporting another. The mean, though, is what most of the existing
literature uses, so a median-based figure will not be directly comparable to published values.

Whichever is chosen, say which, and never compare across the two silently. They can rank the
same recordings differently, as well as scale them.

## Why the band is 0.2–5 Hz

Settled: 0.2–5 Hz (`mm.BAND`), with `mm.WIDEBAND` at 0.2–10 Hz for jerk where the rate allows.

Deliverability sets the ceiling. A 10 Hz ceiling sits *exactly*
on Nyquist for a 20 Hz collection, and above Nyquist for a phone whose fused motion channel
updates at 15 Hz. A band the data cannot deliver is a defect that returns a plausible number.
Jerk moves far more than speed does, which is why it keeps the wider band and is null wherever
the rate cannot reach it.

Quantity of motion differs between the two ceilings by a median of 1.3 per cent, measured across
466 person-recordings, with a ninetieth percentile of 3.2 and a maximum of 9.1. It is largest on
the optical championships, where 100 to 200 Hz markers genuinely resolve the octave between 5
and 10 Hz. Rankings are unaffected, but quoted absolute levels change. Reporting that distribution
as a bound is a trap in its own right, and [Traps](Traps) has the case.

An argument for keeping 10 Hz is that jerk needs it. A table comparing jerk at 5 Hz against jerk
at 10 Hz for every collection supports it only if it leaves out the collections that cannot
deliver 10 Hz at all, since those rows compare a measurement against an interpolation. Check
deliverability before computing a comparison, not after.

Deliverability belongs to a channel, not to a collection. The phone collection above regains a
wideband jerk from its raw accelerometer, which runs at 50 Hz where the deposited fused channel
runs at 15. See the fusion section in the
[sampling rates](https://fourms.github.io/micromotion/rates/) documentation.

The lower edge of 0.2 Hz comes from a sweep. Across seven optical
datasets and 665 recordings the between-dataset spread is 3.2 per cent at 0.15 Hz, 2.1 at 0.20,
2.7 at 0.25, 6.2 at 0.30 and 10.1 at 0.40, so 0.2 is where the datasets agree best and where the
20 Hz origin dataset stops being an outlier in either direction. It was checked against the
failure the edge exists to prevent: on accelerometer data the mean-to-median speed ratio, which
climbs when integration drift leaks through, is 2.07 at 0.2 Hz against 2.00 at 0.3, which is
flat, so integration is safe. Absolute values rise about 73 per cent because more low-frequency
content is kept, and the filter transient grows from 27 s to 40 s at each end.

One consequence to carry: for a chest-worn accelerometer the 0.2 Hz edge sits under the
respiratory peak, so it admits breathing into the measure. That edge was optimised on optical
head data. Whether breathing is signal or contamination depends on the question.

The alternative convention is a 10 Hz low-pass with no lower edge, `mm.OPTICAL_LEGACY_BAND`,
which differs from the band-pass by 15.5 per cent on identical optical data. It is the
convention behind most published figures, and it is kept for that reason. It degenerates at low
sampling rates. On 20 Hz data its cutoff sits on Nyquist and it removes 0.0000 per cent of the
energy, so an origin study at 20 Hz is in effect compared unfiltered against filtered
championship data. The band-pass also gives the tighter invariant, a 3.5 per cent seven-dataset
spread against 5.9, and it is the only convention an accelerometer can confirm.

## If musicalgestures (MGT) is also in use

The two packages carry the same functions, and `band_limited_qom` disagrees with `qom` by about
5.5 per cent. Almost all of the gap is the second band-pass, not the differentiation rule. The
decomposition is in the
[interop documentation](https://fourms.github.io/micromotion/interop/), and a test pins both the
gap and its attribution so that neither drifts silently. State which package produced any number
reported.

One disagreement remains open. `balance.axial_rayleigh`, as absorbed from MGT, returns R = 0.9985
where `circular.rayleigh_axial` returns 0.9222 for the same bimodal input. Only the latter
matches the textbook resultant length of the doubled angles, so MGT's looks wrong. MGT's is,
however, the one under test, and changing it would change published numbers. This needs its own
fix.

## What should happen to `respiratory_peak`

Settled in practice and not settled in principle. The function computes no spectral peak. It
returns `detect_breaths`' rate in Hz, because every spectral variant tried was measurably worse
than useless on real belts. [Traps](Traps) has the measurements. Calls with the original
signature work, and `window_s` is accepted and ignored.

The open question is whether a function named `respiratory_peak` should exist when it is not a
peak finder. There are two defensible positions. Keep it, because the name describes what the
caller wants, which is the dominant respiratory frequency and not the method, and callers should
not have to care. Or remove it and let people call `detect_breaths` directly, on the grounds
that a name promising a spectral peak while doing something else is exactly the kind of quiet
mismatch this package tries to avoid.

Nothing in the corpus calls it, so either is cheap today and neither is cheap in a year.

## The feature vector is a commitment, not just a convenience

`feature_vector` fixes eleven descriptors and their names, since two analyses that reduce a
recording differently cannot be compared. Other people's results therefore depend on the set,
and adding or removing a descriptor is a breaking change in practice, even if not in the type
signature.

Three things are deliberately absent and might belong: detrended fluctuation analysis, sample
entropy, and a respiratory fraction. Each was left out because it needs a parameter choice the
caller should be making consciously, and a feature vector that silently embeds four such choices
is a worse foundation than one that leaves them to the analysis. Worth revisiting if the
machine-learning work makes them routine.

## Bounds for equivalence testing are not the package's to choose

`micromotion.equivalence` takes a bound in the data's own units and offers no default. We left
the default out deliberately, since "no effect" is not testable and the whole content of the
claim is in the bound. A package-supplied default would
become the convention by accident, and it would be a convention about what matters in a research
question, which is not a thing a measurement library knows.

If a convention does emerge in a corpus, half a millimetre per second for quantity of motion
say, it belongs in that corpus's own documentation and not in this package.

## Deposited datasets keep their own copies of these functions

`micromotion` is on PyPI, but research datasets deposited alongside it carry their own copies
of the functions they need. A deposited record has to run standalone for someone who downloads
only that record, so it cannot depend on a package being installable years later. The copies are
verified numerically against micromotion, not replaced by it, and [Recipes](Recipes) has the
comparison as code. The same reasoning applies to other data deposits.

## `coincidence_test`: prefer `frac_significant` to `score` where coordination is sparse

`group.coincidence_test` returns two summaries. The published one, `score`, is the mean of
−log10(p) across all samples. It barely separates coordinated groups from independent ones in
exactly the case these recordings present, which is a few shared moments in a long recording.

Measured on twenty simulated people whose event trains were independent apart from a planted
number of shared moments:

| shared moments | `score` | `frac_significant` |
|---|---|---|
| 3 | 0.317 | 0.012 |
| 10 | 0.295 | 0.034 |
| 30 | 0.323 | 0.100 |
| 60 | 0.465 | 0.200 |
| none (independent) | 0.337 | 0.004 |

The three-moment case scores *below* complete independence, because a mean over three thousand
samples is dominated by the samples where nothing happened. `frac_significant` orders correctly
throughout. Both are returned and the docstring says which to read. Where the score is used in
published work, decide whether to keep reporting it.
