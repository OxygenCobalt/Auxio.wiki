This page provides the current state of audio format support in Auxio.

| Format | Playable | ReplayGain | Notes |
|--------|---------- |--------------------|-------|
| AIFF | No | No | |
| AAC | In container | In container | Seeking is approximate ([More](https://exoplayer.dev/supported-formats.html)) |
| APE | No | No | Proprietary, will never be added |
| ASF / WMA | No | No | |
| DSF | No | No | |
| FLAC | In container or standalone | `replaygain_*_gain` or `TXXX:replaygain_*_gain` | Uses LibFLAC below Android 8.1 ([More](https://github.com/google/ExoPlayer/tree/release-v2/extensions/flac)) |
| MKA | Containing supported formats | ? | |
| MP1 / MP2 | ? | ? | No Testing Done |
| MP3 | Yes |`TXXX:replaygain_*_gain` | Seeking may be approximate ([More](https://exoplayer.dev/supported-formats.html)) |
| MP4/M4A | Containing supported formats | `----:REPLAYGAIN_*_GAIN` | See AAC |
| Opus | In container | Base adjustment + `R128_*_GAIN`  | `opus` file extension will not be recognized below Android 10 ([More](https://github.com/OxygenCobalt/Auxio/issues/259)) |
| Vorbis | In container | `replaygain_*_gain` | |
| WAV | Yes | `TXXX:replaygain_*_gain` | |
| WAVPack | No | No | |

## Key
- `TXXX:desc` - ID3v2 `TXXX` frame with specified description
- `----:desc` - MP4 `----` atom with specified description
- `replaygain_*_gain` - ReplayGain tags formatted as `(+/-) (Decibel Adjustment) dB`.
- `R128_*_GAIN` - ReplayGain tags formatted as `(+/-) (Decibel Adjustment x 256) dB`.
- **In Container** - Supported only in container format (Like MP4, OGG, or MKA)
- **No** - No support 