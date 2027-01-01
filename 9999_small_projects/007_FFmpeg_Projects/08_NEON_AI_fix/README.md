# 270101

Completed the image-codec, `image2`, GIF, PNG, and MJPEG/JPEG milestone batch against FFmpeg 9.1, with full CLI integration, C-ABI exports, documentation, and verification (**643 passed, 0 failed**, `cargo clippy --offline --all-targets -- -D warnings` clean, `cargo fmt` clean).

### Summary of Changes

1. **Pixel Formats & `Frame` Geometry (`libavutil`)**
   - Added 47 pixel formats (`pal8`, `rgb8`/`bgr8`, `monob`/`monow`, `ya8`/`ya16*`, `gray16*`, `rgb48*`/`rgba64*`, `rgb555`/`565`, `bgr555`/`565`, `rgb0`/`bgr0`/`0rgb`/`0bgr`, `yuvj*`, `grayf32*`/`gbrpf32*`, etc.) in [pixfmt.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/util/pixfmt.rs) and literal `pixdesc.c` descriptors + fixed `PixFmtFlags` bit values in [pixdesc.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/util/pixdesc.rs) (generated via [extract_pixdesc.py](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/tools/extract_pixdesc.py)).
   - Added bitstream-packed linesizes, 1024-byte `PAL8` palette plane sizing/copying, `set_systematic_pal2`, and `Frame::palette()` / `Frame::palette_mut()` in [imgutils.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/util/imgutils.rs) and [frame.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/util/frame.rs).

2. **`image2`, Pipe Demuxers, `mjpeg`, & GIF Containers (`libavformat`)**
   - Ported `image2` demuxer/muxer (`AVFMT_NOFILE`), `image2pipe`, 15 `*_pipe` demuxers + `mjpeg` raw demuxer, 17 literal probe functions, and `av_get_frame_filename`/`av_get_frame_filename2`/`av_filename_number_test` in [image2.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/format/image2.rs), wired into [demux.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/format/demux.rs), [mux.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/format/mux.rs), and [format/mod.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/format/mod.rs).
   - Ported animated GIF demuxer & muxer (GCE delay patching, `NETSCAPE2.0` loop extension, trailer) in [format/gif.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/format/gif.rs).

3. **Image Codecs, Parsers, FFI, & SIMD (`libavcodec`)**
   - **Simple image codecs** in [image/mod.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/codec/video/image/mod.rs): [pnm.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/codec/video/image/pnm.rs) (`pbm`/`pgm`/`pgmyuv`/`ppm`/`pam`/`pfm`), [bmp.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/codec/video/image/bmp.rs) (incl. bitfields, RLE4/RLE8), [targa.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/codec/video/image/targa.rs), [qoi.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/codec/video/image/qoi.rs), [sgi.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/codec/video/image/sgi.rs), [pcx.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/codec/video/image/pcx.rs), [sunrast.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/codec/video/image/sunrast.rs) (dec + enc), plus [xwd.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/codec/video/image/xwd.rs) and [xpm.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/codec/video/image/xpm.rs) (dec).
   - **GIF + LZW**: [lzw.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/codec/video/image/lzw.rs) (GIF & TIFF LZW dec/enc) and [image/gif.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/codec/video/image/gif.rs) (`GifDecoder`, `GifEncoder`, `split_gif_frames`).
   - **PNG + runtime `zlib` FFI + SIMD**: [zlib_ffi.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/codec/video/image/zlib_ffi.rs) (`dlopen`/`dlsym` loader for `libz`) and [png.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/codec/video/image/png.rs) (`PngDecoder`, `PngEncoder`, `split_png_frames`, Adam7 interlacing, all 10 formats & 6 predictors, dual-arch NEON/SSE2 `PngDsp`).
   - **MJPEG/JPEG + SIMD + parser**: [mjpeg.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/codec/video/image/mjpeg.rs) (`SOF0`/`SOF1` sequential, `SOF2` progressive DC/AC/refinement, `SOF3` lossless RCT/YUV, restart intervals, `APP0`/`APP14`/`COM`, `split_mjpeg_frames`, bit-exact NEON/SSE2 `simple_idct_put` from [mpeg2.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/codec/video/mpeg2.rs) + NEON/SSE2 `0xFF` scan & 2× upsampling).

4. **CLI, `swscale`, C-ABI, & Docs**
   - Wired `-c:v` decoder/encoder dispatch, `image2` CLI flags, encoder pixel-format negotiation, and CPU image pixel-format conversion in [cli.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/fftools/cli.rs), [transcode.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/fftools/transcode.rs), and [swscale/mod.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/swscale/mod.rs).
   - Exported `ffrs_av_get_bits_per_pixel`, `ffrs_av_image_get_buffer_size`, `ffrs_av_get_frame_filename2`, `ffrs_av_filename_number_test`, `ffrs_zlib_version`, `ffrs_png_add_bytes_l2`, `ffrs_png_add_paeth_prediction`, `ffrs_image_decode`, and `ffrs_image_encode` in [ffi/mod.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/ffi/mod.rs) and [ffmpeg_rs.h](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/include/ffmpeg_rs.h), verified by Rust and C11 (`cc -std=c11 -Wall -Wextra -Werror`) in [ffi_c_abi.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/tests/ffi_c_abi.rs).
   - Updated [README.md](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/README.md), [lib.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/lib.rs), [codec/mod.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/codec/mod.rs), and [format/mod.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/format/mod.rs).

### Verification

- `cargo fmt && cargo clippy --offline --all-targets -- -D warnings` — exit 0, 0 warnings.
- `cargo build --offline --lib && cargo test --offline` — **643 passed, 0 failed**:
  - `src/lib.rs` unit tests: 508 passed
  - [image_codecs.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/tests/image_codecs.rs): 13 passed (bit-exact vs system `ffmpeg` 9.1 across all 12 image codecs, parsers, animated GIF, Adam7 PNG, progressive/lossless/DRI/RGB MJPEG, and CLI pipelines)
  - [ffi_c_abi.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/tests/ffi_c_abi.rs): 6 passed (including C11 compile/link/exec against `libffmpeg_rs.dylib`)
  - [golden.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/tests/golden.rs): 31 passed; [util.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/tests/util.rs): 59 passed; remaining suites: 26 passed.

# 2
Completed the VP8, VP9, AV1, IVF, Matroska/WebM multi-stream container, codec parsers, CLI `-map`, and C-ABI milestone batch against FFmpeg 9.1 (**665 passed, 0 failed**, `cargo clippy --offline --all-targets -- -D warnings` clean, `cargo fmt` clean).

### Summary of Changes

1. **VP8 Video Decoder & Shared VPX Range Coder (`libavcodec`)**
   - Ported the bit-exact VP8/VP9 boolean arithmetic coder (`vpx_rac.h`) in [vpx_rac.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/codec/video/vpx_rac.rs).
   - Ported `vp8.c`, `vp8data.{h,c}`, `vp8dsp.c`, and VP8 `h264pred` in [vp8.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/codec/video/vp8.rs), [vp8/dsp.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/codec/video/vp8/dsp.rs), and [vp8/tables.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/codec/video/vp8/tables.rs) (extracted via [extract_vp8_tables.py](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/tools/extract_vp8_tables.py)) with dual-arch AArch64 NEON & x86_64 SSE2 SIMD kernels (IDCT, 6-tap/4-tap epel & bilinear MC, normal/simple loop filters), profiles 0–3, multi-partition decoding, segmentation, `lf_delta`, and invisible altref/golden frames.

2. **VP9 Video Decoder & `vp9_superframe_split` BSF (`libavcodec`)**
   - Ported `vp9_superframe_split.c` in [vp9_superframe_split.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/codec/bsf/vp9_superframe_split.rs) and registered it in [bsf/mod.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/codec/bsf/mod.rs).
   - Ported `vp9*.c`, `vp9prob.c`, `vp9data.c`, and `vp9dsp_template.c` in [vp9.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/codec/video/vp9.rs), [vp9/prob.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/codec/video/vp9/prob.rs), [vp9/dsp.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/codec/video/vp9/dsp.rs), and [vp9/tables.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/codec/video/vp9/tables.rs) (extracted via [extract_vp9_tables.py](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/tools/extract_vp9_tables.py)): profiles 0–3 (8-bit & 10-bit 4:2:0/4:2:2/4:4:4 + GBRP), automatic superframe splitting, `show_existing_frame`, lossless IWHT, multi-tile, scaled refs, compound prediction, loop filter, backward prob adaptation, and NEON/SSE2 8-tap subpel MC SIMD.

3. **AV1 Decoder (`cbs_av1` Pure-Rust OBU Parser + Runtime `libdav1d` FFI)**
   - Ported `av1.h`, `av1_parse.{h,c}`, `cbs_av1.{h,c}`, `cbs_av1_syntax_template.c`, and `av1dec.c` global-motion/ref tracking in [av1/obu.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/codec/video/av1/obu.rs).
   - Ported `libdav1d.c` via runtime `dlopen`/`dlsym` FFI against `libdav1d` API v7 (with compile-time `size_of`/`offset_of!` ABI checks) in [av1/dav1d_ffi.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/codec/video/av1/dav1d_ffi.rs) and unified both in [av1.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/codec/video/av1.rs).

4. **Containers (`IVF`, Multi-Stream `Matroska/WebM`), Parsers, & CLI `-map`**
   - Ported On2 IVF demuxer & muxer in [ivf.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/format/ivf.rs) and fixed `BufWriter::seek` in [io.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/format/io.rs).
   - Extended `Demuxer` (`read_header_streams`) and `InputFormatContext` for multi-stream containers in [demux.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/format/demux.rs) and [format/mod.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/format/mod.rs), and ported the Matroska/WebM demuxer (EBML probe, streaming Clusters, `SimpleBlock`/`BlockGroup`, Xiph/Fixed/EBML lacing, `HeaderStrip` & `Zlib` content decoding, `avcC`→Annex-B, `av1C`, `A_AAC`→ADTS, `A_FLAC` `STREAMINFO`) in [matroska.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/format/matroska.rs).
   - Ported `vp8`, `vp9`, `av1`, `h264`, `aac`/`ac3`, and `mpegaudio` elementary-stream parsers in [parser.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/codec/parser.rs).
   - Wired VP8/VP9/AV1 decoding, `-map` stream selection (plus automatic audio/video default selection), and multi-stream dumping in [cli.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/fftools/cli.rs), [transcode.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/fftools/transcode.rs), and [dump.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/fftools/dump.rs).

5. **C-ABI Exports, Header, & Documentation**
   - Exported `FfrsVideoDecoder` (`ffrs_video_decoder_alloc`/`send_packet`/`receive_frame`/`free`), `ffrs_dav1d_version`, `ffrs_vp9_split_superframe`, `ffrs_parser_probe_packet`, `ffrs_ivf_probe`, and `ffrs_matroska_probe` in [ffi/mod.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/ffi/mod.rs) and [ffmpeg_rs.h](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/include/ffmpeg_rs.h), verified by Rust and C11 (`cc -std=c11 -Wall -Wextra -Werror`) against `libffmpeg_rs.dylib` in [ffi_c_abi.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/tests/ffi_c_abi.rs).
   - Updated [README.md](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/README.md), [lib.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/lib.rs), [codec/mod.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/codec/mod.rs), and [format/mod.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/format/mod.rs).

### Verification

- `cargo fmt && cargo clippy --offline --all-targets -- -D warnings` — exit 0, 0 warnings.
- `cargo build --offline --lib && cargo test --offline` — **665 passed, 0 failed**:
  - `src/lib.rs` unit tests: 523 passed
  - [vp8_vp9_av1.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/tests/vp8_vp9_av1.rs): 6 passed (0-diff bit-exact vs system `ffmpeg` 9.1 across VP8 profiles 0/1/3, VP9 profiles 0–3 8/10-bit + 2-pass altref superframes + `vp9_superframe_split` BSF + lossless, AV1 8/10-bit + multi-tile, and multi-stream Matroska/WebM with `-map`)
  - [ffi_c_abi.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/tests/ffi_c_abi.rs): 7 passed (including C11 compile/link/exec against `libffmpeg_rs.dylib`)
  - [golden.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/tests/golden.rs): 31 passed; [image_codecs.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/tests/image_codecs.rs): 13 passed; [util.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/tests/util.rs): 59 passed; remaining suites: 26 passed.

<hr />

Completed the macOS ARM64 & x86_64 cross-platform port, finished the in-progress H.264 Main Profile B-slice decoder, added dual-arch SIMD (`aarch64` NEON + `x86_64` SSE/SSE2/SSE4.1/AVX/AVX2/FMA3) and multi-threaded parallelism, implemented lossless FLAC decoding with SIMD LPC/decorrelation, and exposed a C-ABI/FFI layer matching `./FFmpeg`.

### Summary of Changes

1. **macOS ARM64 & x86_64 Platform / Vulkan Support**
   - [src/gpu.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/gpu.rs): Enabled `VK_KHR_portability_subset` when advertised by the physical device (required by macOS MoltenVK) and fixed format feature checks (`contains` instead of `intersects`).
   - [src/shaders/scale_cs.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/shaders/scale_cs.rs): Migrated from deprecated `vulkano_shaders::shader!` to `vulkano::shader!`.
   - [Cargo.toml](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/Cargo.toml): Added `crate-type = ["rlib", "cdylib", "staticlib"]` so C/native hosts can link `libffmpeg_rs`.

2. **Completed H.264 Phase C (B-Slices, Direct Mode, Weighted Prediction — 15/15 Bit-Exact)**
   - [src/codec/video/h264/decoder.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/codec/video/h264/decoder.rs) & [src/codec/video/h264.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/codec/video/h264.rs):
     - Switched `ref_cache` to raw `ref_idx` space (matching FFmpeg's `sl->ref_cache`) so `x264 --weightp` duplicate references in `RefPicList0` don't collide during CABAC context derivation or weight indexing, while keeping picture IDs in `pic.ref_pic` for cross-slice deblocking.
     - Fixed B-slice CABAC `mb_type` context (`+1/+1` instead of `+1/+2`), B-skip `mvd_cache` zeroing, `B_8x8` list-outer MVD loop ordering and `direct_cache` / `PART_NOT_AVAILABLE` seeding, uni-directional L1 MC & explicit-only uni-directional weighting, inverted `col_mv` selection in spatial direct, DPB `refs_window` tracking, per-picture `poc_lsb`/`mmco_ops` snapshotting before `finish_picture()`, SPS VUI parsing (`num_reorder_frames`), and x264 SEI build parsing.
   - All **15/15** CAVLC + CABAC + multi-slice + B-pyramid + spatial/temporal direct + weighted-prediction fixtures decode with `max pixel diff = 0` against system `ffmpeg`.

3. **OS FFI, Runtime CPU Detection, 64B-Aligned Memory & Float DSP SIMD (`libavutil`)**
   - [src/util/cpu.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/util/cpu.rs): Ported `libavutil/cpu.{h,c}` + `time.c` with `AV_CPU_FLAG_*` bitmasks, OS FFI (`sysctlbyname` + `mach_absolute_time` on macOS; `getauxval(AT_HWCAP/2)` + `clock_gettime` + `sysconf` on Linux), and runtime NEON / SSE / AVX2 / FMA3 detection.
   - [src/util/mem.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/util/mem.rs): 64-byte SIMD-aligned `av_malloc`/`av_mallocz`/`av_realloc`/`av_free`/`av_freep` and safe `AlignedBuf<T>`.
   - [src/util/float_dsp.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/util/float_dsp.rs): Ported `AVFloatDSPContext` (`vector_fmul`, `vector_dmul`, `vector_fmac_scalar`, `vector_fmul_scalar`, `vector_fmul_add`, `vector_fmul_reverse`, `vector_fmul_window`, `butterflies_float`, `scalarproduct_{float,double}`) with `unsafe` NEON and SSE/SSE2/AVX/FMA3 intrinsics.

4. **Dual-Arch SIMD & Multi-Threaded Parallelism in `swscale`, `swresample`, and H.264 DSP**
   - [src/swscale/simd.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/swscale/simd.rs) & [src/swscale/filter.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/swscale/filter.rs): Bit-exact NEON & SSE2/SSE4.1/AVX2 `h_scale8_to15` and `yuv2plane_x_8`, plus `std::thread::scope` row-band parallelism across `av_cpu_count()` threads.
   - [src/swresample/simd.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/swresample/simd.rs) & [src/swresample/resample.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/swresample/resample.rs): Bit-exact NEON & SSE2/AVX2/FMA3 polyphase FIR dot products (`S16P`, `FLTP`), `s16 <-> f32` conversion, `mix_2_to_1_f32`, and parallel multi-channel resampling.
   - [src/codec/video/h264/dsp_simd.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/codec/video/h264/dsp_simd.rs): Bit-exact NEON & SSE2/SSE4.1 `idct_add`, `idct_dc_add`, `avg_pixels_16` (`vrhaddq_u8`/`_mm_avg_epu8`), `weight_pixels_16`, and `biweight_pixels_16`, wired directly into `H264Decoder`.

5. **FLAC Lossless Audio Decoder & Demuxer with SIMD LPC**
   - [src/codec/audio/flac.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/codec/audio/flac.rs), [src/format/flac.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/format/flac.rs), [src/codec/params.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/codec/params.rs), [src/format/demux.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/format/demux.rs), [src/fftools/transcode.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/fftools/transcode.rs): Full FLAC decoder (Constant/Verbatim/Fixed/LPC subframes, Rice/Rice2, wasted bits, 8–24 bit depths, CRC-8/CRC-16 framing) with NEON & SSE2/SSE4.1 LPC synthesis and Left-Side/Right-Side/Mid-Side stereo decorrelation.
   - [tests/golden.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/tests/golden.rs): Added `golden_flac_to_wav_bit_exact` verifying mono 16-bit, stereo 16-bit, and stereo 24-bit FLAC→WAV byte-exact against system `ffmpeg`.

6. **FFmpeg C-ABI & FFI Interface**
   - [src/ffi/mod.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/src/ffi/mod.rs), [include/ffmpeg_rs.h](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/include/ffmpeg_rs.h), [tests/ffi_c_abi.rs](file:///Users/gy/my_projects/Rust_lang/9999/ffmpeg_rs/tests/ffi_c_abi.rs): `#[repr(C)]` `AVRational` + `#[unsafe(no_mangle)] extern "C"` exports for `libavutil` (CPU, aligned memory, math, `float_dsp` SIMD), `libswscale`, and `libswresample`.

### Verification
- `cargo test --offline` on `aarch64-apple-darwin`: **593 passed, 0 failed** (including all 21 golden tests, 486 unit tests, and 3 C-ABI/FFI tests).
- `golden_engine_consistency_cpu_vs_vulkan` on macOS MoltenVK: **12/12 modes passed** (`max byte diff ≤ 1`).
- H.264 fixtures (`tools/h264dbg/gen_fixtures.sh`): **15/15 bit-exact** (`max pixel diff = 0`) with NEON SIMD active.
- Real C harness compiled against `include/ffmpeg_rs.h` + `FFmpeg/libavutil/rational.h` and linked to `target/debug/libffmpeg_rs.dylib`: verified `sizeof`/`offsetof` ABI equivalence and executed `ffrs_av_get_cpu_flags` (`0xa2360` on 16-core Apple Silicon), 64B-aligned `ffrs_av_mallocz`, and NEON `ffrs_vector_fmul`/`ffrs_scalarproduct_float`.
- Cross-compilation checks:
  - `cargo check --lib --target x86_64-unknown-linux-musl`: **0 errors** (all x86_64 SSE2/SSE4.1/AVX/AVX2/FMA3 + Linux FFI code compiled cleanly).
  - `cargo check --lib --target aarch64-unknown-linux-musl`: **0 errors** (Linux ARM64 NEON + `getauxval` FFI compiled cleanly).
