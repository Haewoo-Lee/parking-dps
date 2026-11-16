# Interaction-Aware Parking Spot Assignment for Automated Vehicle Fleets via Direct Policy Search

Animations accompanying the paper (preprint link will be added here).

When many automated vehicles enter a parking lot within a short time (e.g., vehicles unloaded at a port terminal or arriving before an event), the spot assigned to one vehicle delays the vehicles behind it: its maneuver blocks the aisle, and following vehicles must yield or wait at the entrance. We optimize an interpretable assignment cost with 14 parameters directly on the mean parking time of the whole fleet, using the cross-entropy method. The resulting policy (**DPS**) keeps consecutive targets about four spots apart, avoids the routes of other vehicles, and fills the lot from far to near when it is about to become full.

All panels of one animation use the same arrival times. Numbers in the panel titles are means of that single episode; the means over 20 arrival seeds reported in the paper are given below each animation.

Legend: blue = cruising, purple = maneuvering, yellow = yielding, orange = waiting, gray = parked, red outline = assigned spot.

## Whole lot, 340 vehicles, mean headway 4 s

Customized (top) vs. DPS (bottom). Under Customized, a queue builds up at the entrance; DPS spreads consecutive vehicles over different aisles and admits them as they arrive.

![whole lot, 340 vehicles](media/whole_340x4_custom_vs_dps.gif)

Mean parking time over 20 seeds: DPS 39.6 s, Customized 89.3 s (of which 3.1 s and 43.8 s are spent waiting at the entrance).

## Zones A–C, 125 vehicles, mean headway 4 s

Closest, Customized, and DPS. Closest packs the spots next to the entrance, so that maneuvers block the entrance aisle. The animation is cut once DPS and Customized have finished.

![zones A-C, 125 vehicles](media/abc_125x4_three.gif)

Mean parking time over 20 seeds: DPS 47.3 s, Customized 83.4 s, Closest 561.9 s.

## Zones A–C, 30 vehicles, mean headway 16 s

In light traffic, DPS uses spots at an intermediate distance with gaps between consecutive targets, instead of filling the far rows first.

![zones A-C, 30 vehicles](media/abc_30x16_custom_vs_dps.gif)

Mean parking time over 20 seeds: DPS 28.3 s, Customized 35.5 s.

## Maneuver tracking by nonlinear MPC

One rear-first parking maneuver: the Reeds–Shepp reference and its closed-loop tracking by a nonlinear MPC on the kinematic bicycle model.

![MPC tracking](media/mpc_single_vehicle.gif)

## Data

The lot layout follows the Dragon Lake Parking (DLP) dataset ([link](https://sites.google.com/berkeley.edu/dlp-dataset)). This repository contains no data from the dataset.

## Citation

Will be added with the preprint.
