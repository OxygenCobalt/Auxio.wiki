This page provides the current state of metadata support in Auxio.

| Metadata | ID3v2.4 | ID3v2.3 | ID3v1 | MP4 / M4A | Vorbis Comments | Notes |
|----------|---------|---------|------ |-----------|-----------------|-------|
| Album | `TALB` | `TALB` | Android | `alb` | `ALBUM` | [More](https://github.com/OxygenCobalt/Auxio/wiki/Advanced-Functionality-Overview#albums) |
| Album Artist | `TPE2`, `TXXX:ALBUMARTISTS` | `TPE2` | No | `aART` | `ALBUMARTIST`, `ALBUMARTISTS` | Multiple values allowed. [More](https://github.com/OxygenCobalt/Auxio/wiki/Advanced-Functionality-Overview#artists) |
| Artist | `TPE1`, `TXXX:ARTISTS` | `TPE1` | Android | `ART` | `ARTIST`, `ARTISTS` | Multiple values allowed. [More](https://github.com/OxygenCobalt/Auxio/wiki/Advanced-Functionality-Overview#artists) |
| Basic Date | No |`TORY` / `TYER` ([Format](https://id3.org/id3v2.3.0#TYER)) + `TDAT` ([Format](https://id3.org/id3v2.3.0#TDAT)) + `TIME` ([Format](https://id3.org/id3v2.3.0#TIME)) | Android | `day` | `YEAR` | [More](https://github.com/OxygenCobalt/Auxio/wiki/Advanced-Functionality-Overview#dates) |
| Disc | `TPOS` | `TPOS` | No | `disk` | `DISCNUMBER` | Totals are ignored |
| Timestamp Date | `TDOR`, `TDRC`, `TDRL` | No | No | `ORIGINALDATE`, `DATE` | No | [More](https://github.com/OxygenCobalt/Auxio/wiki/Advanced-Functionality-Overview#dates) |
| Genre | `TCON` (Named) | `TCON` ([Format](https://id3.org/id3v2.3.0#TCON)) | Android (Numbered) | `gen` (Named) | `GENRE` (Named) | Multiple values allowed. [ID3 Numbered Genre Mapping](https://github.com/OxygenCobalt/Auxio/blob/195ea074caaec80f1a79b01b1efba7557ccccf88/app/src/main/java/org/oxycblt/auxio/music/extractor/ParsingUtil.kt#L248) |
| MusicBrainz Artist ID | `TXXX:MusicBrainz Artist Id` | `TXXX:MusicBrainz Artist Id` | No | `----:MusicBrainz Artist Id` | `MUSICBRAINZ_RELEASEGROUPID` | Multiple values allowed. [More](https://github.com/OxygenCobalt/Auxio/wiki/Advanced-Functionality-Overview#musicbrainz-ids) |
| MusicBrainz Album Artist ID | `TXXX:MusicBrainz Album Artist Id` | `TXXX:MusicBrainz Album Artist Id` | No | `----:MusicBrainz Album Artist Id` | `MUSICBRAINZ_RELEASEGROUPID` | Multiple values allowed. [More](https://github.com/OxygenCobalt/Auxio/wiki/Advanced-Functionality-Overview#musicbrainz-ids) |
| MusicBrainz Album ID | `TXXX:MusicBrainz Release Group Id` | `TXXX:MusicBrainz Release Group Id` | No | `----:MusicBrainz Release Group Id` | `MUSICBRAINZ_RELEASEGROUPID` | [More](https://github.com/OxygenCobalt/Auxio/wiki/Advanced-Functionality-Overview#musicbrainz-ids) |
| MusicBrainz Track ID | `TXXX:MusicBrainz Release Track Id` | `TXXX:MusicBrainz Release Track Id` | No | `----:MusicBrainz Release Track Id` | `MUSICBRAINZ_RELEASETRACKID` | [More](https://github.com/OxygenCobalt/Auxio/wiki/Advanced-Functionality-Overview#musicbrainz-ids) |
| Multi-value support | With NUL terminators | With separators | With separators | With separators | With multiple comments of same name | [More](https://github.com/OxygenCobalt/Auxio/wiki/Advanced-Functionality-Overview#multi-value-tags) |
| Original Date | `TDOR` (Timestamp) | `TORY` (`yyyy`), `TDAT` (`mmdd`), `TIME` (`hhmm`) | No | No | `ORIGINALDATE` (Timestamp) | [More](https://github.com/OxygenCobalt/Auxio/wiki/Advanced-Functionality-Overview#dates) |
| Release Type | `TXXX:MusicBrainz Album Type`, `GRP1` (iTunes) | `TXXX:MusicBrainz Album Type`, `GRP1` (iTunes) | No | `----:MusicBrainz Album Type` | `RELEASETYPE` | Multiple values allowed. [More](https://github.com/OxygenCobalt/Auxio/wiki/Advanced-Functionality-Overview#release-types) |
| Sort Album | `TSOA` | No | No | `soal` | `ALBUMSORT` | [More](https://github.com/OxygenCobalt/Auxio/wiki/Advanced-Functionality-Overview#sort-tags) |
| Sort Album Artist | `TSO2` (iTunes), `TXXX:ALBUMARTISTS_SORT` | No | No |  `soaa` | `ALBUMARTISTSORT`, `ALBUMARTISTS_SORT` | Multiple values allowed. [More](https://github.com/OxygenCobalt/Auxio/wiki/Advanced-Functionality-Overview#sort-tags) |
| Sort Artist | `TSOP`, `TXXX:ARTISTS_SORT` | No | No | `soar` | `SORTARTIST`, `ARTISTS_SORT` | Multiple values allowed. [More](https://github.com/OxygenCobalt/Auxio/wiki/Advanced-Functionality-Overview#sort-tags) |
| Sort Title | `TSOT` | No | No | `sonm` | `TITLESORT` | [More](https://github.com/OxygenCobalt/Auxio/wiki/Advanced-Functionality-Overview#sort-tags) |
| Track | `TRCK` | `TRCK` | Android | `trkn` | `TRACKNUMBER` | Totals are ignored. |
| Title | `TIT2` | `TIT2` | Android | `nam` | `TITLE` | |

## Key
- `identifier` -  Specific tag name that Auxio directly supports
- `TXXX:desc` - ID3v2 `TXXX` frame with specified description
- `----:desc` - MP4 `----` atom with specified description
- **Android** - Supported through Android System Media Framework, may have issues
- **No** - No support 