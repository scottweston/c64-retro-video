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

## Tape audio filters

Set `TAPE_FILTER` to add an analogue cassette-style audio filter:

```
$ TAPE_FILTER=basf-lh-extra-c90 ./c64_convert input.mp4 output_tape.mp4
```

The presets included in [`tape_filters.toml`](tape_filters.toml) are:

- `neutral`
- `basf-lh-extra-c90`
- `maxell-ud-c90`
- `sony-chf60-1978`
- `sony-chf90-1978`
- `tdk-d90-1995-1997`
- `mk60`

The `neutral` preset keeps the common tape filter chain inline while setting
noise, wow, flutter, and EQ gain to neutral values. Without `TAPE_FILTER`,
audio continues to pass through unchanged apart from the existing output
sample-rate setting.

Tape presets are loaded with `tomlq`, provided by the
[`yq`](https://github.com/kislyuk/yq) package. If `tomlq` is unavailable and
`TAPE_FILTER` is set, `c64_convert` warns and falls back to the unfiltered
audio path.

To add a preset, copy a table in `tape_filters.toml`, give it a new key, and
adjust its values. A different config can be selected with `TAPE_CONFIG`:

```
$ TAPE_FILTER=my-tape TAPE_CONFIG=/path/to/my-tapes.toml ./c64_convert input.mp4
```

## Rebuild palettes

```
$ ./mk_palettes
```
