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

## Disconnect
**Disconnect from Trakt** asks Trakt to revoke the access (a best effort) and deletes the tokens and the Trakt ids kept by the add-on. If Trakt can't be reached at that moment, remove the app from the connected apps of your Trakt account. See the [privacy notice](https://github.com/cmik/plugin.video.tfctv/blob/master/PRIVACY.md).

## Your own Trakt application
The add-on uses its own Trakt application. To use yours, create one on Trakt (use the device code sign in) and give its **client id** (and **client secret**, if it has one) in the settings, then connect again.

## Troubleshooting
- **Nothing on Trakt**: check that the setting is on and that you are connected; the log (debug off is enough) has lines `Playback tracking: Trakt: start at 0% -> HTTP 201`.
- **HTTP 404**: Trakt did not find the show or the episode (a different title or numbering).
- **HTTP 429**: Trakt asked to slow down; the add-on waits the delay it gives.
- **It stopped sending after a while**: if you removed the app from your Trakt account, the add-on forgets its tokens; connect again.
