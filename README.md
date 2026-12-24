# Happy Christmas - a Commodore 64 snow globe

A Christmas card for the C64 (PAL): snow falls over the whole screen, borders included, while the SID plays Silent Night and a scroller tells the Nativity story (Luke 2:7-14, King James Version).

![Gemini version](preview-gemini.png)
![Drawn version](preview.png)

## Download

- `snowglobe-gemini.prg` - picture made with Gemini, converted with Convertron3000
- `snowglobe.prg` - picture drawn by code
- `snowglobe.d64` - disk image with both

## Run

In the VICE emulator: `x64sc -autostartprgmode 1 -autostart snowglobe-gemini.prg`

From the disk: `LOAD"GEMINI GLOBE",8,1` or `LOAD"SNOWGLOBE",8,1`, then `RUN`.

A PAL machine is needed. Tested in VICE, not yet on a real C64.

## Credits

Code and music arrangement written with Claude. Silent Night: Franz Xaver Gruber, 1818.
