# Troubleshooting

> This page mirrors the [AFARCO documentation](https://afarco.com/docs). The website has the latest version: [afarco.com/docs/first-job/troubleshooting](https://afarco.com/docs/first-job/troubleshooting)

| Problem | Likely cause | Fix |
|---|---|---|
| Fiducials not found | Tape or dirt over a fiducial, or the fiducial is disabled | Uncover and clean the fiducials; enable placements 1–4 ([B4](https://afarco.com/docs/first-job/create-job#b4)) |
| Camera does not land on the pads | Wrong board origin or board rotated on the bed | Check orientation ([A3](https://afarco.com/docs/first-job/prepare-hardware#a3)), capture the origin again ([C3](https://afarco.com/docs/first-job/locate-board#c3)), repeat the fiducial check |
| Nozzle misses the part | Feeder pick Z too high or pick X/Y off | Teach the pick location again ([E3](https://afarco.com/docs/first-job/af-feeders#e3)) |
| Nozzle pushes into the tape | Pick Z too low | Teach the pick Z again with 0.1 mm steps |
| Error about safe Z when picking | Part height is 0.000 | Set the part height ([D1](https://afarco.com/docs/first-job/parts-and-nozzle#d1)) |
| "No compatible nozzle tip" | Package has no tip ticked | Tick 1-N1-065 for the package ([D2](https://afarco.com/docs/first-job/parts-and-nozzle#d2)) |
| Feeder does not advance | Feeder disabled or wrong slot number | Enable the feeder; actuator value = slot number ([E1](https://afarco.com/docs/first-job/af-feeders#e1), [E2](https://afarco.com/docs/first-job/af-feeders#e2)) |
| Part moves after placement | Board Z too high or tape uneven | Measure Z again ([C2](https://afarco.com/docs/first-job/locate-board#c2)); re-apply the tape flat |
| Placements drift after a pause | Motors lost position | Home before every job |
