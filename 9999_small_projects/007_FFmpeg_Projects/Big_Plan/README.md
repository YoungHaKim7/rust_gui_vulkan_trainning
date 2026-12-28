# 261228 fix(gemini NEON)

```
Upgrade DSD and G.728 SIMD kernels
Add CLI codec copy and sample-accurate trim
Expand C-ABI for side data and BSF graph
Add C11 FFI link test and audio trim golden
Update docs, fmt, cross-target clippy, and test
```



<hr />


```bash
✔︎ Bottle Manifest dav1d (1.5.4)                                                                                                                            Downloaded   17.4KB/ 17.4KB
✔︎ Bottle Manifest lame (4.0)                                                                                                                               Downloaded   26.4KB/ 26.4KB
✔︎ Bottle Manifest opus (1.6.1)                                                                                                                             Downloaded    9.6KB/  9.6KB
✔︎ Bottle Manifest libvpx (1.17.0)                                                                                                                          Downloaded   17.5KB/ 17.5KB
✔︎ Bottle Manifest libvmaf (3.2.1)                                                                                                                          Downloaded   14.1KB/ 14.1KB
✔︎ Bottle Manifest svt-av1 (4.2.0)                                                                                                                          Downloaded   17.5KB/ 17.5KB
✔︎ Bottle Manifest x264 (r3222)                                                                                                                             Downloaded   12.2KB/ 12.2KB
✔︎ Bottle Manifest x265 (4.3)                                                                                                                               Downloaded   18.7KB/ 18.7KB
✔︎ Bottle Manifest sdl3 (3.4.16)                                                                                                                            Downloaded  111.1KB/111.1KB
✔︎ Bottle Manifest mpg123 (1.33.7)                                                                                                                          Downloaded   18.4KB/ 18.4KB
✔︎ Bottle dav1d (1.5.4)                                                                                                                                     Downloaded  391.0KB/391.0KB
✔︎ Bottle opus (1.6.1)                                                                                                                                      Downloaded  494.3KB/494.3KB
✔︎ Bottle lame (4.0)                                                                                                                                        Downloaded  662.3KB/662.3KB
✔︎ Bottle sdl2-compat (2.32.72)                                                                                                                             Downloaded  638.1KB/638.1KB
✔︎ Bottle mpg123 (1.33.7)                                                                                                                                   Downloaded  648.9KB/648.9KB
✔︎ Bottle Manifest sdl2-compat (2.32.72)                                                                                                                    Downloaded  118.5KB/118.5KB
✔︎ Bottle libvmaf (3.2.1)                                                                                                                                   Downloaded    1.3MB/  1.3MB
✔︎ Bottle svt-av1 (4.2.0)                                                                                                                                   Downloaded    1.4MB/  1.4MB
✔︎ Bottle sdl3 (3.4.16)                                                                                                                                     Downloaded    1.6MB/  1.6MB
✔︎ Bottle libvpx (1.17.0)                                                                                                                                   Downloaded    1.9MB/  1.9MB
✔︎ Bottle x264 (r3222)                                                                                                                                      Downloaded    2.0MB/  2.0MB
✔︎ Bottle x265 (4.3)                                                                                                                                        Downloaded    5.3MB/  5.3MB
✔︎ Bottle ffmpeg (9.0.1_1)                                                                                                                                  Downloaded   21.4MB/ 21.4MB
==> Installing dependencies for ffmpeg: dav1d, mpg123, lame, libvmaf, libvpx, opus, sdl3, sdl2-compat, svt-av1, x264 and x265
==> Installing ffmpeg dependency: dav1d
==> Pouring dav1d--1.5.4.arm64_golden_gate.bottle.tar.gz
🍺  /opt/homebrew/Cellar/dav1d/1.5.4: 16 files, 976.4KB
==> Installing ffmpeg dependency: mpg123
==> Pouring mpg123--1.33.7.arm64_golden_gate.bottle.tar.gz
🍺  /opt/homebrew/Cellar/mpg123/1.33.7: 34 files, 1.9MB
==> Installing ffmpeg dependency: lame
==> Pouring lame--4.0.arm64_golden_gate.bottle.tar.gz
🍺  /opt/homebrew/Cellar/lame/4.0: 29 files, 1.9MB
==> Installing ffmpeg dependency: libvmaf
==> Pouring libvmaf--3.2.1.arm64_golden_gate.bottle.tar.gz
🍺  /opt/homebrew/Cellar/libvmaf/3.2.1: 243 files, 8.2MB
==> Installing ffmpeg dependency: libvpx
==> Pouring libvpx--1.17.0.arm64_golden_gate.bottle.tar.gz
🍺  /opt/homebrew/Cellar/libvpx/1.17.0: 22 files, 4.4MB
==> Installing ffmpeg dependency: opus
==> Pouring opus--1.6.1.arm64_golden_gate.bottle.tar.gz
🍺  /opt/homebrew/Cellar/opus/1.6.1: 16 files, 1MB
==> Installing ffmpeg dependency: sdl3
==> Pouring sdl3--3.4.16.arm64_golden_gate.bottle.tar.gz
🍺  /opt/homebrew/Cellar/sdl3/3.4.16: 103 files, 6.3MB
==> Installing ffmpeg dependency: sdl2-compat
==> Pouring sdl2-compat--2.32.72.arm64_golden_gate.bottle.tar.gz
🍺  /opt/homebrew/Cellar/sdl2-compat/2.32.72: 117 files, 3.3MB
==> Installing ffmpeg dependency: svt-av1
==> Pouring svt-av1--4.2.0.arm64_golden_gate.bottle.tar.gz
🍺  /opt/homebrew/Cellar/svt-av1/4.2.0: 23 files, 3.3MB
==> Installing ffmpeg dependency: x264
==> Pouring x264--r3222.arm64_golden_gate.bottle.tar.gz
🍺  /opt/homebrew/Cellar/x264/r3222: 12 files, 4.4MB
==> Installing ffmpeg dependency: x265
==> Pouring x265--4.3.arm64_golden_gate.bottle.tar.gz
🍺  /opt/homebrew/Cellar/x265/4.3: 12 files, 17.3MB
==> Installing ffmpeg
==> Pouring ffmpeg--9.0.1_1.arm64_golden_gate.bottle.tar.gz
🍺  /opt/homebrew/Cellar/ffmpeg/9.0.1_1: 290 files, 53.8MB
```
