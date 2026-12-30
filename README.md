# FEAT_Learned_D2Net

**PAI-SG Phase 11 `D2-Net` - first-pass (S) check passed: it runs and does better than a simple reference on simple data**

> Trained and tested on KITTI Object (CC BY-NC-SA 3.0): **the released weights are for non-commercial use only**; the data are not included.

Part of the Physical AI Spider Grid (PAI-SG) of the Statera Working Group. **S level**: one fixed setting, no tuning, judged on seed 777, small controlled data. It is not a benchmark and not evidence for a robot, a Jetson or a driving stack.

## Status

| item | function (Taxonomy) | learning paradigm | evidence_level | S verdict (seed 777) | value (seed 777) | seeds passed |
|---|---|---|---|---|---|---|
| D2-Net | `representation.feature_embedding` | supervised (synthetic homographies) | from_scratch, S budget | pass | 0.877 | 5 / 5 |

## Method

Describe-and-detect: the detection score comes from the descriptor channels, score-weighted triplet loss. Reference: the same matches shuffled; minimum = reference + 0.20.

This is a **light re-implementation of the core idea** written for this check (small network, short schedule), not the authors' code and not a reproduction of the paper's numbers.

Paper: Dusmanu et al., D2-Net: A trainable CNN for joint description and detection of local features, CVPR 2019

## Results

Data: KITTI Object images (grey, 128x416, frames 0-2999, every 5th frame is test) and random homographies of them with exact ground truth; 300 test pairs.

Value: MMA@3px of mutual matches of 256 key points.

| seed | run | value | reference | minimum | loss first 10 % -> last 10 % | S verdict |
|---|---|---|---|---|---|---|
| 777 | `fm_d2net` | 0.877 | 0.004 | 0.204 | 0.514 -> 0.309 | pass |
| 778 | `fm_d2net_s778` | 0.878 | 0.005 | 0.205 | 0.512 -> 0.307 | pass |
| 779 | `fm_d2net_s779` | 0.875 | 0.005 | 0.205 | 0.517 -> 0.308 | pass |
| 780 | `fm_d2net_s780` | 0.878 | 0.004 | 0.204 | 0.520 -> 0.308 | pass |
| 781 | `fm_d2net_s781` | 0.876 | 0.005 | 0.205 | 0.517 -> 0.309 | pass |

All 5 finished seeds: mean 0.877, range 0.875 - 0.878 (failed runs included).

![training loss](curve.png)

<details><summary>Details of the seed-777 run</summary>

| key | value |
|---|---|
| params | 388858 |
| bs | 8 |
| mutual_matches | 175.89 |
| simple_reference | 0.004 |
| train_min | 5.7 |
| peak_vram_gb | 0.85 |

</details>

Planar synthetic motion only: this says nothing about real viewpoint change, day/night or indoor benchmarks.

S rule: completed; mean training loss of the last 10 % of the steps <= 0.8 x the first 10 %; value >= minimum. All limits were fixed before the runs.

## Weights

Release v1.0: `fm_d2net_model.pth` (1.6 MB), SHA-256 `438d8af1f456f829e8c5d3853d0f540c60678ac0ebf8a89da70f87f83a79d15d`.

## Reproduce

```bash
export P2_ROOT=$PWD/work && mkdir -p $P2_ROOT/datasets   # put the data named above in $P2_ROOT/datasets
cd code
P2_SEED=777 python p11_match.py --model d2net --name fm_d2net
python s_table.py
```

Environment: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4. Code license: MIT.
