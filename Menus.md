# Menus

The entries of the root menu. Several can be turned off in the [settings](Settings) (*Menu settings*).

| Entry | What it shows |
|---|---|
| **Search** | *Search the website (online)* (3.8, the first entry) asks the iWantTFC website itself: it finds anything the website has, including live channels, live events and specials, and adds the shows and movies your catalog was missing (a reload of the catalog does not always bring them). *Movies and shows* and *Episodes* search the catalog kept on your device. |
| **Live TV** | (3.9, setting *Display Live TV (channels and live events)*) The live channels, then the live events, that the website offers in your country, found in the rails of its sections. Pick one to watch it live. Nothing is stored: the events come and go. Same rules as the channels of Home (no view history, no resume point). |
| **Top Picks Near You!** | (3.8) The picks of the website for your country, in the website's order. |
| **My List** | The shows you added to your list (context menu: *Add to my watchlist* / *Remove from my watchlist*; *Add to library* when the export is on). Your list is kept apart from the catalog, so it survives a catalog reset. It can follow your iWant watchlist, see *Synchronize My List with iWant* below. |
| **My List > My Shows Last Episodes** | One episode per show of your list: its last one, which is the one of the latest season for a show with several seasons (3.11), shown with your progress and watched flag. The website is asked for each show at each opening, so a long list takes a moment to open. |
| **Continue Watching** | The episodes you stopped in the middle, with a progress bar. Kodi then offers *Resume from* and *Play from beginning*. |
| **My View History** | (3.8: under **My Account**, or in the root menu when My Account is hidden) What you played, the last viewed first. A played episode is flagged as watched in every list. The context menu has *Remove from view history* and *Go to the show*. |
| **Home** (and the other sections of the website) | The rails of the website, for your country, such as **Live Channels** and **Live Streams** (live events): pick one to watch it live. A channel isn't added to your view history and has no resume point. Some channels depend on your subscription. |
| **By Category** | The shows of the website by genre, and the sections of the website. |

## Seasons
When a show has several seasons, opening it from the categories, the search or My List first lets you choose the season.

## Up Next
With the optional [Up Next](https://kodi.wiki/view/Add-on:Up_Next) add-on installed, Kodi offers the next episode of the show at the end of an episode. It can be turned off with the setting *Offer the next episode at the end*. Nothing is offered for a movie or for the last episode of a show.

## Tools
Shown when *Display Tools* is on (*Advanced* settings):

| Entry | Use |
|---|---|
| Synchronize My List with iWant | (3.8, when signed in) See below. |
| Install the catalog (quick) | Downloads the ready-made catalog (see [Catalog](Catalog)). |
| Check for catalog updates | Refreshes the shows of the website collections now, with their episodes. |
| Reload Catalog Cache | Loads the catalog from the website again. |
| Reset Catalog Cache | Empties the catalog. Your list and your history are kept. |
| Check library updates | Updates the shows exported to the Kodi library. |
| Clean cookies files | Forgets the website session: you are signed in again at the next use. |
| Quick setup | The first setup menu. |

## Synchronize My List with iWant (3.8)
Your My List and the watchlist of your iWant account can follow each other. *Tools > Synchronize My List with iWant* compares them:
- if they are the same, nothing changes;
- if they differ, you choose how to settle it: **merge** the two lists (nothing is removed), **replace My List on Kodi** by the iWant watchlist, or **replace the iWant watchlist** by your My List on Kodi (the two replacements ask for a confirmation that says how many titles are removed).

Once a synchronization succeeded, what you add to or remove from My List in Kodi is sent to iWant too (setting *Keep the iWant watchlist up to date with My List*, [on]). Nothing is sent before that first synchronization. What you change on the website comes to Kodi at the next synchronization.

Only shows, movies and documentaries are synchronized: iWant does not keep live channels or live events in its watchlist, and they are never added to or removed from it. iWant also refuses some titles (answer *invalid asset*, seen for GMA shows): a message tells you, the title stays in My List of Kodi only and is not sent again for 30 days.

## Cache
(3.10) The lists are kept for a while so the menus open fast: **Live TV** 5 minutes (an event can start at any time), the rails of a collection 1 hour, the list of the website sections 6 hours, **Top Picks** 30 minutes. They are kept per country, so a change of country shows the right lists at once. The search, My List, the watchlist and the playback are never kept. *Tools* > *Reload Catalog Cache* empties them.
