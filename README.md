# Interaction-Aware Parking Spot Assignment for Automated Vehicle Fleets via Direct Policy Search

Animations accompanying the paper (preprint: [arXiv:2612.02973](https://arxiv.org/abs/2612.02973); submitted to IEEE Transactions on Intelligent Transportation Systems).

When many automated vehicles enter a parking lot within a short time (e.g., vehicles unloaded at a port terminal or arriving before an event), the spot assigned to one vehicle delays the vehicles behind it: its maneuver blocks the aisle, and following vehicles must yield or wait at the entrance. We optimize an interpretable assignment cost with 13 parameters directly on the mean parking time of the whole fleet, using the cross-entropy method. The resulting policy (**DPS**) keeps consecutive targets about four spots apart, avoids the routes of other vehicles, and fills the lot from far to near when it is about to become full.

**How to read the animations.** Each animation replays one episode, with the same arrivals for all policies.

| Color | Meaning |
|---|---|
| blue | driving along the aisle to the assigned spot |
| yellow | yielding: slowing down or stopped because another vehicle has priority |
| orange | waiting next to the spot until the parking maneuver can start |
| purple | parking maneuver (Reeds–Shepp path) |
| gray | parked |
| red outline | spot assigned to a vehicle that is in the lot but has not parked yet |
| light gray fill | spot already occupied when the episode starts (partially occupied lot) |

The panel title shows the elapsed time, the number of parked vehicles, the **entrance queue** (vehicles that have
arrived but cannot enter yet; they are not drawn), and the **mean parking time** (arrival to parked) of the vehicles
parked so far, which at the last frame is the mean of the episode. The paper reports means over 20 episodes with
different arrival seeds, given below each animation, so the numbers differ slightly. `playback ×N` is the speed-up
relative to real time. In the comparison with a known next arrival, the title also shows the time until the next
vehicle is due (0 while vehicles are queuing at the entrance).

## Whole lot, 340 vehicles, mean headway 4 s

Customized (top) vs. DPS (bottom). Under Customized, a queue builds up at the entrance; DPS spreads consecutive vehicles over different aisles and admits them as they arrive.

![whole lot, 340 vehicles](media/whole_340x4_custom_vs_dps.gif)

Mean parking time over 20 seeds: DPS 39.7 s, Customized 89.3 s (of which 3.3 s and 43.8 s are spent waiting at the entrance).

## Zones A–C, 125 vehicles, mean headway 4 s

Closest, Customized, and DPS. Closest packs the spots next to the entrance, so that maneuvers block the entrance aisle. The animation is cut once DPS and Customized have finished.

![zones A-C, 125 vehicles](media/abc_125x4_three.gif)

Mean parking time over 20 seeds: DPS 48.9 s, Customized 83.4 s, Closest 561.9 s.

## Zones A–C, 30 vehicles, mean headway 16 s

In light traffic, DPS uses spots at an intermediate distance with gaps between consecutive targets, instead of filling the far rows first.

![zones A-C, 30 vehicles](media/abc_30x16_custom_vs_dps.gif)

Mean parking time over 20 seeds: DPS 27.6 s, Customized 35.5 s.

## Partially occupied lot: 50% occupied, 100 vehicles, mean headway 5 s

Customized, Random, and DPS on the whole lot with half of the spots occupied at the start (light gray). The policy was trained on an empty lot; it only sees the current set of free spots. Customized follows its fixed row order and sends consecutive vehicles to the few free spots left in its preferred rows, so a queue builds up at the entrance; DPS keeps spreading consecutive vehicles over different aisles.

![partially occupied lot](media/preocc50_100x5_three.gif)

Mean parking time over 20 seeds: DPS 35.6 s, Random 53.9 s (best baseline), Customized 74.2 s.

## Known arrival time of the next vehicle: zones A–C, 30 vehicles, mean headway 32 s

DPS (top) does not know when the next vehicle arrives and keeps spots free between consecutive targets for vehicles that may follow. The extension (bottom) also uses the time until the next arrival, which is shown in the title: when the next vehicle is far off, it sends the vehicle to a spot near the entrance instead of keeping spacing. This very light demand is outside the conditions of the paper (mean headways of 4–16 s) and is shown here because the difference is easy to see.

![known next arrival](media/abc_30x32_dps_vs_known.gif)

Mean parking time over 20 seeds: DPS 28.1 s, with known next arrival 24.9 s.

## Maneuver tracking by nonlinear MPC

One rear-first parking maneuver, tracked by a nonlinear MPC on the kinematic bicycle model. All other spots are drawn as occupied (gray), as assumed when the maneuver is planned. The dashed blue path is the Reeds–Shepp reference and the orange path the one tracked by the MPC; the title shows the maximum deviation between them and the minimum gap to the parked cars.

![MPC tracking](media/mpc_single_vehicle.gif)

## Data

The lot layout follows the Dragon Lake Parking (DLP) dataset ([link](https://sites.google.com/berkeley.edu/dlp-dataset)). This repository contains no data from the dataset.

## Citation

If you find this work useful, please cite:

```bibtex
@article{lee2026parking,
  title   = {Interaction-Aware Parking Spot Assignment for Automated Vehicle Fleets via Direct Policy Search},
  author  = {Lee, Haewoo and Kim, Seungtaek and Lim, Chaeho and Choi, Seibum Ben},
  journal = {arXiv preprint arXiv:2612.02973},
  year    = {2026}
}
```
