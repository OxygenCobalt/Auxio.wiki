This page provides the current state of metadata support in Auxio. If multiple tags are used, they are ordered by priority given in-app.

| Metadata | ID3v2.4 | ID3v2.3 | ID3v1 | MP4 / M4A | Vorbis Comments | Notes |
|----------|---------|---------|------ |-----------|-----------------|-------|
| Album | `TALB` | `TALB` | Android | `alb` | `ALBUM` |[More](https://github.com/OxygenCobalt/Auxio/wiki/Advanced-Functionality#albums) |
| Album Artist | `TXXX:ALBUMARTISTS`, `TPE2` | `TPE2` | No | `aART` | `ALBUMARTIST`, `ALBUMARTISTS` | Multiple values allowed. [More](https://github.com/OxygenCobalt/Auxio/wiki/Advanced-Functionality#artists) |
| Artist | `TXXX:ARTISTS`, `TPE1` | `TPE1` | Android | `ART` | `ARTIST`, `ARTISTS` | Multiple values allowed. [More](https://github.com/OxygenCobalt/Auxio/wiki/Advanced-Functionality#artists) |
| Compilation | `TCMP`, `TXXX:COMPILATION`, `TXXX:ITUNESCOMPILATION` | `TCMP`, `TXXX:COMPILATION`, `TXXX:ITUNESCOMPILATION` | No | `----:COMPILATION`, `----:ITUNESCOMPILATION` | `COMPILATION`, `ITUNESCOMPILATION` | Maps to compilation release type and "Various Artists" album artist. |
| Date | `TDOR`, `TDRC`, `TDRL` | (`TORY`, `TYER`) + `TDAT` + `TIME` | Android | `day` | `ORIGINALDATE`, `DATE`, `YEAR` | [More](https://github.com/OxygenCobalt/Auxio/wiki/Advanced-Functionality#dates) |
| Disc | `TPOS` + `TSST` | `TPOS` + `TSST` | No | `disk` | `DISCNUMBER` + `DISCSUBTITLE` | [More](https://github.com/OxygenCobalt/Auxio/wiki/Advanced-Functionality#track--disc-numbers) |
| Genre | `TCON` | `TCON` | Android | `gen` | `GENRE` | Multiple values allowed. [More](https://github.com/OxygenCobalt/Auxio/wiki/Advanced-Functionality#genres) |
| MusicBrainz Artist ID | `TXXX:MusicBrainz Artist Id` | `TXXX:MusicBrainz Artist Id` | No | `----:MusicBrainz Artist Id` | `MUSICBRAINZ_ARTISTID` | Multiple values allowed. [More](https://github.com/OxygenCobalt/Auxio/wiki/Advanced-Functionality#musicbrainz-ids) |
| MusicBrainz Album Artist ID | `TXXX:MusicBrainz Album Artist Id` | `TXXX:MusicBrainz Album Artist Id` | No | `----:MusicBrainz Album Artist Id` | `MUSICBRAINZ_ALBUMARTISTID` | Multiple values allowed. [More](https://github.com/OxygenCobalt/Auxio/wiki/Advanced-Functionality#musicbrainz-ids) |
| MusicBrainz Album ID | `TXXX:MusicBrainz Release Group Id` | `TXXX:MusicBrainz Release Group Id` | No | `----:MusicBrainz Release Group Id` | `MUSICBRAINZ_RELEASEGROUPID` | [More](https://github.com/OxygenCobalt/Auxio/wiki/Advanced-Functionality#musicbrainz-ids) |
| MusicBrainz Track ID | `TXXX:MusicBrainz Release Track Id` | `TXXX:MusicBrainz Release Track Id` | No | `----:MusicBrainz Release Track Id` | `MUSICBRAINZ_RELEASETRACKID` | [More](https://github.com/OxygenCobalt/Auxio/wiki/Advanced-Functionality#musicbrainz-ids) |
| Multi-value support | With NUL terminators | With separators | With separators | With separators | With multiple comments of same name | [More](https://github.com/OxygenCobalt/Auxio/wiki/Advanced-Functionality#multi-value-tags) |
| Release Type | `TXXX:MusicBrainz Album Type`, `GRP1` (iTunes) | `TXXX:MusicBrainz Album Type`, `GRP1` (iTunes) | No | `----:MusicBrainz Album Type` | `RELEASETYPE` | Multiple values allowed. [More](https://github.com/OxygenCobalt/Auxio/wiki/Advanced-Functionality#release-types) |
| Sort Album | `TSOA` | No | No | `soal` | `ALBUMSORT` | [More](https://github.com/OxygenCobalt/Auxio/wiki/Advanced-Functionality#sort-tags) |
| Sort Album Artist | `TXXX:ALBUMARTISTS_SORT`, `TSO2` (iTunes) | No | No |  `soaa` | `ALBUMARTISTSORT`, `ALBUMARTISTS_SORT` | Multiple values allowed. [More](https://github.com/OxygenCobalt/Auxio/wiki/Advanced-Functionality#sort-tags) |
| Sort Artist | `TXXX:ARTISTS_SORT`, `TSOP` | No | No | `soar` | `ARTISTSORT`, `ARTISTS_SORT` | Multiple values allowed. [More](https://github.com/OxygenCobalt/Auxio/wiki/Advanced-Functionality#sort-tags) |
| Sort Title | `TSOT` | No | No | `sonm` | `TITLESORT` | [More](https://github.com/OxygenCobalt/Auxio/wiki/Advanced-Functionality#sort-tags) |
| Track | `TRCK` | `TRCK` | Android | `trkn` | `TRACKNUMBER` | Totals are ignored. |
| Title | `TIT2` | `TIT2` | Android | `nam` | `TITLE` | |

## Key
- `identifier` -  Specific tag name that Auxio directly supports
- `TXXX:desc` - ID3v2 `TXXX` frame with specified description
- `----:desc` - MP4 `----` atom with specified description
- **Android** - Supported through Android System Media Framework, may have issues
- **No** - No support 

## Recommended Taggers

It's currently recommended to use [MusicBrainz Picard](https://picard.musicbrainz.org/) to tag artist information in a way that Auxio works best with. It will automatically fetch multi-value information and apply it to supported tags with the native format. [beets](https://beets.io) is also usable, but only if the in-progress [multi-artist](https://github.com/jmbannon/beets/tree/j/multi) branch is used.