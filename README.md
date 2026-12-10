# WebODM timing data

How long every step of a WebODM / ODX run takes, measured on completed runs. The **Timing Data** plugin of
[HikeAndMap/WebODM](https://github.com/HikeAndMap/WebODM) sends one file per completed run to `runs/` and fetches this
repository once a day to estimate the time left of running tasks.

## A record (`runs/<date>_<id>.json`, schema 1)

Only numbers - no task or project names, places, coordinates, photo names or paths.

| Part | What it holds |
|---|---|
| `run` | a short id that cannot be traced back to the task |
| `finished` | the date the run ended |
| `software` | engine and version, the [PATCHn] seen in the console, the node, the WebODM version |
| `hardware` | processors and memory (MB) of the node |
| `dataset` | photos, megapixels, area (ha), area of the hull round the photo positions (ha) |
| `options` | the run's options (numbers, true/false and short words only) |
| `times` | total seconds, restarted or not, seconds paused and frozen (left out of the steps), seconds the machine was shared with another run |
| `stages` | seconds per ODX stage that ran |
| `steps` | seconds per step: dataset, features, matching, tracks, reconstruct, undistort, depthmaps, densefilter, filterpoints, meshing, texturing_start, vehicles, wires, texturing, georeferencing, entwine, dem, orthophoto, report, postprocess |

Only completed runs are sent; cancelled and failed ones never are.
