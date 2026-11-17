# Trakt

The add-on can scrobble what you watch to your [Trakt](https://trakt.tv) account. It is off by default.

**iWantTFC Kodi uses Trakt but is not endorsed or certified by Trakt.**

## Connect
1. *Advanced* settings > **Trakt**: turn on *Scrobble what I watch to Trakt*.
2. Click **Connect to Trakt**. A window shows an address and a code.
3. On a device with a browser, open that address (`trakt.tv/activate`), sign in to Trakt, enter the code and approve the access. The add-on closes the window and shows *Connected to Trakt*. It never sees your Trakt password.

## What is sent
While you watch with the add-on: when the playback starts, pauses, resumes and stops, with the position in percent, so Trakt shows it as *watching* and adds it to your history once most of it is watched.

- **Episodes** whose title gives the season and the episode (`S2 E10 - ...`) and **movies** are sent. The show is found on Trakt by its title, which may differ (*FPJ's Batang Quiapo* is *Batang Quiapo* on Trakt).
- **Shows whose episodes are named by their day** (`Ep 24th Oct 2026 - ...`) are **not** sent: Trakt can't number them. The Kodi log says `can't be identified, not scrobbled`.

## When Trakt does not find the show (3.8)
Trakt knows a show by its own title, which can differ from the one here. The add-on searches the title, then the title without the name of the star (*Coco Martin's Sigabo* is *Sigabo* on Trakt) and without its subtitle, and keeps the id it found. When it can't tell which show it is (nothing matches, or several shows could be it), a notification tells you once, and you choose:
1. Open the context menu (**C** or long press) of the show or of one of its episodes > **Choose the show on Trakt**.
2. Pick the right show among the 5 most likely ones (title and year). If it is not in the list, **Search with another title...**; if the show is not on Trakt, **It is not on Trakt (do not scrobble it)**.

Your choice is kept (until you choose again) and is used for every episode of the show. The entry is only in the menus when *Scrobble what I watch to Trakt* is on.

## Disconnect
**Disconnect from Trakt** asks Trakt to revoke the access (a best effort) and deletes the tokens and the Trakt ids kept by the add-on. If Trakt can't be reached at that moment, remove the app from the connected apps of your Trakt account. See the [privacy notice](https://github.com/cmik/plugin.video.tfctv/blob/master/PRIVACY.md).

## Your own Trakt application
The add-on uses its own Trakt application. To use yours, create one on Trakt (use the device code sign in) and give its **client id** (and **client secret**, if it has one) in the settings, then connect again.

## Troubleshooting
- **Nothing on Trakt**: check that the setting is on and that you are connected; the log (debug off is enough) has lines `Playback tracking: Trakt: start at 0% -> HTTP 201`.
- **HTTP 404**: Trakt did not find the show or the episode (a different title or numbering). Choose the show with the context menu (see above).
- **HTTP 429**: Trakt asked to slow down; the add-on waits the delay it gives.
- **It stopped sending after a while**: if you removed the app from your Trakt account, the add-on forgets its tokens; connect again.
