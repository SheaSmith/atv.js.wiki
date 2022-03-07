The Apple TV SDK contains several methods for loading plist files, rather than the typical XML based pages.

Basically, it's pretty difficult to find decent examples of this to document. The only app that I know uses it is the Apple TV+ app. My suspicion is that it is basically for everything iTunes Store related, including rentals, purchases and podcasts. In general, I don't think there's any particular feature that is not accessible from the normal, much better documented XML layouts, especially since I don't think there's a way to facilitate purchases through third party apps.

Documented here is some findings about these, but they are extremely basic.

# Basic template
```json
{
    "type": "movie",
    "title": "Test"
}
```
Basically the type tag can be `movie`, `podcast`, `music-video`, `song`, `album` (although this causes the AppleTV.app (equivalent to the SpringBoard on iOS) to crash, so probably needs some other parameters), `podcast-episode`, `tv-season`, `event-media-asset` and `video-asset`.

The only other valid property for most that I found was the title. However, there's probably others.

In general, the syslog will output errors if there's invalid or missing properties. However, frustratingly, these don't say what the names of the missing properties are, so it's pretty hard to debug (and again, not really worth the time, since you can usually construct much better views with XML).

One potential use could be queuing multiple items to play (e.g. a song playlist). But I think you can do this with the normal video player.