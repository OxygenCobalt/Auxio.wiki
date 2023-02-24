This page provides the current state of audio format support in Auxio.

| Format | Playable | ReplayGain | Notes |
|--------|---------- |--------------------|-------|
| AIFF | No | No | [More](https://github.com/OxygenCobalt/Auxio/issues/361) |
| AAC | In container or standalone | In container or `TXXX:replaygain_*_gain` | Seeking is approximate ([More](https://exoplayer.dev/supported-formats.html)) |
| ALAC | Yes | In container | Coming Soon! |
| APE | No | No | [More](https://github.com/OxygenCobalt/Auxio/issues/361)  |
| ASF/WMA | No | No | [More](https://github.com/OxygenCobalt/Auxio/issues/361)  |
| DSD/DSF | No | No | [More](https://github.com/OxygenCobalt/Auxio/issues/361)  |
| FLAC | In container or standalone | `replaygain_*_gain` or `TXXX:replaygain_*_gain` | Uses LibFLAC (Soon FFMpeg) below Android 8.1 ([More](https://github.com/google/ExoPlayer/tree/release-v2/extensions/flac)) |
| MKA | Containing supported formats | ? | |
| MP1 / MP2 | No | No | [More](https://github.com/OxygenCobalt/Auxio/issues/361) |
| MP3 | Yes |`TXXX:replaygain_*_gain` | Seeking may be approximate ([More](https://exoplayer.dev/supported-formats.html)) |
| MP4/M4A | Containing supported formats | `----:REPLAYGAIN_*_GAIN` | See AAC |
| Opus | In container | Base adjustment + `R128_*_GAIN`  | `opus` file extension will not be recognized below Android 10 ([More](https://github.com/OxygenCobalt/Auxio/issues/259)) |
| Vorbis | In container | `replaygain_*_gain` | |
| WAV | Yes | `TXXX:replaygain_*_gain` | |
| WAVPack | No | No | [More](https://github.com/OxygenCobalt/Auxio/issues/361) |

## Key
- `TXXX:desc` - ID3v2 `TXXX` frame with specified description
- `----:desc` - MP4 `----` atom with specified description
- `replaygain_*_gain` - ReplayGain tags formatted as `(+/-) (Decibel Adjustment) dB`.
- `R128_*_GAIN` - ReplayGain tags formatted as `(+/-) (Decibel Adjustment x 256) dB`.
- **In Container** - Supported only in container format (Like MP4, OGG, or MKA)
- **No** - No support 