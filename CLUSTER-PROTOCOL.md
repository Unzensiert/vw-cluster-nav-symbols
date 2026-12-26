# Cluster protocol: how navigation reaches a VW instrument cluster

What I found out about the cluster side, so you don't have to start from zero. It does not depend on the head unit maker: every MIB2 unit talks to the cluster through the same functions. How to get the data out of CarPlay is a different topic, see [mib2-delphi-carplay-cluster](https://github.com/Unzensiert/mib2-delphi-carplay-cluster/blob/main/FINDINGS.md).

**How sure is it?**

| Label | Meaning |
|---|---|
| **car** | seen or measured in my test car (VW Touran 5T, 2016, analogue cluster with a monochrome centre display) |
| **code** | read from the stock software of one firmware (MIB2 Standard Delphi, `MST2_EU_VW_P0231D`, HMI `H25.14.89`); other builds may differ |
| **others** | reported by other projects, linked; not verified by me |
| **open** | nobody I know of has shown it |

State: 26 December 2026.

## 1. Writing to the cluster

Navigation goes through the BAP control unit NavSD (LSG 50). Everything in this section is **code** unless marked otherwise.

| Function | Content |
|---|---|
| 17 | guidance on or off |
| 18 | distance to the maneuver, unit, bar 0 to 100 |
| 20 | two texts: road (up to 75 bytes) and signpost (up to 30 bytes) |
| 21, 22 | distance and time to the destination |
| 23 | up to three maneuvers |
| 24 | lanes, at most 6 |
| 38 | info state. The stock value 6, "navigation on mobile device", hides the arrows |
| 39 | display type. Both 0 and 255 showed arrows (car) |

**What a maneuver contains (code):** main element, direction, height level and side roads.

**Direction** is one byte, counter-clockwise, 256 for a full circle:

| 0 | 32 | 64 | 96 | 128 | 160 | 192 | 224 |
|---|---|---|---|---|---|---|---|
| straight | half left | left | sharp left | back | sharp right | right | half right |

From a CarPlay angle, for roundabouts and squares (21 to 24): `round(-angle / 22.5) * 16`, modulo 256 (same rounding as in [mst2-cluster-nav](https://github.com/perkthefox/mst2-cluster-nav)). Turns (13, 14) only know 45° steps: `round(-angle / 45) * 32`, modulo 256, and never 128.

### Which pairs the stock software knows (code)

This table comes from the arrow renderer **in the radio**. It gets the same data as the cluster, but the cluster has its own pictures and may draw fewer.

| Element | Meaning | Directions |
|---|---|---|
| 13, 14 | turn, turn on the main road | 0, 32, 64, 96, 160, 192, 224 |
| 15 / 16 | exit right / left | 0, 192, 224 / 0, 32, 64 |
| 17, 18 | service road | any |
| 19 | fork, two ways | 64, 192 |
| 20 | fork, three ways | 0, 64, 192 |
| 21, 22 | roundabout, right-hand / left-hand traffic | all 16 steps |
| 23, 24 | square, right-hand / left-hand traffic | all 16 steps |
| 25 | U-turn | 64, 192 |
| 12 | change lane | 64, 192 |
| 26, 27, 29, 30 | leave roundabout; prepare roundabout, square | any |
| 28 / 31 | prepare turn / prepare U-turn | 0, 64, 192 / 64, 192 |
| 34, 35 | Michigan turn, double turn | 64, 192 |
| 2, 6 to 10 | direction to destination, off-road, off map, no route, calculating, recalculating | all 16 steps |
| 3, 4, 5 | arrived, near the destination, arrived with the destination off the map | 64 = left, 192 = right, otherwise neutral |
| 11 | follow the road | any |

More rules from the same code:

- **Side roads** are raw direction bytes, one per road. At most 16 fit: the field has 17 bytes including the length, and the stock code does not cut it for you. Never send 128, that is your own road. The stock software only keeps them for elements 0, 6, 7, 11 to 16 and 21 to 24.
- **The bar** is used with 3 to 5, 13 to 22, 25 to 27 and 32 to 35. With the bar on, the stock software marks the number as invalid.
- Elements 32 and 33 (ramps) are internal. The cluster receives them as 15 and 16.
- **Height level:** 0 none, 1 up, 2 down. CarPlay has no data for it.
- **Lanes:** direction, side directions, type (1 = normal), line left and right (0 none, 1 solid, 2 dashed), description (0 = lane available, 15 = none), recommendation (0 no, 1 yes, 2 best). The radio only announces a change, the cluster then has to fetch the list.
- There is no switch for monochrome or colour clusters, and the cluster does not report which symbols it knows. You have to look.

## 2. What a monochrome cluster really draws

**All 81 test pictures with stills: [CLUSTER-PICTURES.md](CLUSTER-PICTURES.md)**

| Picture | My car (**car**) | Elsewhere (**others**) |
|---|---|---|
| Turn 13 with 0, 64, 192 | **yes** | yes, on a [monochrome Skoda](https://github.com/kkrvch/mib-std2-kombibridge/pull/2) |
| Slight and sharp turns 13 with 32, 224, 96, 160 | **yes** | 32 and 224 only in an emulated digital cluster, [mst2-cluster-nav](https://github.com/perkthefox/mst2-cluster-nav) |
| Turn 13 with 128 or 22.5° steps | no, stays empty | 128 stays empty, [AAtoKombi](https://github.com/MrGame11/mib-std2-AAtoKombi) |
| Follow the road 11 with 0 | **yes**, without the road name | yes, on one [colour cluster](https://github.com/ouyangno54/682-CarPlayKombi) |
| Roundabout 21 | **yes**, 12 of 16 steps tried, 128 included | with the exit direction, on a monochrome Skoda, [AAtoKombi](https://github.com/MrGame11/mib-std2-AAtoKombi) |
| U-turn 25 with 64, 192 | **yes** | yes, [AAtoKombi](https://github.com/MrGame11/mib-std2-AAtoKombi) |
| Arrived 3 with 0, 64, 192 | **yes** | empty on one [colour cluster](https://github.com/ouyangno54/682-CarPlayKombi) |
| Exits, forks, lane change | **yes** | drawn on one [colour cluster](https://github.com/ouyangno54/682-CarPlayKombi) |
| Service road 17, 18 | no, stays empty | empty on one [colour cluster](https://github.com/ouyangno54/682-CarPlayKombi) |
| Side roads | **yes** for 13 and 21, no for 11 | on a [digital cluster](https://github.com/kkrvch/mib-std2-kombibridge/pull/14) |
| Prepare 28, 29, 31 and double turn 35 | **yes** | partly, on a [digital cluster](https://github.com/kkrvch/mib-std2-kombibridge/pull/14) |
| Second and third maneuver | no | ignored by a [digital cluster](https://github.com/kkrvch/mib-std2-kombibridge) |
| Signpost text | after the road text, cut off early | open |
| Lanes | **yes** | on [digital clusters](https://github.com/chrzanowy/mhi2-aid-carplay) |
| Distance, bar, road name | **yes** | yes, [AAtoKombi](https://github.com/MrGame11/mib-std2-AAtoKombi) |

## Corrections welcome

If something here is wrong or your cluster behaves differently, a pull request is welcome. I do not promise to answer quickly.
