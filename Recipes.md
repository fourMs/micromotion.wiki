Worked examples for questions that come up repeatedly. Each is a starting point rather than a
finished analysis — check [Traps](Traps) before trusting any of them on your own data.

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

Record the **task instruction** and the **body placement** in the same table. They matter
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
same spectrum and distribution. Use at least 99 surrogates for anything reportable — 25 gives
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
found fourteen marker series whose gaps were encoded as coordinate triplets of zeros — one of them
41 per cent of the recording — in data that had been in use for years.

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

Compare against `sliding_null`, **not** against 0.5 — see [Traps](Traps) for why testing a group
stilling statistic against a half finds an effect in any recording whatsoever.
