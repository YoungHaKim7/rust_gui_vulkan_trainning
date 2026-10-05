
```bash
cc -O1 -IFFmpeg -IFFmpeg/libavcodec -IFFmpeg/libavformat tools/h264dbg/h264_harness.c FFmpeg/libavformat/libavformat.a FFmpeg/libavcodec/libavcodec.a FFmpeg/libavutil/libavutil.a -framework CoreFoundation -framework VideoToolbox -o /tmp/h264_harness 2>&1 | head -5; /tmp/h264_harness /tmp/h264_b_testsrc2.h264 2>&1 | grep -cE "^BIN")
clang: error: no such file or directory: 'tools/h264dbg/h264_harness.c'
clang: error: no such file or directory: 'FFmpeg/libavformat/libavformat.a'
clang: error: no such file or directory: 'FFmpeg/libavcodec/libavcodec.a'
clang: error: no such file or directory: 'FFmpeg/libavutil/libavutil.a'
```
