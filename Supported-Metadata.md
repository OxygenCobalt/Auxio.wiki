This page provides the current state of metadata support in Auxio.

#### Tag support

| Metadata | ID3v2.4 | ID3v2.3 | ID3v1 | MP4 / M4A | Vorbis Comments | Notes |
|----------|---------|---------|------ |-----------|-----------------|-------|
| Album | `TALB` | `TALB` | Android | `alb` | `ALBUM` | |
| Album Artist | `TPE2` | `TPE2` | No | `aART` | `ALBUMARTIST` | Multiple values allowed |
| Artist | `TPE1` | `TPE1` | Android | `ART` | `ARTIST` | Multiple values allowed |
| Basic Dates | No |`TORY` / `TYER` ([Format](https://id3.org/id3v2.3.0#TYER)) + `TDAT` ([Format](https://id3.org/id3v2.3.0#TDAT)) + `TIME` ([Format](https://id3.org/id3v2.3.0#TIME)) | Android | `day` | `YEAR` | Year-based or not full-precision |
| Disc | `TPOS` | `TPOS` | No | `disk` | `DISCNUMBER` | Totals are ignored |
| Timestamp Dates | `TDOR`, `TDRC`, `TDRL` | No | No | `ORIGINALDATE`, `DATE` | No | [Timestamp Format](https://id3.org/id3v2.4.0-structure) ("The timestamp fields are...") |
| Genre | `TCON` (Named) | `TCON` ([Format](https://id3.org/id3v2.3.0#TCON)) | Android (Numbered) | `gen` (Named) | `GENRE` (Named) | Multiple values allowed. [ID3 Numbered Genre Mapping](https://github.com/OxygenCobalt/Auxio/blob/195ea074caaec80f1a79b01b1efba7557ccccf88/app/src/main/java/org/oxycblt/auxio/music/extractor/ParsingUtil.kt#L248) |
| MusicBrainz Artist ID | `TXXX:MusicBrainz Release Group Id` | `TXXX:MusicBrainz Release Group Id` | No | `----:MusicBrainz Release Group Id` | `MUSICBRAINZ_RELEASEGROUPID` | Multiple values allowed. [More Info](https://musicbrainz.org/doc/MusicBrainz_Identifier) |
| MusicBrainz Album Artist ID | `TXXX:MusicBrainz Album Artist Id` | `TXXX:MusicBrainz Album Artist Id` | No | `----:MusicBrainz Album Artist Id` | `MUSICBRAINZ_RELEASEGROUPID` | Multiple values allowed. [More Info](https://musicbrainz.org/doc/MusicBrainz_Identifier) |
| MusicBrainz Album ID | `TXXX:MusicBrainz Release Group Id` | `TXXX:MusicBrainz Release Group Id` | No | `----:MusicBrainz Release Group Id` | `MUSICBRAINZ_RELEASEGROUPID` | [More Info](https://musicbrainz.org/doc/MusicBrainz_Identifier) |
| MusicBrainz Track ID | `TXXX:MusicBrainz Release Track Id` | `TXXX:MusicBrainz Release Track Id` | No | `----:MusicBrainz Release Track Id` | `MUSICBRAINZ_RELEASETRACKID` | [More Info](https://musicbrainz.org/doc/MusicBrainz_Identifier) |
| Multi-value support | With NUL terminators | With separators | With separators | With separators | With multiple comments with the same name | |
| Original Date | `TDOR` (Timestamp) | `TORY` (`yyyy`), `TDAT` (`mmdd`), `TIME` (`hhmm`) | No | No | `ORIGINALDATE` (Timestamp) | Overrides Date. [Timestamp Format](https://id3.org/id3v2.4.0-structure) ("The timestamp fields are...") |
| Release Type | `TXXX:MusicBrainz Album Type`, `GRP1` (iTunes) | `TXXX:MusicBrainz Album Type`, `GRP1` (iTunes) | No | `----:MusicBrainz Album Type` | `MUSICBRAINZ_ALBUMARTISTID` | Multiple values allowed. [More Info](https://musicbrainz.org/doc/Release_Group/Type) |
| Sort Album | `TSOA` | No | No | `soal` | `ALBUMSORT` | |
| Sort Album Artist | `TSO2` (iTunes) | No | No |  `soaa` | `ALBUMARTISTSORT` | Multiple values allowed |
| Sort Artist | `TSOP` | No | No | `soar` | `SORTARTIST` | Multiple values allowed |
| Sort Title | `TSOT` | No | No | `sonm` | `TITLESORT` | |
| Track | `TRCK` | `TRCK` | Android | `trkn` | `TRACKNUMBER` | Totals are ignored |
| Title | `TIT2` | `TIT2` | Android | `nam` | `TITLE` | |
| Year dates | No | `TYER` | Android | `day` | `YEAR` | Formatted as YYYY |

## Key
- `identifier` -  Specific tag name that Auxio directly supports
- `TXXX:desc` - ID3v2 `TXXX` frame with specified description
- `----:desc` - MP4 `----` atom with specified description
- **Android** - Supported through Android System Media Framework, may have issues
- **No** - No support 