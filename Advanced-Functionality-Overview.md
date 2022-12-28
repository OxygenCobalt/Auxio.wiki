This page goes into detail about Auxio's more advanced metadata functionality.

!!! UNDER CONSTRUCTION !!!

## Grouping Music

### Albums

Albums are grouped from songs that share the same [MusicBrainz Release Group ID](https://musicbrainz.org/doc/MusicBrainz_Identifier), or the same lowercase album name. The album instance itself will inherit one of the release types from it's constituent songs, and the earliest date from the constituent songs.

### Artists

Auxio's artist system differs from other music players. Vaguely inspired by Spotify, it attempts to unify album artist and artist information into a single list, instead of two disjoint lists of artists and album artists. The following is a simplified explanation of how Auxio attempts to achieve such. If you want more technical information, you can read the [original multi-artist thread](https://github.com/OxygenCobalt/Auxio/issues/195) where the system was originally formulated.

#### Artist and Album Artist tag use

The music loader actually gives different priority to artist and album artist tags depending on the context:
- In Songs, the **artist** tag is used first, falling back to album artist. This allows specific song collaborators to be linked to a particular song and remain shown in the user interface, even if an album artist tag is used elsewhere.
- In Albums, the **album artist** tag is used first, falling back to artist. This allows albums with a large variety of collaborators to be linked to only specific collaborators that contributed to the majority of the work.

#### Arrangement

In the grouping process, Songs and Albums are simultaneously grouped into artist instances, without any differentiation on *where* the artist information was retrieved from. For example, one Song might have gotten artist information from the **artist** tag, while another Song might have gotten it's artist information from the **album artist** tag. Artist information is compared on the basis of it's [MusicBrainz ID](https://musicbrainz.org/doc/MusicBrainz_Identifier) first, and then it's lowercase name.

#### Edge cases

There are a few notable edge cases with the artist system:
- Artist entries are free to link themselves to album if one of their songs come from it, but that doesn't mean the album will be linked to the artist. 
- "Collaborator" artists may be created from individual-song artist credits that may be linked to just a single song and album. If these are not desired, enabling "Hide Collaborators" in settings will hide them from the library, albeit not elsewhere in the app.
- "Wildcard" artists can be created if they were solely linked to album instances, such as "Various Artists". These artists contain no songs, and thus functionality in these artists will be reduced.

#### Examples

- The song [Saku](https://musicbrainz.org/recording/a755fcea-9721-4286-b1b4-1611e04fdc58) by Bicep and Clara La San is part of an album primarily created by Bicep, but has vocals from Clara La San. The artists of this song can be properly represented by setting the **artist** tag to Bicep and Clara La San, and then setting the **album artist** tag to just Bicep. This will result in a song called Saku that will be displayed with the artists "Bicep, Clara La San", that is part of an album whose artist is solely "Bicep".
- The album [Orchestra of Bubbles](https://musicbrainz.org/release/54d97e69-69cb-4d83-923b-adcb5179d2b9) by Apparat and Ellen Alien is an album primarily created through the collaboration of both artists, and with individual songs that are also collaborations. Here, both the **artist** and **album artist** tags can be set to Apparat and Ellen Allien, which will result in individual songs that are linked to both artists, part of an album that is also linked to both artists.
- The compilation [XL Recordings: Pay Close Attention](https://musicbrainz.org/release-group/4e8684ee-a010-4976-9949-7c5e0bb99ffd) has works from a variety of artists in them, without any one artist that has contributed to the whole compilation. Here, each song can set their **artist** tags to the artists that are specifically credited to it while setting the **album artist** to "Various Artists". This will result in individual songs credited to their respective artists, part of an album that is not credited to every artist, but rather a single "Various Artist" entry.

### Genres

Genres are grouped from songs with the same lowercase genre names. Since multiple genres are allowed in Auxio, one song can be linked to several genres at once. Note that any numeric genres (ex. 53 or 93) are converted to their named representations.

## Multi-value Tags

Auxio has direct support for tags with multiple values in certain contexts, such as artist names. These can be split into two categories.

**Native** multi-value tags have a standardized means of storing multiple values. This includes ID3v2.4 and Vorbis Comments. This is the highly recommended way to set up multi-value tags, but does not work on all formats.

**Separator-based** multi-value tags delimit several values with a special character like "&" or ",". Auxio does not parse these by default, as it risks mangling certain names, such as "Black Country, New Road" becoming two artists named "Black Country" and "New Road". To enable them, select the "Multi-value separators" option in the settings menu and then select the characters you desire to be parsed. Undesired separator characters can also be escaped with a blackslash (ex. `\+`) in order to prevent some tags from being mis-interpreted as having multiple values. 

Another aspect to note is that certain groups of multi-value tags are assumed to be ordered in the same way, such as the **artist**, **sort artist**, and **MusicBrainz artist ID** tags. Failure to do so may result in unexpected behavior.

A full table of multi-value support can be found [here](https://github.com/OxygenCobalt/Auxio/wiki/Supported-Metadata). 

## Advanced Dates

## Identifying Music: UIDs and MusicBrainz IDs

## Release Types and Sort Tags

## Search

