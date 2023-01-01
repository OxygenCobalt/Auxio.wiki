This page serves as a way to troubleshoot common issues with Auxio. If your issue does not fit into a category, please file an [issue](https://github.com/OxygenCobalt/Auxio/issues).

## Audio problems

#### Playback seems distorted on high-bitrate files

ExoPlayer does more audio processing than other media frameworks, which can result in the player being bogged down files that have a bit-rate of 5MB+. There is no fix for this other than reducing the bitrate of the file for now. Progress on partially alleviating the issue can be followed [here](https://github.com/OxygenCobalt/Auxio/issues/174).

#### HD audio sounds lower-quality

ExoPlayer downsamples all audio streams to 16-bit PCM by default, including higher-quality 32-bit streams. This is possible to disable, but at the cost of ReplayGain support. Work is currently being done on improving HD audio support within ExoPlayer and can be followed [here](https://github.com/OxygenCobalt/Auxio/issues/174).

#### ReplayGain adjustments are not applied from supported tags

Certain devices seem to have a bug in the media framework that breaks the audio processing required for ReplayGain adjustments. There is no known fix for this.

#### Player pauses when music is reloaded

This is intentional behavior to prevent unexpected events during library changes, such as sudden skipping, popping, or playback failing entirely.

## Music problems

#### Slow music loading

Metadata extraction on Android can be extremely slow, primarily due to the in-efficiency of opening files. This makes certain music loads (Especially when the app is first installed) take exceedingly long, especially for libraries of 10k+ songs. Due to caching functionality however, subsequent loads should be somewhat faster.

#### Several "Artist & Collaborator" artists instead of one "A" artist

This implies that your artist tags are configured incorrectly, either through poor tag use or unconfigured mulit-value separators. More info can be found [here](https://github.com/OxygenCobalt/Auxio/wiki/Advanced-Functionality#artists) and [here](https://github.com/OxygenCobalt/Auxio/wiki/Advanced-Functionality#multi-value-tags).

#### Several duplicate artist entries instead of one artist entry

This occurs if you only partially tag your library with MusicBrainz Artist IDs. Auxio considers Artists with MusicBrainz IDs and Artists without MusicBrainz IDs to be different, so doing such will result in two artist entries instead of one. This can be resolved by either completely using or completely removing MusicBrainz IDs in your library.

#### New music is not detected

Due to battery concerns, Auxio does not watch the music library for changes by default. To enable this, turn on "Automatic reloading" in settings, or select "Refresh music" in settings whenever you change your music library. If this does not solve the problem, it is likely that your device is not updating the media database correctly. There is no reliable fix for this, but uploading music using a USB connection and/or rebooting the device may work.

#### Auxio "forgets" music when the library updates

Auxio by default identifies music through it's metadata. If it changes, the song can no longer be identified, causing it to disappear from "persisted" data like the playback state. This can be resolved by using a more stable MusicBrainz ID. [More Info](https://github.com/OxygenCobalt/Auxio/wiki/Advanced-Functionality#musicbrainz-ids).

