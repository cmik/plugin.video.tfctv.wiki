# Playback troubleshooting

## Requirements
The videos are protected by **Widevine** and played with `inputstream.adaptive`.
- Playback is tested with **Kodi 21 (Omega)** and the current Widevine CDM.
- Kodi 20.1 crashes with the current CDM, and an older CDM (4.10.2934.0) is refused by the license server (`ACCESS_DENIED`, *License update not successful (no keys)* in the log). Update Kodi and the CDM (through InputStream Helper, which the add-on asks to install).

## A video does not start, or keeps loading
- Check your Internet connection (a slow or unreachable network keeps the player on *loading* until the license request times out).
- Check that your subscription is active and that you are signed in (*General* settings). *Tools* > *Clean cookies files* starts a new session.
- If you use the optional streaming proxy (*Advanced*) and see *The streaming proxy is not active*, restart Kodi.

## Live channels
The live channels are in the *Live TV* entry of the main menu (3.9+, together with the live events), and in *Home* > *Live Channels* (3.7+). Which channels exist depends on your **country**, see [Catalog](Catalog#your-country).
- A channel that is refused (HTTP 400, *Invalid asset id* in the log) is usually a channel of another country: check the country the add-on uses (`Device country code is ..` in the log) and, if it is wrong, set it in *Advanced* > *Location* (it can also be detected again by restarting Kodi).
- If the country can't be detected from your network, the add-on falls back on the default list (the Philippines): set the country by hand in *Advanced* > *Location*.
- Live channels are not added to My View History, nor resumed, nor sent to Trakt.

## Skip intro and skip recap
(3.10+) For some episodes iWant marks the intro, the recap and the credits. A *Skip Intro* or *Skip Recap* button then appears on the video for the length of that part: press OK on it to jump to its end. In the *Playback* settings you can make the add-on skip them by itself, or never. With *Skip automatically* (3.11) an episode that starts at the beginning goes straight after its intro and its recap, with one notification; the very first moment of the episode can still show for a blink. An episode you can resume is left to Kodi's *Resume from* / *Play from beginning*, and the add-on then skips while it plays. Each part is offered once per playback, and not at all when iWant gives no mark for the episode (most episodes have none). The credits mark only tells Up Next when to offer the next episode.

## Video quality
In the *Advanced* settings, **Video quality**:
- **Stream selection**: *Use the settings of inputstream.adaptive* (default), *Ask the quality when playback starts*, or *Choose in the player* (the stream selection of the player).
- **Maximum resolution**: auto, 480p, 720p, 1080p, 2K or 4K. It limits the protected streams too.

## Reporting a bug
Open an [issue](https://github.com/cmik/plugin.video.tfctv/issues) with your device and platform, the add-on version, how to reproduce it, and the lines of `kodi.log` (turn on *Debug mode* in the *Advanced* settings, level INFO or more, then reproduce). The Kodi Logfile Uploader add-on helps share the log. **Check the log before posting it: remove your email address or any token.**
