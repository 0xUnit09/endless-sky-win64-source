# Endless Sky 0.11.4 (Windows 64-bit): source code collection

Corresponding source code for the Windows 64-bit build of Endless Sky 0.11.4
(`EndlessSky-win64-v0.11.4.zip`, as published by the Endless Sky project,
SHA-256 `d795bf08472089ade412fa3d1167bb6f0ee0cb553025a930328d635de6364ccc`).

- `README-SOURCE.txt` lists what each folder contains and what is not included.
- `SHA256SUMS.txt` has the checksums of the files as collected.
- Each component remains under its own license. See the license files inside
  each package. This repository does not add a license of its own.
- This collection is not affiliated with or endorsed by any of these projects.

## One file is stored in four parts

GitHub does not accept files over 100 MB, so `endless-sky/endless-sky-0.11.4.zip`
(the game source and assets, tag v0.11.4) is stored as four parts in the
`endless-sky` folder. Join them in order to get the original file.

Windows (Command Prompt, inside the `endless-sky` folder):

```
copy /b endless-sky-0.11.4.zip.part1of4 + endless-sky-0.11.4.zip.part2of4 + endless-sky-0.11.4.zip.part3of4 + endless-sky-0.11.4.zip.part4of4 endless-sky-0.11.4.zip
```

Linux or macOS (inside the `endless-sky` folder):

```
cat endless-sky-0.11.4.zip.part1of4 endless-sky-0.11.4.zip.part2of4 endless-sky-0.11.4.zip.part3of4 endless-sky-0.11.4.zip.part4of4 > endless-sky-0.11.4.zip
```

The joined file is 369,171,966 bytes, SHA-256
`6ec377ab2207905ec0bd12d809b745f5ac76c56117f3d2caeb5d4dfc00d46cb3`
(the same value `SHA256SUMS.txt` lists for `./endless-sky/endless-sky-0.11.4.zip`).
The game source is also available from the project at
https://github.com/endless-sky/endless-sky/archive/refs/tags/v0.11.4.zip
