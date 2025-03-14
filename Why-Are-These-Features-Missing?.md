One of the reasons I built Auxio was out of frustration with other FOSS android music players, which had too many features, frustrating UI/UX flaws, or both. Thus, I ([OxygenCobalt](https://github.com/OxygenCobalt)) am incredibly apprehensive towards certain functionality that I consider to be far too detrimental to the app experience to be implemented.

As a result, I only tend to work on features that:
1. Benefit *everyone's* use, including myself.
2. Are in line with Auxio's purpose as a **music player**.
3. Will not be an unstable technical nightmare if implemented.

The following is a list of some of the most commonly requested features that will not be implemented. A full list can be found [here](https://github.com/OxygenCobalt/Auxio/issues?q=label%3Awontadd-technical%2Cwontadd-out-of-scope+).

#### Lyrics

Lyrics, while a popular feature, will never be implemented for the following reasons:
1. Modeling lyrics is extremely difficult, as lyrics would have to be loaded on-the-fly and kept in-sync with the internal player. This would likely cause a variety of hard-to-fix issues.
2. Implementing lyrics in the user interface is extremely difficult. Not only does it have to be crammed into an (already quite full) "Now Playing" user interface, it also must be easily accessible and not overload the app's performance to the point of unusability.
3. Most of my music is instrumental, so lyrics don't really apply. If I am curious about lyrics, I tend to research them and then memorize them through enough listens.

#### Tag Editor

Programs should do one thing and do it well. A Tag Editor is an adjacent, yet much different program than a music player. Trying to graft on a Tag Editor to Auxio would simply take away time to focus on music playback and not even result in a good tag editor. In line with this, I've thought about making a kind of companion tag editor app to Auxio, but I haven't found much motivation for such given that desktop tag editors work just fine, not to mention the dismal state of editing the filesystem on modern android.

I would personally recommend [Beets](https://beets.io/), [Picard](https://picard.musicbrainz.org/), [kid3](https://kid3.kde.org/), or [Ex Falso](https://quodlibet.readthedocs.io/en/latest/) for editing tags. There's also [Automatag](http://automatag.com/) if you have to edit tags on your phone.

#### Last.fm scrobbling / Internet metadata

Not only do I not get any use from scrobbling, last.fm is a non-free network service that I do not want this app to connect to in the first place. In general, I don't want to implement any connectivity features unless Auxio becomes a music streaming client, which is unlikely as it stands.

#### Folder View / Path name options

From #848:

All a folder structure does is encode music metadata informally. As a result, every single folder-based library is a snowflake, with their own user-defined format. It could be Artist/Album/Songs, or perhaps it's Album/Discs/Songs, or Genre/Songs, or just a plain pile of songs. Song file names themselves are a fractal of different formats, anything from `Artist_Album_Song.mp4` to `Disc.Track.ogg`.

So, let's say I just go for it. I bolt on a generic file manager onto the app, which takes away time from other functionality and creates an additional maintenance burden given that a file tree would need an entirely different UI flow compared to the rest of the app. Since I will never use the folder view, this functionality will progressively rot and break over time since I will not be able to reasonably test it in daily use.

As time goes on, I'll start getting more feature requests for "small tweaks" to accomodate the endless library shapes. Perhaps "please turn these file names into track/disc numbers" or "merge these artist folders together" or "I want these folders to play as a whole group". Now I either have to deal with a limited folder view or heap on additional complexity in my music loader to deal with these edge cases. More issues, more bugs, more edge cases, more unmaintainablility. Folder based libraries are incompatible with a tag-based music player.

This also does not include what could happen in the future. It's already a nightmare enumerating file trees with the current storage APIs, and Android could very well force me into a new system offering only a flat list of files. Google is moving away from the file system as a usable folder-based structure, and so this feature will continue to rot.

This is intrinsically why I do not add a folder view. It simply does not work with a tag based music player UI. It is a completely different specification.

On the other hand, tags created with kid3, beets, Picard, or anything else are a standardized format I can reasonably work with. The space of configurations are a lot smaller, and the amount of configuration complexity is signifigantly reduced. It's structure agnostic to the actual filesystem I am using. It's maintainable since I use tags myself. This is why I focus on this.

I get that this is annoying, but seriously, I would recommend simply tagging your files. It's so easy nowadays, just add your files to an autotagger like MusicBrainz Picard and it will literally just do all the work for you. There are even Android apps like Automatag that will also do similar autotagging. I simply do not have the bandwidth to handle anything beyond this.

#### Playback themes

This isn't added because it's a potential slippery slope. Adding a toggle between two styles results in someone asking for a third, and then a fourth, and then a fifth, and so on. Eventually I would end up with my attention split across 10 radically different UI styles that all don't work well. Instead, I keep my attention focused on making one playback layout as good as possible, resulting in a much better UX overall. This does not rule out customizing parts of the playback view, but even those are kept limited for the reasons outlined prior.

#### More Widgets & Widget Themes

This is for the same reason as alternative playback layouts. As a single developer, it's better to hone in on a single widget layout & theme than split my attention across 10 widgets or countless subtle widget options. Given the convergence of widget styles on Android 12+ in particular, I further restrict the theming to make sure the widget adequately blends in with the rest of the system UI.

#### "For You" page

Algorithmic recommendations can be neat, but I am also not a tech company with a whole team of AI researchers. Most "For You" pages implemented in FOSS music players simply fake the recommendations through a random number generator. This is absolutely absurd and nothing but a useless screen you skip past to get to the music library you actually want.

#### Built-in equalizer

Again, the needs of an Equalizer and the needs of Auxio are too different to combine into a single app without both becoming in-adequate. Auxio does have support for external equalizer support, such as through the (highly recommended) [Wavelet](https://github.com/Pittvandewitt/Wavelet).

#### Sleep Timer

I don't really like listening to music when I go to sleep, as it's usually too active to allow me to relax. I find the nature sounds provided by apps like [Noice](https://github.com/trynoice/android-app) to be much nicer.

#### Playback speed

Auxio is not really equipped to play audiobooks and podcasts, and I don't want to add features that accommodate such, given that it would distract from the app's purpose as a music player.

#### Crossfading

Crossfading actually is [impossible](https://github.com/google/ExoPlayer/issues/3438) with ExoPlayer as it currently stands, as it completely breaks the timeline model (Where does one song end and another start?).

#### "Last Added" and "Most Played" playlists
I usually know what I've just added to a library, and what songs I've been playing the most. You can sort by date added, however.