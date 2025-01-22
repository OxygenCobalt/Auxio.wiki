This page provides the current state of audio format support in Auxio.

## Codecs and Containers

| Format | Playable | Metadata | Notes |
|--------|---------- |--------------------|-------|
| AIFF | No | No | [More](https://github.com/OxygenCobalt/Auxio/issues/361) |
| AAC | In container or standalone | In container or ID3 if standalone | Seeking is approximate ([More](https://exoplayer.dev/supported-formats.html)) |
| ALAC | Yes | In container | Uses FFMpeg |
| APE | No | No | [More](https://github.com/OxygenCobalt/Auxio/issues/361)  |
| ASF/WMA | No | No | [More](https://github.com/OxygenCobalt/Auxio/issues/361)  |
| DSD/DSF | No | No | [More](https://github.com/OxygenCobalt/Auxio/issues/361)  |
| FLAC | In container or standalone | In container or ID3 if standalone | Uses FFMpeg below Android 8.1 |
| MKA | Containing supported formats | ? | |
| MP1 / MP2 | No | No | [More](https://github.com/OxygenCobalt/Auxio/issues/361) |
| MP3 | Yes | ID3 | Seeking may be approximate ([More](https://exoplayer.dev/supported-formats.html)) |
| MP4/M4A | Containing supported formats | MP4 Atoms | See AAC |
| Opus | In container | In container | `opus` file extension will not be recognized below Android 10 ([More](https://github.com/OxygenCobalt/Auxio/issues/259)) |
| Vorbis | In container | In container | |
| WAV | Yes | ID3 | |
| WAVPack | No | No | [More](https://github.com/OxygenCobalt/Auxio/issues/361) |

## ReplayGain Tags
- `TXXX:replaygain_*_gain`: ID3v2 ReplayGain adjustments, formatted as `(+/-) (Decibel Adjustment) dB`.
- `replaygain_*_gain`: Vorbis ReplayGain comments, formatted as `(+/-) (Decibel Adjustment) dB`.
- `----:replaygain_*_gain`: MP4 ReplayGain atoms, formatted as `(+/-) (Decibel Adjustment) dB`.
- `r128_*_gain`: Relative OPUS-specific R128 gain,  ReplayGain tags formatted as `(+/-) (Decibel Adjustment x 256) dB`.
    - Note that OPUS files also have a "header gain" within their format that is also applied, in which the R128 tags are applied on top of. This base gain is applied by the system media codec, not Auxio.

It is highly recommended to use [rsgain](https://github.com/complexlogic/rsgain) to tag ReplayGain information, as Auxio's ReplayGain functionality intends to conform with that tool as close as possible.