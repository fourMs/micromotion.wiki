Worked examples for questions that come up repeatedly. Each is a starting point rather than a
finished analysis, so check [Traps](Traps) before trusting any of them on your own data.

## Quantity of motion for every marker in a file

```python
import micromotion as mm
rec = mm.read("mocap_data/A0001.tsv")
for name in rec.markers:
    xyz = mm.interpolate_gaps(rec.marker(name), max_gap=200)
    xyz = xyz[~np.isnan(xyz).any(axis=1)]
    if len(xyz) < rec.fs * 60:
        continue
    print(name, round(mm.qom(xyz, rec.fs, kind="position").mean_mm_s, 3))
```

Drop series that are more than about 20 per cent missing rather than filling them.

## A table comparable across datasets

```python
y = mm.to_rate(xyz, rec.fs, mm.HARMONISED_RATE)
row = {
    "qom_mm_s":  mm.qom(y, mm.HARMONISED_RATE, kind="position").mean_mm_s,
    "native":    mm.qom(xyz, rec.fs, kind="position").mean_mm_s,
    "legacy":    mm.qom(xyz, rec.fs, kind="position", band="optical_legacy").mean_mm_s,
    "rate_hz":   rec.fs,
    "missing":   float(np.isnan(rec.data).mean()),
}
```

Carry the native and legacy columns even if you do not use them. Someone will ask, and
recomputing a corpus takes ten minutes.

Record the task instruction and the body placement in the same table. They matter
more than any filter choice.

## Separating breathing and heartbeat from posture

```python
raw  = mm.qom(acc, fs, unit="g")                      # everything
comp = mm.qom(acc, fs, unit="g", variant="compensated")  # postural only
mm.band_power_fraction(np.linalg.norm(acc, axis=1), fs,
                       {"resp": (0.1, 0.5), "card": (0.7, 2.2)})
```

The compensated variant raises the lower edge to 0.5 Hz and notches the recording's own
cardiac peak. In one chest-worn dataset roughly 38 per cent of signal power sat at the heart
rate.

## Aligning two instruments with no shared clock

```python
t1, hr1 = mm.instantaneous_rate(haemoglobin, 75.0)
t2, hr2 = mm.instantaneous_rate(np.linalg.norm(chest_acc, axis=1), 100.0)
r = mm.search_lag(t1, hr1, t2, hr2, max_lag_s=300)
if r["confident"]:
    t2_aligned = mm.apply_lag(t2, -r["lag_s"])
```

Works because both instruments see the same heart, and a heart rate wanders in a way specific
enough to match. A flat rate cannot be aligned.

If both recordings contain a sync clap, `mm.find_transient(x, fs, search_s=20)` is exact and
needs no assumptions.

## Balance board to millimetres

```python
rec = mm.read_balance_board(path)
cop = rec.data * np.array(mm.io.BOARD_MM)      # normalised 0-1 -> mm
grid, cop = mm.regularize(rec.t, cop, fs_out=20.0, max_gap_s=2.0)
mm.sway_geometry(cop), mm.ellipse_area_95(cop)
```

The board is irregularly sampled with duplicate and backward timestamps. `regularize` sorts
and cleans before interpolating, and refuses to bridge long gaps.

## Is this movement structured or random?

```python
from micromotion import dynamics as dy
dy.dfa(speed)["alpha"]        # 0.5 white, 1.0 pink, 1.5 Brownian
dy.surrogate_test(speed, dy.trev, n=99)
```

The surrogate test asks whether the series differs from a linear Gaussian process with the
same spectrum and distribution. Use at least 99 surrogates for anything reportable, since 25 gives
a p value that cannot go below 0.038.

## Checking a dataset before you use it

```python
from micromotion import validate

findings = []
for name in rec.markers:
    findings += validate.validate_series(
        rec.marker(name), t=rec.time, documented_hz=rec.fs, where=f"{path}:{name}")

for f in findings:
    print(f)                       # each carries check, severity, message, where
validate.raise_on_error(findings)  # stop rather than build on an error
```

Run this over a whole corpus before computing anything from it. On one collection of 172 files it
found fourteen marker series whose gaps were encoded as coordinate triplets of zeros, one of them
covering 41 per cent of the recording, in data that had been in use for years.

## Is the recording actually stationary throughout?

```python
speed = mm.speed_from_position(rec.marker("head"), rec.fs)
print(validate.edge_motion(speed, rec.fs))     # which end, and by how much
head, tail = validate.settling_time(speed, rec.fs)
clean = speed[int(head * rec.fs) : len(speed) - int(tail * rec.fs)]
```

Worth doing even when you believe the recording was trimmed. A fixed trim chosen once for a
protocol is a guess; `settling_time` measures each recording against its own settled interior.

## Did a group respond to a shared moment?

```python
events = [12.4, 48.9, 91.2]                    # from the stimulus, not from the movement
ratio  = mm.participation_ratio(series, events, fs)   # series is (n_people, n_samples)
null   = mm.sliding_null(series, fs)                  # the same statistic at every moment
p = (null >= ratio.mean()).mean()
```

Compare against `sliding_null`, not against 0.5. See [Traps](Traps) for why testing a group
stilling statistic against a half finds an effect in any recording whatsoever.

## Reading a phone log that has a synchronisation clap in it

The clap is a timing marker, not movement, and it is enormous relative to what follows. On one
StillStanding365 day it reaches 10.29 m/s² against a body maximum of 0.155, 66x the signal.
Left in it sets the y-axis of any plot, dominates any spectrum, and feeds a peak detector a
transient that is not a breath.

```python
import micromotion as mm

# trim the settling window from the start only, keeping the tail
rec = mm.read_phone("221.tsv", trim_start_s=35, trim_end_s=0)

rec.meta["channel"]         # "accel" -- gF*, the accelerometer, converted to m/s^2
rec.meta["channel_rates"]   # each sensor's own rate, which is not the rate of the file's rows
```

From 0.15.0 this returns the accelerometer. Before that it returned the fused `ax/ay/az` silently,
which advances at the gyroscope's ~15 Hz and whose noise floor differs between handsets. Pass
`channel="fused"` if you specifically want the fusion's tilt correction, and see
[Traps](Traps) first.

35 s is the measured settling time for this corpus rather than a guess, since both posture and
heart rate are still moving before then. Using 12 s, as an earlier pipeline of ours did, leaves
enough settling in to hide a real year-long trend behind it.

## Checking that a coordinate rotation was correct

Quantity of motion is rotation-invariant, so it is the test:

```python
before = qom(data)
rotated = data.copy()
rotated[:, 1::3] = -data[:, 2::3]     # Y_new = -Z_old
rotated[:, 2::3] =  data[:, 1::3]     # Z_new =  Y_old
assert abs(qom(rotated) - before) / before < 1e-12
```

If it moves at all, the transform is not a rotation, and the usual culprit is an axis swap, which
is a reflection and reverses every sway direction while leaving magnitudes untouched.

## Working with audio you cannot redistribute

Copyrighted stimuli can still be characterised in a public deposit: deposit the *features*. A
tempogram is an autocorrelation of an onset envelope and carries no spectral content; per-second
spectral summaries are five numbers a second from a 44.1 kHz source. Neither inverts to audio.

This matters beyond compliance. A figure drawn from the audio can only show the tracks you may
publish, so half its panels vanish; a figure drawn from deposited features shows all of them and
reproduces from the public record alone.

Choose the feature for the question. Tempo alone did not separate six stimuli here, since three
sat at 120 bpm and two at 140, while the harmonic fraction split them cleanly, from 0.002 for a
metronome to 0.78 for the music tracks.

## Checking that a copy of a definition still matches this package

You need this when a measurement is reimplemented somewhere that cannot import `micromotion` — an
archival record that must run standalone, a collaborator's MATLAB, a notebook frozen with a paper.
The copy is a fork, and the failure mode is that it goes on computing the definition this package
used to have.

Compare numerically, not by reading. Two implementations can differ in every line and agree to the
last bit, and can match line for line and disagree because a default moved underneath one of them.

```python
import numpy as np
import micromotion as mm

fs, n = 100.0, 12000
rng = np.random.default_rng(0)
t = np.arange(n) / fs
# content inside the band, below it and above it: two filters that differ only at the edges look
# identical on a signal that has nothing at the edges
x = np.column_stack([
    np.sin(2 * np.pi * f * t) + 0.3 * np.sin(2 * np.pi * 8.0 * t) + 0.05 * rng.standard_normal(n)
    for f in (0.05, 0.7, 3.1)
]) * 10.0

theirs = their_bandpass(x, fs)              # the copy under test
ours = mm.bandpass(x, fs)
worst = np.abs(theirs - ours).max() / np.abs(ours).max()
print(f"worst disagreement {worst:.2e}")    # anything above ~1e-9 in one process is real
```

Three things to get right, each of which has hidden a real difference:

**Exercise the constants where they bite.** `NYQUIST_MARGIN` does nothing when the band ceiling sits
far below Nyquist, so at 100 or 200 Hz a drifted margin is invisible. Add a rate where the ceiling
approaches Nyquist — near 10 Hz for a 5 Hz ceiling — even if no recording uses it. You are comparing
definitions, not data.

**Find the unit rather than assuming it.** A copy taking m/s² where you pass g disagrees by a factor
of 9.8, which reads as catastrophic drift and is nothing of the kind. Try both and report which one
matched.

**Report the quadrature rule rather than enforcing one.** `velocity_from_acceleration` takes
`integrate="rectangle"` or `"trapezoid"` because both are in use and they differ systematically by a
fraction of a per cent. A copy that matches the other rule has not drifted; it has made the other
choice, and what you want recorded is which.

And if a copy yields no comparison at all — because it spells the function differently, say — treat
that as a failure. A check that silently covers nothing reports agreement just as loudly as one that
covers everything.
