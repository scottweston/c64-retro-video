# C64 RETRO VIDEO

A quick and simple method to retro-ify a video. Uses palettes derived from
Commodore 64 default colours. c64-pepto is more true to life on what you
see on a CRT, c64-vice is a more punchy vibrant version you might see on a
modern LCD monitor.

## Example

```
$ ./c64_convert input.mp4
```

Options are passed via environment variables, e.g.:

```
$ PALETTE=palettes/c64-vice.png AR=8000 WIDTH=640 FPS=12 LENS_K1=-0.375 LENS_K2=0.325 RED_SHIFT_Y=3 BLUE_SHIFT_Y=-3 ./c64_convert input.mp4 output_c64_aberrated.mp4
```

Crop framing can be shifted vertically with `CROP_Y_SHIFT`, from `-100` to
`100`. `0` is a centre crop, `100` aligns the crop with the top of the video,
and `-100` aligns it with the bottom:

```
$ CROP_Y_SHIFT=50 ./c64_convert input.mp4 output_c64_top_biased.mp4
```

## Rebuild palettes

```
$ ./mk_palettes
```
