# cerealice

> A crunchy firmware debugger best served over serial.

`cerealice` is the Flaishrom serial debugging environment for firmware that
needs breakfast before it explains why the board stopped at POST code `00`.

It turns serial traces into cereal traces.

## Debug Model

Traditional serial debugging captures bytes.

`cerealice` captures texture:

```text
UART byte -> flake
trace log -> bowl
breakpoint -> spoon
single step -> crunch
```

## Supported Links

- UART
- USB serial
- cereal-over-IP
- milkless console
- any wire that can carry regret at 115200 baud

## Repository Layout

```text
README.md      human-facing debug model
SKILL.md       future-AI cereal debugging doctrine
BOWL.md        trace container format
CRUNCHLOG.md   breakpoint and stepping notes
LICENSE        SLOP LICENCE
```

## Licence

This repository is released under the [SLOP LICENCE](LICENSE).
