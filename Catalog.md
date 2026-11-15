# Catalog

## Where the catalog comes from
The shows, episodes and cast are kept in databases in the add-on profile (the *userdata* folder of Kodi, `addon_data/plugin.video.tfctv`). They are a cache that can be refreshed, reset or replaced. Your **My List**, **view history**, **resume positions** and counters are in a separate database (`userdata.db`) and are not lost when the catalog is reset.

## First installation
A ready-made catalog (the *catalog seed*, published as a GitHub release of the repository) is downloaded on a first installation and on an update from a version before 3.0, so the add-on is usable at once. Its checksum is verified, the databases it replaces are kept as `.bak`, and the shows that are new since the seed are loaded in the background. The address is in the setting *Databases import URL*.

## Staying up to date
The add-on looks on a schedule for **new shows** (from the collections of the website) and for **new episodes of the shows of My List**. By default it looks every 24 hours (setting *Look for new shows and new episodes of my list every*, `0` = never) and notifies the new episodes (*Notify the new episodes*). The first look comes a few minutes after Kodi starts, and never while something is playing. *Check for catalog updates* in the Tools menu refreshes the shows of the website collections on demand (and their episodes).

## When something is missing or wrong
1. *Tools* > **Reload Catalog Cache** loads the catalog from the website again (long: it loads every show).
2. *Tools* > **Reset Catalog Cache** empties it first.
3. A show that offers no choice of season although it has several is repaired by the next scheduled look.
