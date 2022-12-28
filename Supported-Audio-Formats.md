This page provides a table of the state of audio format support in Auxio with the following fields:
- **Format**: The file extension of the format.
- **Playable**: Whether this file format can be played.
- **ReplayGain**: Whether this file format has support for ReplayGain adjustments.
- **Notes**: Additional information.

| Format | Playable | ReplayGain | Notes |
|--------|---------- |--------------------|-------|
| AIFF | No | No | |
| AAC | In MP4/M4A/MKA | In container format | Seeking is approximate ([More](https://exoplayer.dev/supported-formats.html)) |
| APE | No | No | |
| FLAC | Standalone *or* in OGG | In `r128_*_gain` vorbis comments *or* in ID3v2 `TXXX` frames with a `replaygain_*_gain` description | Uses LibFLAC below Android 8.1 ([More](https://github.com/google/ExoPlayer/tree/release-v2/extensions/flac)) |
| MKA | Containing supported formats | ? | |
| MP1 / MP2 | ? | ? | No Testing Done |
| MP3 | Yes | In ID3v2 `TXXX` frames with a `replaygain_*_gain` description | Seeking may be approximate ([More](https://exoplayer.dev/supported-formats.html)) |
| MP4/M4A | Containing supported formats | `----` atom with a `replaygain_*_gain` description | See AAC |
| Opus | In OGG | In `r128_*_gain` vorbis comments | Requires `ogg` file extension to be recognized below Android 10 ([More](https://github.com/OxygenCobalt/Auxio/issues/259)) |
| Vorbis | In OGG | In `r128_*_gain` vorbis comments | |
| WAV | Yes | In ID3v2 `TXXX` frames with a `replaygain_*_gain` description | |
| WMA | No | No | |
