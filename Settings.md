# Settings

Defaults in brackets. The settings are in two pages, *General* and *Advanced*.

## General
**Authentication / Credentials**
- *Login with* [TFC.tv]: TFC.tv or Facebook. *Email Address* and *Password* of your iWantTFC account.

**Menu settings**
- *Display iWantTFC's website sections* [on], *Display Live TV (channels and live events)* [on], *Display my iWantTFC List* [on], *Display my view history* [on], *Keep the iWant watchlist up to date with My List* [on], *Display continue watching* [on], *Display Account menu* [on].
- *Episodes per page* [16].

**Parental Control**
- *Parental advisory alert* [on]: a warning before an episode flagged for parental advice.
- *Enable parental control* [off] with a *Parental code* [1234]: asks the code before such an episode. Change the default code.

**Export to Library**
- *Enable context menu* [off]: adds *Add to library* to the shows, to export them as `.strm` and `.nfo` files for the Kodi library.
- *Export path*, *Last nb episodes to export* [8], *Automatic update* [off], *Check schedule (minutes)* [60] (restart Kodi after a change).

## Advanced
**Requests**: *HTTP request time out* [20 s], *Enable cache* [on], *Cache timeout* [240 min] (only for the user data the add-on asks the website for; the lists have their own durations, see [Menus](Menus#cache)), *Display Tools* [off] (shows the Tools menu, see [Menus](Menus)).

**Location** (3.7): *Detect my country at each start* [on] and *Country code to use instead* [empty]. See [Catalog](Catalog#your-country).

**Playback**: *Offer the next episode at the end* [on] (needs Up Next; from 3.10 it is offered when the credits start, if iWant marks them), *Skip the intro* [Ask] and *Skip the recap* [Ask] (3.10): *Ask* shows a button on the video, *Skip automatically* jumps over it (from 3.11, an episode that starts at the beginning goes straight after its intro and its recap), *Do not skip* leaves it. A change of these settings is seen at the next playback (3.11; before, Kodi had to be restarted). See [Playback troubleshooting](Playback-troubleshooting#skip-intro-and-skip-recap).

**Trakt**: *Scrobble what I watch to Trakt* [off], optional *client id* / *client secret* of your own application, *Connect to Trakt*, *Disconnect from Trakt*. See [Trakt](Trakt).

**Video quality**: *Stream selection* [inputstream.adaptive settings] and *Maximum resolution* [auto]. See [Playback troubleshooting](Playback-troubleshooting).

**Catalog**: *Look for new shows and new episodes of my list every* [24 hours, 0 = never] and *Notify the new episodes* [on]. See [Catalog](Catalog).

**Streaming Proxy**: host, port and the check address of the optional local proxy. Leave the defaults.

**Facebook Login**: *FB App ID* and *FB Client Token*, only for the Facebook login.

**Fingerprint ID**: *Generate new fingerprint ID* creates a new identifier of your installation for the website.

**Debug**: *Enable debug mode* [off] and *Debug level* [ERROR]. Raise it to INFO or DEBUG to report a bug, and set it back afterwards (the log can contain request details: do not post it without reading it).
