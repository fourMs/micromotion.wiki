Where a default in this package came from, what is still unsettled, and where we deliberately
disagree with another toolbox. Each entry affects numbers you might report, so each is written
down rather than settled silently.

Read this if you are about to publish a figure computed with this package, or if you are comparing
your numbers against someone else's.

## Mean or median—genuinely open, and it has changed an outcome

We return both and do not force a choice, because neither is universally right. On a year of daily standstill the two
rank the days at a correlation of 0.44, the mean running 1.59x the median typically and 6.8x at
worst, and they disagree about whether the year shows any change at all (median rho = -0.17,
p = 0.003; mean rho = +0.01, p = 0.83). A paper was dropped on the mean's answer and would not
have been on the median's.

The median is the more defensible choice where a recording contains rare large events, and the
band sweep below was tuned on medians, so reporting the mean afterwards would mean optimising a
parameter on one statistic and reporting another. But the mean is what most of the existing
literature uses, so a median-based figure will not be directly comparable to published values.

Whichever you choose: say which, and never compare across the two silently. They can rank the
same recordings differently, not merely scale them.

## Why the band is 0.2–5 Hz

Settled: 0.2–5 Hz (`mm.BAND`), with `mm.WIDEBAND` at 0.2–10 Hz for jerk where the rate allows.
We moved the ceiling from 10 Hz to 5 Hz on 2026-07-31, and the reason is deliverability rather than
preference: a 10 Hz ceiling sits *exactly* on Nyquist for a 20 Hz collection, and above Nyquist for a
phone whose fused motion channel updates at 15 Hz. A band the data cannot deliver is a defect that
returns a plausible number. Jerk moves far more than speed does, which is why it keeps the wider
band and is null wherever the rate cannot reach it.

Quantity of motion moves by a median of 1.3 per cent, measured on 2026-08-04 across 466
person-recordings. This line used to say "at most 2.3 per cent" and that was wrong in a way worth
keeping as an example: 19 per cent of recordings exceed 2.3 and the largest exceeds it fourfold, at
9.1. The figure had been a median written down as a maximum, and the tell was available before
anyone measured — a claimed bound that happens to equal a measured median is a median. It is
largest on the optical championships, where 100 to 200 Hz markers genuinely resolve the octave
between 5 and 10 Hz. Rankings are unaffected; quoted levels from before 2026-07-31 are not.

A caution, since we got the first version of this decision wrong. The argument for keeping 10 Hz
was that jerk needs it, supported by a table comparing jerk at 5 Hz against jerk at 10 Hz for every
collection, *including collections that could not deliver 10 Hz at all*. Those rows compared a
measurement against an interpolation. Check deliverability before computing a comparison, not after.

And deliverability belongs to a channel, not a collection. The phone collection above regained
a wideband jerk from its raw accelerometer, which runs at 50 Hz where the deposited fused channel
runs at 15. See the fusion section in the `rates` documentation.

We swept the lower edge rather than assuming it, and it stays at 0.2 Hz. Across seven optical
datasets and 665 recordings the between-dataset spread is 3.2 per cent at 0.15 Hz, 2.1 at 0.20,
2.7 at 0.25, 6.2 at 0.30 and 10.1 at 0.40, so 0.2 is where the datasets agree best and where the
20 Hz origin dataset stops being an outlier in either direction. Checked against the failure the
edge exists to prevent: on accelerometer data the mean-to-median speed ratio, which climbs when
integration drift leaks through, is 2.07 at 0.2 Hz against 2.00 at 0.3, which is flat, so
integration is safe. Absolute values rise about 73 per cent because more low-frequency content is kept, and the
filter transient grows from 27 s to 40 s at each end.

One consequence to carry: for a chest-worn accelerometer the 0.2 Hz edge sits under the
respiratory peak, so it admits breathing into the measure. That edge was optimised on optical
head data. Whether breathing is signal or contamination depends on the question.

The earlier reasoning, which chose 0.3 Hz and then a 10 Hz ceiling, follows as history.

The 0.2-10 Hz band-pass. The invariant is about 5.0 mm/s in mean speed, or 4.42 in median, and
the seven-dataset spread is 2.2 per cent. The deciding argument was not the tighter number but
that the low-pass degenerates at low sampling rates: on 20 Hz data its cutoff sits on Nyquist
and it removes 0.0000 per cent of the energy, so the origin study of the whole corpus was being
compared unfiltered against filtered championship data. The original analysis follows.

### Background

Two conventions, differing by 15.5 per cent on identical optical data:

- 0.2–10 Hz band-pass—usable on every sensor; across seven independent optical datasets
  the median head speed converges to 4.42 mm/s with a 3.5 per cent spread.
- 10 Hz low-pass, no lower edge—the convention behind most published figures; the same
  datasets spread 5.9 per cent.

The band-pass gives the tighter invariant and is the only one an accelerometer can confirm.
The low-pass is what is in print. This is an editorial decision about published work, not a
technical one.

## If you also use musicalgestures (MGT): the two disagree by about 5 per cent

The two implementations differ by one thing, not two. `band_limited_qom` band-limits the
*position* and not the speed derived from it. Differentiation amplifies the high end, so the
velocity carries energy above the stated upper edge and nothing removes it. Decomposed on a
200 Hz optical recording at a matched band:

| recipe | mean speed | |
|---|---|---|
| first difference, no second band-pass | 3.1475 mm/s | MGT's |
| central difference, no second band-pass | 3.1490 | +0.05 % — the differentiation rule is not the cause |
| first difference, second band-pass | 2.9743 | −5.50 % — this is the whole of it |
| central difference, second band-pass | 2.9754 | micromotion's |

So the earlier phrasing, that the residual comes from "the differentiation and whether the result
is band-limited a second time", was half wrong: differentiation contributes 0.05 per cent. At the
respective defaults the gap used to be wider still, because `band_limited_qom` defaulted to
0.3–15 Hz. Since MGT re-exports this package the two share one default, `mm.BAND` at 0.2–5 Hz, and
the gap at defaults is now the same 5.5 per cent as the matched-band gap above. The 0.3–15 Hz
figures in the historical table further down are left as they were written.

`micromotion.qom` is the one that respects its stated band. We keep `band_limited_qom` unchanged
so that figures computed with `musicalgestures` keep reproducing, its docstring now says so, and
a test pins both the gap and its attribution so neither drifts silently. Still true: say which
package produced any number you report.

The `axial_rayleigh` disagreement below is unaffected and still open.

### The 2026-07-29 record follows

Decided: the modules move here and MGT depends on this package. Done in
[fourMs/MGT-python#362](https://github.com/fourMs/MGT-python/pull/362), which is open for
review. MGT's 53 tests are vendored under `tests/mgt/` and pass unmodified, so the guarantee
that its numbers did not change keeps holding.

We have deliberately left one piece unresolved. `axial_rayleigh` as absorbed from MGT returns
R = 0.9985 where `circular.rayleigh_axial` returns 0.9222 for the same bimodal input. Only the
latter matches the textbook resultant length of the doubled angles, so MGT's looks wrong, but it is
the one under test, and changing it would change published numbers. Needs its own fix.

The original analysis follows.

### Background

MGT's unreleased `main` branch already contains `band_limited_qom`, `accel_to_speed`,
`read_qtm_tsv`, `cop_sway_metrics` and `respiration_rate`, credited in their docstrings to the
same source study as this package. They are absent from the released 1.6.9.

The implementations disagree. On one 200 Hz optical recording:

| | mean speed |
|---|---|
| MGT `band_limited_qom`, 0.3–15 Hz default | 5.675 mm/s |
| MGT `band_limited_qom`, forced to 0.3–10 Hz | 5.594 mm/s |
| `micromotion.qom`, matched band | 5.455 mm/s |

MGT's default band reaches to 15 Hz rather than 10, it differentiates with a two-point
difference, and it does not band-limit again after differentiating. Three possible
resolutions:

1. Publish MGT's pending release and have `micromotion` depend on it. Costs a 282 MB
   dependency including opencv for anyone analysing accelerometer data.
2. Extract those modules out of MGT into `micromotion` and have MGT depend on this package
   instead. Matches the existing MGT → ambiscape arrow, where the heavy package depends on the
   light one and never the reverse.
3. Scope `micromotion` to what MGT genuinely lacks, which is the readers, the resampling rules,
   the alignment module and circular statistics.

Option 2 fits the stated architecture. Until it is decided, state which package produced
any number you report.

## What should happen to `respiratory_peak`

Settled for now and not settled in principle. As of 0.13.0 it no longer computes a spectral peak at
all. It returns `detect_breaths`' rate in Hz, because every spectral variant tried was measurably
worse than useless on real belts. The signature is unchanged, so existing calls keep working and
`window_s` is accepted and ignored.

The open question is whether a function named `respiratory_peak` should exist when it is not a peak
finder. Two defensible positions. Keep it, because the name describes what the caller wants, which
is the dominant respiratory frequency rather than the method, and callers should not have to care. Or remove
it and let people call `detect_breaths` directly, on the grounds that a name promising a spectral
peak while doing something else is exactly the kind of quiet mismatch this package tries to avoid.

Nothing in the corpus calls it, so either is cheap today and neither is cheap in a year.

## The feature vector is a commitment, not just a convenience

`feature_vector` fixes eleven descriptors and their names. That is the point, since two analyses
that reduce a recording differently cannot be compared, but it means the set is now something other
people's results depend on, and adding or removing one is a breaking change in practice even if not
in the type signature.

Three things are deliberately absent and might belong: DFA, sample entropy, and a respiratory
fraction. We left each out because it needs a parameter choice the caller should be making
consciously, and a feature vector that silently embeds four such choices is a worse foundation than
one that leaves them to the analysis. Revisit if the ML work makes them routine.

## Bounds for equivalence testing are not the package's to choose

`micromotion.equivalence` takes a bound in the data's own units and offers no default, which will
look unhelpful the first time someone uses it. We did that on purpose, since "no effect" is not
testable and the whole content of the claim is in the bound. A package-supplied default would become the
convention by accident, and it would be a convention about what matters in a research question,
which is not a thing a measurement library knows.

If a convention does emerge in this corpus, half a millimetre per second for quantity of motion
say, it belongs in the corpus's own documentation and not in this package.

## Deposited datasets keep their own copies of these functions

`micromotion` is on PyPI, but research datasets deposited alongside this work still
carry their own copies of the functions they need. We do that deliberately rather than by
oversight: a deposited record has to run standalone for someone who downloads only that record, so it cannot
depend on a package being installable years later. Those copies are verified numerically against
this package rather than replaced by it.

If you are depositing data, the same reasoning probably applies to you.

## `coincidence_test`: prefer `frac_significant` to `score` when coordination is sparse

`group.coincidence_test` returns two summaries. The published one, `score`, is the mean of
-log10(p) across every sample. It barely separates coordinated groups from independent ones in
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
throughout. Both are returned and the docstring says which to read, but if the score is used in
published work it is worth deciding whether to keep reporting it.
