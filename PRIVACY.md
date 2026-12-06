# MKinho Player Privacy Notice

**Updated: 6 December 2026**

MKinho Player is a native media player for Fire TV and Android TV. It does not supply playlists, subscriptions or streams. This notice covers the public 0.9.26 build and the planned Trakt integration. The Trakt integration is currently available only for private testing.

## Information on your device

The app stores your provider configuration, playlist and programme-guide cache, favourites, playback progress, EPG mappings and settings on your device. It does not require an MKinho account and does not send this information to a project-operated server. It does not include an in-app advertising or analytics service. Removing a playlist in Settings removes the configured playlist and its local library cache. Using the device's **Clear data** option or uninstalling the app removes its local app data, including favourites and playback progress.

## Connections to other services

- **Your media and EPG providers.** The app connects to the providers and sources you configure to retrieve playlists, programme information, provider artwork and streams. A configured provider receives the credentials or access URL needed for that connection and may see your IP address and requested resources. The provider's privacy terms apply. Use HTTPS when offered.
- **Trakt (private 0.9.27-dev and planned builds).** The app uses Trakt for public charts, details, ratings, translations and available artwork. A title lookup can send a cleaned film or series title; detail requests use a title ID. Requests use the app's read-only Client ID, not a user account. The app does not intentionally send your IPTV or EPG credentials, playlist URLs, favourites, playback progress, or watch history to Trakt. Trakt and its image service can receive your IP address and the requested resource. Trakt results and allowable artwork are cached on the device so repeated requests are unnecessary. See [Trakt’s privacy policy](https://trakt.tv/privacy).
- **TMDB (public 0.9.26).** The current public build uses TMDB for discovery, title lookup, descriptions and artwork instead of Trakt. Those lookups can transmit titles, media identifiers and standard network information to TMDB, and the app caches results locally. See [TMDB’s privacy policy](https://www.themoviedb.org/privacy-policy).
- **GitHub.** The app contacts GitHub to check for and download available updates. GitHub hosts the public documentation and download repository; visiting it or requesting an update is subject to [GitHub’s privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

## Retention and deletion

The local playlist configuration, settings, favourites and progress stay on your device until you remove them or clear app data. Trakt chart data is normally refreshed daily, title details and mappings after seven days, and known translations after 30 days when needed. These are refresh intervals, not guaranteed deletion dates: a cached response may be reused when the network is unavailable, and cached files are replaced or removed as storage limits are reached. To remove cached responses and artwork without intentionally resetting saved preferences, use **Clear cache** for MKinho Player in your device’s application settings, not **Clear data**. This may require the playlist to load again. There is no Trakt user account connection to unlink. To stop further Trakt requests from a Trakt build, stop using that build. The device does not send local or provider data to a project-operated backend for deletion.

## Contact

The project’s public maintainer account is [Malakinho](https://github.com/Malakinho). For a privacy question, use the [project contact page on GitHub](https://github.com/Malakinho/mkinho-player-download/issues/new) to request a private reply. Do not post passwords, playlist links, viewing history or other personal information in a public issue.

[Trakt attribution and integration information](TRAKT.md)
