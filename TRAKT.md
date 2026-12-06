# MKinho Player and Trakt

**MKinho Player uses Trakt but is not endorsed or certified by Trakt.**

This is the wording included in the Trakt test build under **Settings → Info**. The Trakt build is not publicly distributed. This page documents the notice for the Production access application; it is not an APK or a screenshot.

## App description

MKinho Player is a native Android TV and Fire TV media player for people using their own lawful playlists and programme-guide sources. Its television-friendly interface adds public movie and series charts, ratings, descriptions, genres and runtimes from Trakt. Trakt sign-in is not required. The app does not provide streams, sell playlists or track users' viewing on Trakt.

## API usage

The planned integration uses read-only public Trakt movie and show trending/popular charts, title search, summaries and translations. “Best rated” ranks a bounded set of candidates by Trakt community rating, with a minimum vote count. It is not a claim about the full Trakt catalogue. The app sends its Client ID, does not request OAuth or a Client Secret, and does not write to Trakt or upload watch history. It matches titles and versions to the user's own library locally. Trakt artwork is cached in the app before rendering and is not redistributed as a dataset. The app also uses user-configured IPTV/EPG providers and GitHub for updates.

- [Privacy notice](PRIVACY.md)
- [Project’s public download page](https://github.com/Malakinho/mkinho-player-download)
- [Trakt API use policy](https://developer.trakt.tv/docs/api-use-policy)
