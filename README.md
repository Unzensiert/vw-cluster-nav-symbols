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

File names are `element-direction.png`, for example `13-64.png` for a left turn. Side roads follow after `-n`.

## Real or redrawn?

- **Real:** all arrow symbols. They come from a video of a parked VW Touran 5T (2016) with an analogue cluster and a monochrome centre display. Contrast was raised, text and numbers were cut away.
- **Redrawn to look alike:** road text, numbers, distance bar and lanes. The sample drive is made up.
- **Not confirmed:** bar and lanes at the same time. We only filmed them separately.

Other clusters may draw fewer symbols or different ones.

## How do I send these to a cluster?

That is a different project: **[mib2-delphi-carplay-cluster](https://github.com/Unzensiert/mib2-delphi-carplay-cluster)** shows CarPlay titles, calls and turn arrows on this cluster.

- [Original stills of all test pictures](https://github.com/Unzensiert/mib2-delphi-carplay-cluster/blob/main/CLUSTER-PICTURES.md)
- [Protocol, codes and CarPlay data](https://github.com/Unzensiert/mib2-delphi-carplay-cluster/blob/main/FINDINGS.md)

## Do you have a different cluster?

Please open an issue with your car, cluster type and photos. Cover road names and number plates first.

## License

[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/), non-commercial use only. Built with Claude. Not affiliated with Volkswagen or Apple; trademarks and the original symbol designs belong to their owners.
