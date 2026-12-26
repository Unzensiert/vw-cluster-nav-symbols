# VW cluster navigation symbols

**What can a monochrome VW instrument cluster draw?** Real symbols from a real cluster, plus a simulator to try them.

### ▶ [Open the simulator](https://unzensiert.github.io/vw-cluster-nav-symbols/)

[![Sample drive in the simulator](demo.gif)](https://unzensiert.github.io/vw-cluster-nav-symbols/)

In the simulator you can pick a symbol, change the distance, add lanes, enter a CarPlay maneuver type or a raw code, and play a sample drive.

⭐ **Useful for you? A star helps other VW owners find it.**

## What is in here

| Path | |
|---|---|
| `index.html` | the simulator, plain HTML and JavaScript, no dependencies |
| `symbols/` | 52 symbols as PNG, cut out of a video of the cluster |
| `symbols.json` | element (`e`), direction (`d`), side roads (`s`), name (`n`) and file (`f`) |
| [`CLUSTER-PICTURES.md`](CLUSTER-PICTURES.md) | **photos of all 81 test pictures**: what the cluster draws, what stays empty, what it ignores |
| [`CLUSTER-PROTOCOL.md`](CLUSTER-PROTOCOL.md) | **how to send it**: the cluster functions, element and direction codes, side roads, lanes, bar |

File names are `element-direction.png`, for example `13-64.png` for a left turn. Side roads follow after `-n`.

## What works, and what was really tested

- **Drawn by the cluster** (test pictures, car parked): slight and sharp turns, roundabouts with the exit direction, side roads, exits, forks, lane changes, U-turns, destination, lanes and the distance bar.
- **Stays empty:** turns in 22.5 degree steps, turn "back", service roads.
- **Ignored:** a second and third maneuver.
- **Driven with a real CarPlay route** (one city drive): left, right, U-turn, arrived, distance number above 300 m and bar below.
- **Not driven yet:** roundabouts, lanes, exits, forks, slight and sharp turns, side roads.

All photos and details: [CLUSTER-PICTURES.md](CLUSTER-PICTURES.md). Use it for your own project, that is what it is for.

## Real or redrawn?

- **Real:** all arrow symbols. They come from a video of a parked VW Touran 5T (2016) with an analogue cluster and a monochrome centre display. Contrast was raised, text and numbers were cut away.
- **Redrawn to look alike:** road text, numbers, distance bar and lanes. The sample drive is made up.
- **Confirmed later:** bar and lanes at the same time. The cluster draws them cleanly together, seen with 3 and with 6 lanes.

Other clusters may draw fewer symbols or different ones.

## How do I send these to a cluster?

That is a different project: **[mib2-delphi-carplay-cluster](https://github.com/Unzensiert/mib2-delphi-carplay-cluster)** shows CarPlay titles, calls and turn arrows on this cluster.

- [How the cluster is addressed](CLUSTER-PROTOCOL.md)
- [CarPlay data fields and driver traps](https://github.com/Unzensiert/mib2-delphi-carplay-cluster/blob/main/FINDINGS.md)
- [What has been checked in the car](https://github.com/Unzensiert/mib2-delphi-carplay-cluster/blob/main/CHANGELOG.md)

## Do you have a different cluster?

Fork this and add your own symbols and photos. Cover road names and number plates first.

**Not maintained:** I share this as it is. No support, issues are switched off.

## License

[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/), non-commercial use only. Built with Claude. Not affiliated with Volkswagen or Apple; trademarks and the original symbol designs belong to their owners.
