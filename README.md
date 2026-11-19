# Online Joint GNSS/IMU/UWB Estimation for Cooperative Vehicle Localization

## Three-scene field replay

[![Synchronized camera, trajectory and horizontal error replay for Honda and its peer on all three drives](media/three-scene-replay.gif)](media/three-scene-replay.mp4)

[Watch the full-resolution MP4](media/three-scene-replay.mp4) · [Open the animated GIF](media/three-scene-replay.gif)

Both camera views come from the original vehicle recordings. At 12× playback, the trajectories and error traces advance through the paper’s one-second evaluation epochs. Each camera frame was acquired and recorded by the displayed time and is at most 0.30 s old. Gaps indicate unavailable common estimates. The clock shows Hong Kong local time.

## Horizontal positioning accuracy

Each cell reports the vehicle’s absolute horizontal RMSE in metres against its postprocessed Inertial Explorer reference. Online methods share the same eligible epochs across both vehicles.

| Method | Taitong Honda | Taitong KIA | HKSTP Honda | HKSTP Tesla | Open-sky Honda | Open-sky Tesla |
|---|---:|---:|---:|---:|---:|---:|
| Receiver PVT¹ | 2.355 | — | 6.393 | — | 2.362 | — |
| Single-vehicle LC | 3.852 | 5.963 | 5.244 | 7.926 | 4.216 | 4.501 |
| Single-vehicle TC-SPP | 8.750 | 10.417 | 9.907 | 11.921 | 5.762 | 4.533 |
| Single-vehicle float RTK/IMU TC | 2.048 | 1.842 | 1.540 | 2.324 | 1.352 | 1.683 |
| **Online Joint** | 1.628 | 1.750 | 1.135 | 1.786 | 1.146 | 1.658 |
| Joint reduction vs. float RTK/IMU | 20.50% | 5.00% | 26.28% | 23.15% | 15.24% | 1.47% |

¹ Honda receiver PVT uses the nearest state within 10 ms. The four online methods require arrival by the evaluation epoch and a state age of at most 0.25 s. Peer PVT was not evaluated.

## Coverage and computation

| Sequence | Scored / planned epochs | Joint solves | Median solve (ms) | P95 solve (ms) | Mean CPU (% of one core) | Peak RSS (MiB) |
|---|---:|---:|---:|---:|---:|---:|
| Taitong · Suburban | 387 / 388 | 1,059 | 71.2 | 96.4 | 71.5 | 417.9 |
| HKSTP · Dense Urban Canyon | 238 / 238 | 586 | 51.6 | 91.2 | 60.4 | 300.6 |
| Open-sky | 211 / 285 | 439 | 105.7 | 219.3 | 68.7 | 360.8 |

Solve times cover primary joint solves across each complete replay. Open-sky used 104 additional post-rejection refits. CPU and resident memory cover the estimator process during each planned evaluation window, including both frontends and both backend configurations. HKSTP process counters came from a matched instrumented repeat.
