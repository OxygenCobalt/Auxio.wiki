This page serves as a way to troubleshoot common issues with Auxio. If your issue does not fit into a category, please file an [issue](https://github.com/OxygenCobalt/Auxio/issues).

# Audio problems

#### Auxio does not show up in Android Auto

Due to Google's limitations, Android Auto feature requires enabling "Unknown sources" in the Android Auto settings. Expect this to be fixed once the app is published on the Play Store.

Read [this](https://developer.android.com/training/cars/testing#unknown-sources) for more instructions.

(Written by @alexceltare2)

#### Playback seems distorted on high-bitrate files

ExoPlayer does more audio processing than other media frameworks, which can result in the player being bogged down by files that have a bit-rate of 5MB+. There is no fix for this other than reducing the bitrate of the file for now. Progress on partially alleviating the issue can be followed [here](https://github.com/OxygenCobalt/Auxio/issues/174).

#### HD audio sounds lower-quality

ExoPlayer downsamples all audio streams to 16-bit PCM by default, including higher-quality 32-bit streams. This is possible to disable, but at the cost of ReplayGain support. Work is currently being done on improving HD audio support within ExoPlayer and can be followed [here](https://github.com/OxygenCobalt/Auxio/issues/174).

#### Player pauses when music is reloaded

This is intentional behavior to prevent unexpected events during library changes, such as sudden skipping, popping, or playback failing entirely.

# Music problems

#### Music is missing from the library

This used to be an issue pre-v4.0.0, but I believe the new music loader based off of SAF should work now. If not, please [create an issue](https://github.com/OxygenCobalt/Auxio/issues).

#### Slow music loading

Metadata extraction on Android can be extremely slow, primarily due to the in-efficiency of opening files. This makes certain music loads (Especially when the app is first installed) take exceedingly long, especially for libraries of 10k+ songs. Due to caching functionality however, subsequent loads should be somewhat faster.

#### Auxio shows low-quality cover art

By default, Auxio compresses and re-encodes cover art to save space. You might want to configure Settings -> Content -> Album covers to "High quality" for a better-looking cover art, or "As is" if you just want Auxio to use the cover art as-is. This is not the default due to instability that could be caused by large cover art or unexpected cover image formats.

#### Auxio's is taking up a lot of space

In release builds, this is likely due to the cover art storage. Reconfigure Settings -> Content -> Album covers to a lower-quality setting like "Save space" or "Balanced" to reduce the size of the cover art.

In debug builds, this might be LeakCanary's heap dumps. You can ignore those, they don't show up in release.

#### Auxio "forgets" playlists/playback state when the library updates

Auxio by default identifies music through it's metadata. If it changes, the song can no longer be identified, causing it to disappear from "persisted" data like the playback state. This can be resolved by using a more stable MusicBrainz ID. [More Info](https://github.com/OxygenCobalt/Auxio/wiki/Advanced-Functionality#musicbrainz-ids).

#### Several "Artist & Collaborator" artists instead of one "Artist" artist

This implies that your artist tags are configured incorrectly, either through poor tag use or unconfigured multi-value separators. This is common with taggers like MusicBrainz Picard or Beets that still naively write delimited values to maximize player compatibility. More info can be found [here](https://github.com/OxygenCobalt/Auxio/wiki/Advanced-Functionality#auxios-artist-model) and [here](https://github.com/OxygenCobalt/Auxio/wiki/Advanced-Functionality#multi-value-tags).

#### Several duplicate albums with different artists

This is likely caused by incorrect artist tagging. When grouping albums from songs, Auxio treats songs with the same album name, but different artist names, as belonging to different albums. If this did not occur, two albums of the same name from different artists would be treated as the same album, which is unpleasant. To fix this, you can leverage the "Album Artist" tag to create consistent artist naming for all songs in an album, while still using different artist values individually. More info can be found [here](https://github.com/OxygenCobalt/Auxio/wiki/Advanced-Functionality#albums) and [here](https://github.com/OxygenCobalt/Auxio/wiki/Advanced-Functionality#auxios-artist-model).

#### Several duplicate artist entries instead of one artist entry

This occurs if you only partially tag your library with MusicBrainz Artist IDs. Auxio considers Artists with MusicBrainz IDs and Artists without MusicBrainz IDs to be different, so doing such will result in two artist entries instead of one. This can be resolved by either completely using or completely removing MusicBrainz IDs in your library.

#### Bit-rate of "32 kbps" on variable-bitrate MP3 files

Android's media extractor (which Auxio currently relies on) does not have good support for extracting bitrate from VBR MP3 files. Future ExoPlayer patches may partially alleviate this, which is being partially tracked [here](https://github.com/OxygenCobalt/Auxio/issues/322).

#### Unexpected Chinese/Japenese/Korean Characters appearing in song titles

This implies some kind of encoding issue in your files. Please [create an issue](https://github.com/OxygenCobalt/Auxio/issues) and attach a sample file if possible.

#### Cannot select folders like "Downloads" in "Music folders"

This is a restriction made by the android file picker from Android 11 onwards. There is no way to work around this while maintaining compatibility with "scoped storage" restrictions.

#### Auxio isn't extracting any tags from my files, even though they are present

Extremely large album covers (3000x3000 pixels) often cause OOM errors that can trigger a cascading failure in Auxio's metadata parsers. It's highly recommended to not exceed more than 1500x1500 album cover sizes to prevent this. 

#### Auxio isn't showing my cover art

This implies either a badly supported format or (more likely) an unsupported cover.png/cover.jpg variant. Please [create an issue](https://github.com/OxygenCobalt/Auxio/issues) so I can investigate further.
