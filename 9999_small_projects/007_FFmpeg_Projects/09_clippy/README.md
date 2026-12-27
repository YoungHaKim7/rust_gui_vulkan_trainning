 Key Fixes

  • Real precedence & correctness fixes:
      • src/format/id3.rs: Fixed operator precedence in id3v2_tag_len so + 10 applies after bitwise OR of all four
      syncsafe bytes (previously + 10 bound tighter than |).
      • src/format/nut.rs: Parenthesized bitwise/multiplication flag expressions and removed stray empty line after
      doc comment.
      • src/codec/video/h264/decoder.rs, src/codec/video/h264.rs, src/codec/video/h264/deblock.rs,
      src/codec/video/h264/vlc.rs: Exported pub use decoder::H264Decoder, simplified
      int_plus_one/if_same_then_else/manual_clamp/manual_memcpy, renamed dbgN → dbg_n, and cleaned redundant
      bindings.
  • New/updated SIMD, FLAC, and manifest cleanup:
      • Cargo.toml: Removed unused vulkano-shaders dependency (replaced by vulkano::shader!).
      • src/util/cpu.rs, src/codec/video/h264/dsp_simd.rs, src/codec/audio/flac.rs, src/format/flac.rs: Fixed
      collapsible ifs, as_chunks/as_chunks_mut on x86_64 SIMD, .is_multiple_of(), c_ulong gating, and needless
      returns/range loops.
  • Repo-wide style & C-verbatim table annotations:
      • Applied 189 safe Clippy fixes across src/ and tests/ (as_chunks, div_ceil, field_reassign_with_default,
      doc_lazy_continuation, unused_variables/unused_assignments/unused_parens, useless_vec, unnecessary_unwrap).
      • Scoped #![allow(...)] narrowly to C-transcribed FFmpeg table/port modules (e.g. src/codec/audio/mp3.rs,
      src/codec/audio/aac.rs, src/swresample/rematrix.rs, src/swresample/resample.rs) so bit-exact C float
      constants and coordinate idioms stay untouched.


  Verification

  • cargo clippy --all-features --all-targets -- -D warnings: 0 warnings, 0 errors (macOS ARM64).
  • cargo clippy --lib --target x86_64-unknown-linux-musl -- -D warnings & aarch64-unknown-linux-musl: 0 errors.
  • cargo test: 593 passed, 0 failed, plus 15/15 H.264 fixtures bit-exact.
