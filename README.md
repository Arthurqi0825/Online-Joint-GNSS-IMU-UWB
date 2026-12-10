# Online Joint GNSS/IMU/UWB Estimation for Cooperative Vehicle Localization

## Three-scene field replay

[![Two-vehicle field replay with synchronized camera views, trajectories, and horizontal position errors](media/three-scene-replay.gif)](media/three-scene-replay.mp4)

[Watch the full-resolution MP4](media/three-scene-replay.mp4) · [Open the animated GIF](media/three-scene-replay.gif)

The replay follows the one-second evaluation epochs used in Figs. 4–6 and Tables II–IV. At 12× playback it shows both camera views, the Inertial Explorer (IE) reference, independent float RTK/IMU, and the proposed joint estimate. Times are local to Hong Kong. Each camera frame was acquired and recorded by its display time and is at most 0.30 s old. Gaps in the estimates indicate missing common epochs. On the open highway the 211 evaluation epochs are numbered 1–211 and span 210 s.

## Horizontal positioning accuracy

Each entry is a vehicle’s absolute horizontal RMSE in metres against its IE reference. Vehicle A is the Honda on all three drives. Vehicle B is the KIA in Urban 1 and the Tesla in Urban 2 and Open-sky.

| Method | Urban 1 · Honda | Urban 1 · KIA | Urban 2 · Honda | Urban 2 · Tesla | Open-sky · Honda | Open-sky · Tesla |
|---|---:|---:|---:|---:|---:|---:|
| Receiver PVT¹ | 2.355 | 2.624 | 6.393 | 5.380 | 2.362 | 3.229 |
| Single-vehicle LC | 3.852 | 5.963 | 5.244 | 7.926 | 4.216 | 4.501 |
| Single-vehicle TC-SPP¹ | 8.750 | 10.417 | 9.907 | 11.921 | 5.762 | 4.533 |
| Independent float RTK/IMU | 2.048 | 1.842 | 1.540 | 2.324 | 1.352 | 1.683 |
| Cooperative (UWB off) | 4.306 | 2.753 | 1.812 | 2.939 | 1.360 | 1.656 |
| **Proposed (Online Joint)** | **1.628** | **1.750** | **1.135** | **1.786** | **1.145** | **1.643** |
| Reduction vs. independent float RTK/IMU | 20.50% | 5.00% | 26.28% | 23.15% | **15.32%** | **2.37%** |

¹ Receiver PVT and TC-SPP are supplementary baselines. Receiver PVT is matched within 10 ms. For online estimates, the output must have arrived by the evaluation epoch with a state age of at most 0.25 s. The percentages compare the complete Proposed configuration with independent RTK/IMU. On the two urban routes, Proposed and the historical UWB-off configuration also differ in their GNSS double-difference weighting.

## Coverage and computation

Positioning counts refer to the common scoring epochs in Tables II–IV. Solver timings follow Table VI. A paired epoch has a finalized GNSS update from each vehicle. Its optimizer time is the sum of both updates, including any post-rejection refits. Preprocessing, queuing, and publication are outside this timing.

| Sequence | Positioning epochs | Paired timing epochs | Vehicle updates / refits | Median per paired epoch (ms) | P95 per paired epoch (ms) | Mean CPU (% of one core) | Peak RSS (MiB) |
|---|---:|---:|---:|---:|---:|---:|---:|
| Urban 1 · Taitong | 387 | 368 | 747 / 0 | 148.3 | 195.0 | 71.5 | 417.9 |
| Urban 2 · HKSTP | 238 | 238 | 476 / 0 | 110.6 | 176.3 | 60.4 | 300.6 |
| Open-sky · Sha Tin | 211 | 211 | 422 / 104 | 265.4 | 610.6 | 85.4 | 360.8 |

On Open-sky, 79 of 211 paired epochs contained at least one refit. CPU and resident memory cover the full estimator process. Urban 2 resource counters come from a matched instrumented repeat.

## Result sources

The README, MP4 and GIF use the positioning results of the 9 December 2026 manuscript. The Urban 1 and Urban 2 Proposed results come from the per-route joint-on trajectories scored in the 19 November benchmark. For Open-sky all three artifacts use the 20 November UWB-on replay, archived as `distributed_online_joint_uwb_ablation_20261120/open_sky/on`. The plotted trajectories are the Honda and Tesla aligned outputs. Their relative horizontal RMSE (B relative to A) is 2.049 m across the same 211 epochs.

The [19 November release snapshot](https://github.com/Arthurqi0825/Online-Joint-GNSS-IMU-UWB/tree/f79dd6eced1bf2bf0708f1876052ab82384cb3cf) used the earlier Open-sky joint-on solution and reported 1.146 m for Honda and 1.658 m for Tesla. This accounts for the difference between that snapshot and Table IV.
