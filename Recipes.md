Worked examples for questions that come up repeatedly. They are starting points, not finished
analyses, so check [Traps](Traps) before trusting any of them on new data. The snippets assume
`import numpy as np` and `import micromotion as mm`.

## Quantity of motion for every marker in a file

```python
import numpy as np
import micromotion as mm

rec = mm.read("mocap_data/A0001.tsv")
for name in rec.markers:
    xyz = mm.interpolate_gaps(rec.marker(name), max_gap=200)
    xyz = xyz[~np.isnan(xyz).any(axis=1)]
    if len(xyz) < rec.fs * 60:
        continue
    print(name, round(mm.qom(xyz, rec.fs, kind="position").mean_mm_s, 3))
```

Drop series that are more than about 20% missing, and do not fill them.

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

Carry the native and legacy columns even when they are not used. Someone will ask, and
recomputing a corpus takes 10 minutes.

Record the task instruction and the body placement in the same table. They matter
more than any filter choice.

## Separating breathing and heartbeat from posture

```python
raw    = mm.qom(acc, fs, unit="g")                          # everything
noresp = mm.qom(acc, fs, unit="g", band="noresp")           # above respiration, 0.45-5 Hz
comp   = mm.qom(acc, fs, unit="g", variant="compensated")   # postural only
mm.band_share(np.linalg.norm(acc, axis=1), fs,
              num_band=(0.8, 2.5), den_band=(0.2, 5.0))     # the heart's share, bands stated
```

The `noresp` band drops the 0.15–0.45 Hz stretch that, on a chest-worn sensor, is mostly the
ribcage rotating the sensor in gravity and not the body travelling. The choice between it and the
default band depends on the purpose, so state which one a figure used. The compensated variant
goes further, raising the lower edge to 0.5 Hz and notching the recording's own cardiac peak. In
one chest-worn dataset the heartbeat's share of 0.2–5 Hz acceleration power is 25% at
0.8–2.5 Hz. A share quoted without both its bands can produce four incompatible figures for the
same signal, so `band_share` will not run without them.

![The power spectrum of the vertical acceleration of a synthetic standing body, on log axes, with a breathing band and a cardiac band shaded and the peak that spectral_peak finds in each marked](https://raw.githubusercontent.com/fourMs/micromotion/main/docs/img/spectrum-peaks.png)

The spectrum `mm.spectral_peak` reads, on `mm.examples.worn_acceleration`, with the peak it returns in a breathing and a cardiac band. Both rhythms are built into the synthetic signal; on a real chest-worn sensor the heart is often not a peak.

## Is a rate a rate, or the edge of the search band?

```python
r = mm.spectral_peak(x, fs, (0.7, 2.2))          # NaN unless the band holds a real peak
r["freq"], r["is_peak"], r["excess"]

s = mm.band_edge_sweep(x, fs, (0.7, 2.2))        # or: is an answer already in hand the edge?
s["follows"], s["factor"], s["ratio"]

s = mm.band_edge_sweep(days, fs, (0.7, 2.2),     # a whole collection, against a worn reference
                       reference=watch_hz)
s["r_max"]                                        # the best correlation at any edge
```

Every spectrum has a maximum inside every band, so a peak search always returns something. Use
`spectral_peak`, which returns NaN when the band holds nothing, and count the NaNs as part of the
result. For a number that already exists, sweep the lower edge. A real rhythm gives the same
answer at every edge below it, and an answer that is the edge gives a fixed multiple of whatever
edge it is handed. `follows` says which. Keep the swept edges below the
the expected frequency, since an edge above the rhythm makes any estimator follow it, correctly.

`estimator=` takes any callable, called as `estimator(item, fs, (lo, hi))`, so this works on a
pipeline that is not a micromotion function at all. In one case a heart rate read from a year of
video was 1.24 to 1.33 times its own filter's lower edge, and none of its values ever sat on that
edge.

## A heart rate from a chest accelerometer that shows no cardiac peak

```python
env = mm.pulse_envelope(acc, fs)                 # 5–30 Hz, rectified, summed over axes, at 32 Hz
r = mm.pulse_rate(acc, fs)                       # spectral_peak on that envelope, 0.7–2.2 Hz
r["bpm"], r["is_peak"], r["excess"]              # NaN where the envelope holds no peak
```

On a standing body the acceleration spectrum falls so steeply through the cardiac band that the
heartbeat's fundamental rarely stands above it: 96 of 160 standstill bouts on 16 chest vests held
no 1–2 Hz peak at all. The heartbeat is also a train of short mechanical pulses whose energy sits
at 5–30 Hz, where sway has nothing, and the timing of those pulses survives rectification. The
envelope's spectrum has the heart where the acceleration's has a slope: 120 of the same 160 bouts
give a peak, 106 of them within 5 beats a minute of the vest's own ECG, median difference 1.1 and
no bias. The 40 absences sit in 3 bodies whose 5–30 Hz vibration is no weaker than anyone's, so a
loose sensor is not the explanation and the NaNs are part of the result.

Run the control that is already in the recording. On the same performers' walking bouts the
envelope's peak is the step rate, a peak in 140 of 160 and agreement with the ECG in 13, so the
function is for a trunk that stands or sits still. Then sweep the lower edge once per recording set
(`mm.band_edge_sweep(envs, 32.0, (0.7, 2.2))`); on these vests the median stays at 96 a minute
from 0.49 to 0.91 Hz. And know the ceiling: a heart beating at the band's upper edge loses its
interior peak, so widen the band before concluding that a fast heart is absent.

## Does a series run one way in time?

Test the time-reversal asymmetry against surrogates that keep the spectrum and the amplitude
distribution and destroy the direction:

```python
from micromotion import dynamics as dyn
r = dyn.surrogate_test(x, lambda s: dyn.trev(s, tau), n=99)
```

Count three things across recordings: the share beyond the surrogates (5 % expected without a
direction), the median absolute z, and the share with the majority sign (50 % expected). A few
weight shifts make any series look directional, so repeat the test with the largest 1 % of the
increments left out before calling it a property of the body. For beat-to-beat intervals read
`mm.guzik_index(rr)` and `mm.porta_index(rr)` beside it.

## A whole session in one picture

Draw every person's head as a row of colour, with time along:

```python
import numpy as np, matplotlib.pyplot as plt
import micromotion as mm

g = mm.mocapgram(heads, fs, jump=80)          # heads: one (n, 3) array per person, in mm
img = np.where(np.isnan(g["image"]), 1.0, g["image"])
plt.imshow(img, aspect="auto", interpolation="nearest")
```

Red, green and blue are the three axes about each head's own centre, and `g["scale"]` is the
distance drawn as full colour. Read the picture for three things: which colours dominate (the
directions people move in), whether the colours drift or flicker (slow wandering or fast motion),
and whether anything runs vertically through all rows (an event the whole room answered). Sort the
rows by `mm.qom` before drawing, stillest at the top. Rows with white gaps had a marker jump.

![A mocapgram of eight synthetic standing heads, one row each, sorted from stillest to least still, with a vertical stripe where all eight fidget at the same moment and one row blanked before a marker jump](https://raw.githubusercontent.com/fourMs/micromotion/main/docs/img/mocapgram.png)

`mm.mocapgram` on eight synthetic heads from `mm.examples`, sorted by `mm.qom`. The stripe at 210 s is a fidget all eight share, and the bottom row lost its start to a label swap that `jump=80` removed.

## Aligning two devices with no shared clock

```python
t1, hr1 = mm.instantaneous_rate(haemoglobin, 75.0)
t2, hr2 = mm.instantaneous_rate(np.linalg.norm(chest_acc, axis=1), 100.0)
r = mm.search_lag(t1, hr1, t2, hr2, max_lag_s=300)
if r["confident"]:
    t2_aligned = mm.apply_lag(t2, -r["lag_s"])
```

The lag is positive when a shared event comes later on the second series' clock than on the
first one's. A device switched on 40 s after another sees each shared event 40 s earlier on its
own clock, so the lag is -40 s, and `apply_lag(t2, -r["lag_s"])` puts it on the first one's clock.

The alignment works because both devices see the same heart, and a heart rate wanders in a way
specific enough to match. A flat rate cannot be aligned.

If both recordings contain a sync clap, `mm.find_transient(x, fs, search_s=20)` is exact and
needs no assumptions.

![Heart-rate tracks of two synthetic devices, first each on its own clock and then with the second moved onto the first one's clock by apply_lag, where the two tracks coincide](https://raw.githubusercontent.com/fourMs/micromotion/main/docs/img/align-heart-rate.png)

`instantaneous_rate`, `search_lag` and `apply_lag` on two synthetic devices that sample one wandering pulse, the second switched on 40 s after the first.

## Balance board to millimetres

```python
rec = mm.read_balance_board(path)
cop = rec.data * np.array(mm.io.BOARD_MM)      # normalised 0-1 -> mm
grid, cop = mm.regularize(rec.t, cop, fs_out=20.0, max_gap_s=2.0)
mm.sway_geometry(cop), mm.ellipse_area_95(cop)
```

The board is irregularly sampled with duplicate and backward timestamps. `regularize` sorts
and cleans before interpolating, and refuses to bridge long gaps.

## Is this motion structured or random?

```python
from micromotion import dynamics as dy
dy.dfa(speed)["alpha"]        # 0.5 white, 1.0 pink, 1.5 Brownian
dy.surrogate_test(speed, dy.trev, n=99)
```

The surrogate test asks whether the series differs from a linear Gaussian process with the
same spectrum and distribution. Use at least 99 surrogates for anything reportable, since 25 gives
a p value that cannot go below 0.038.

![Fluctuation against window length on log axes for white noise, pink noise, Brownian motion and the speed of a synthetic head, each with its fitted exponent alpha](https://raw.githubusercontent.com/fourMs/micromotion/main/docs/img/dfa-scaling.png)

`dy.dfa` on three seeded reference noises and on the speed of `mm.examples.standstill`. The noises are straight lines; the synthetic speed bends, so its single exponent describes none of its scales well. Plot `F` against `scales` before quoting `alpha`.

## Checking a dataset before use

```python
from micromotion import validate

findings = []
for name in rec.markers:
    findings += validate.validate_series(
        rec.marker(name), t=rec.t, documented_hz=rec.fs, where=f"{path}:{name}")

for f in findings:
    print(f)                       # each carries check, severity, message, where
validate.raise_on_error(findings)  # stop rather than build on an error
```

Run the validation over a whole corpus before computing anything from it. On one collection of 172 files it
found 14 marker series whose gaps were encoded as coordinate triplets of zeros, one of them
covering 41% of the recording, in data that had been in use for years.

## Is the recording actually stationary throughout?

```python
speed = mm.speed_from_position(rec.marker("head"), rec.fs)
print(validate.edge_motion(speed, rec.fs))     # which end, and by how much
head, tail = validate.settling_time(speed, rec.fs)
clean = speed[int(head * rec.fs) : len(speed) - int(tail * rec.fs)]
```

Do this even for a recording believed to be trimmed, since `settling_time` measures the
recording against its own settled interior, not against one number for the protocol.

![Band-limited speed of a synthetic head on a log scale over six minutes, with a burst of motion at each end and the stretches settling_time says to trim shaded](https://raw.githubusercontent.com/fourMs/micromotion/main/docs/img/settling-trim.png)

`settling_time` on a synthetic head with motion added at both ends; the shaded stretches are the returned `(head, tail)`.

## Did a group respond to a shared moment?

```python
events = [12.4, 48.9, 91.2]                    # from the stimulus, not from the movement
ratio  = mm.participation_ratio(series, events, fs)   # series is (n_people, n_samples)
null   = mm.sliding_null(series, fs)                  # the same statistic at every moment
p = (null >= ratio.mean()).mean()
```

Compare against `sliding_null`, not against 0.5, which [Traps](Traps) explains.

## Reading a phone log that has a synchronisation clap in it

The clap is a timing marker, not motion, and it is enormous relative to what follows. On one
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

This returns the accelerometer, `gF*`, converted to m/s². Pass `channel="fused"` for the
fusion's tilt correction instead, and read [Traps](Traps) on its noise floor first.

The trim of 35 s is the measured settling time for this corpus, since both posture and heart
rate are still changing before then. A 12 s trim leaves enough settling in to hide a real
year-long trend behind it.

## Checking that a coordinate rotation was correct

Quantity of motion is rotation-invariant, so it is the test:

```python
before = qom(data)
rotated = data.copy()
rotated[:, 1::3] = -data[:, 2::3]     # Y_new = -Z_old
rotated[:, 2::3] =  data[:, 1::3]     # Z_new =  Y_old
assert abs(qom(rotated) - before) / before < 1e-12
```

If it moves at all the transform is not a rotation, and the usual culprit is an axis swap, which
[Traps](Traps) describes.

## Working with audio that cannot be redistributed

Copyrighted stimuli can still be characterised in a public deposit by depositing the *features*.
A tempogram is an autocorrelation of an onset envelope and carries no spectral content.
Per-second spectral summaries are five numbers a second from a 44.1 kHz source. Neither inverts to
audio.

A figure drawn from the audio can only show the tracks that may be published, so half its panels
vanish. A figure drawn from deposited features shows all of them and reproduces from the public
record alone.

Choose the feature for the question. Tempo alone did not separate six stimuli here, since three
sat at 120 bpm and two at 140, while the harmonic fraction split them cleanly, from 0.002 for a
metronome to 0.78 for the music tracks.

## Checking that a copy of a definition still matches this package

This check applies wherever a measurement is reimplemented and cannot import `micromotion`, such
as an archival record that must run standalone, a collaborator's MATLAB, or a notebook frozen with
a paper. Compare
numerically, not by reading, since two implementations can differ in every line and agree to the
last bit, and can match line for line and disagree because a default moved underneath one of them.
[Traps](Traps) has what such a comparison has found here.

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

Three things have each hidden a real difference here. First, exercise the constants where they
bite. `NYQUIST_MARGIN` does nothing when the band ceiling sits far below Nyquist, so at 100 or
200 Hz a drifted margin is invisible. The test needs a rate where the ceiling approaches Nyquist,
near 10 Hz for a 5 Hz ceiling, even if no recording uses it. Second, find the unit and do not
assume it. A copy taking m/s² where the test passes g disagrees by a factor of 9.8, which reads as
catastrophic drift and is nothing of the kind. Try both and report which matched. Third, report the
quadrature rule and do not enforce one. `velocity_from_acceleration` takes `integrate="rectangle"`
or `"trapezoid"` because both are in use, and a copy that matches the other rule has made the
other choice, not drifted.

If a copy yields no comparison at all, for example because it spells the function differently,
treat that as a failure. A check that silently covers nothing reports agreement as loudly as one
that covers everything.
