Auxio supports the following formats with the following ReplayGain adjustments.

| Format | Supported | ReplayGain | Notes |
|--------|---------- |--------------------|-------|
| AIFF | No | No | |
| AAC | In MP4/M4A/MKA | In container format | Seeking is approximate ([More](https://exoplayer.dev/supported-formats.html)) |
| APE | No | No | |
| FLAC | Standalone *or* in OGG | In `r128_*_gain` vorbis comments *or* in ID3v2 `TXXX` frames with `replaygain_*_gain` descriptors | Uses LibFLAC below Android 8.1 ([More](https://github.com/google/ExoPlayer/tree/release-v2/extensions/flac)) |
| MKA | Containing supported formats | ? | Containing supported formats |
| MP1 / MP2 | ? | ? | No Testing Done |
| MP3 | Yes | In ID3v2 `TXXX` frames with `replaygain_*_gain` descriptors | Seeking may be approximate ([More](https://exoplayer.dev/supported-formats.html)) |
| MP4/M4A | Containing supported formats | `----` atom with `replaygain_*_gain` descriptors | See AAC |
| Opus | In OGG | In `r128_*_gain` vorbis comments | Requires `ogg` file extension to be recognized below Android 10 ([More](https://github.com/OxygenCobalt/Auxio/issues/259)) |
| Vorbis | In OGG | In `r128_*_gain` vorbis comments | |
| WAV | Yes | In ID3v2 `TXXX` frames with `replaygain_*_gain` descriptors | |
| WMA | No | No | |
