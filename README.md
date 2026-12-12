# shortlist for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for shortlist 1.17.0,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/stevezau/shortlist
Help / documentation: https://shortlistapp.dev/getting-started/
Source repository: https://github.com/fe2131-art/tos-shortlist
Publisher: fe2131-art

## Package contents

The submitted package (`shortlist-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `shortlist-fe2131art.lang`, `shortlist-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-shortlist#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-shortlist (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: sign-in contacts plex.tv (PIN creation and polling; no password reaches Shortlist). The app talks to the Plex Media Server you connect (library, watch history and per-user collections) and to TMDB (api.themoviedb.org) with your TMDB API key for metadata, and it checks GitHub (api.github.com) for newer Shortlist releases. Optional integrations stay off until you configure them: AI providers and web search, Radarr, Sonarr, Overseerr and Jellyseerr requests, Trakt and MDBList, Tautulli, and assistant (MCP) access. No telemetry or analytics, and nothing is sent to the developers. Root-start exemption: the upstream entrypoint must start as root to create the shortlist user and chown the TOS data folder to PUID/PGID 1000:1000; it then drops privileges with gosu and the Shortlist server runs as uid/gid 1000, never as root.

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: sign-in contacts plex.tv (PIN creation and polling; no password reaches Shortlist). The app talks to the Plex Media Server you connect (library, watch history and per-user collections) and to TMDB (api.themoviedb.org) with your TMDB API key for metadata, and it checks GitHub (api.github.com) for newer Shortlist releases. Optional integrations stay off until you configure them: AI providers and web search, Radarr, Sonarr, Overseerr and Jellyseerr requests, Trakt and MDBList, Tautulli, and assistant (MCP) access. No telemetry or analytics, and nothing is sent to the developers.
