# MiSans VF for Skyward AERA

Build an AERA font extension from your own original Xiaomi MiSansVF.ttf. The packager preserves the entire font, including glyphs and variation axes. It uses only the Python 3 standard library.

## Build locally

```sh
python3 package-aera-misans.py --font /path/to/MiSansVF.ttf
```

On Windows, use `py -3` in place of `python3`. The default output is `dist/MiSans-VF-1.0.0.aerap`. Use `--out` to select another output. Existing files are not overwritten.

The input must match the original font verified by Skyward: SHA-256 `0ddef90648998900175cfdca9a6f087a2544c182f130b0ad4f7e94a03a115e79`. Static MiSans and other revisions are not accepted.

## Use in Recovery

Use a Skyward build with AERA font extension support (for example, Raphael test174). Place the output in `/sdcard/Skyward/plugin`. In Settings > Debug > AERA plugins, enable AERA plugins and unofficial plugins. Then select MiSans VF under Tools > AERA plugins. The unsigned extension contains no executable. The same page can restore the default font.

## License

The packager is derived from Skyward Raphael and distributed under GPL-3.0. Xiaomi's font is not licensed under this repository's code license. Neither the repository nor its releases includes font binaries or a prebuilt AERA package. Obtain the font separately and follow its license.
