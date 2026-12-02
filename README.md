# ErsatzTV channel logos

Channel logos for a home ErsatzTV server, hosted here so Plex Live TV can load them.
Recent versions of Plex refuse to fetch guide images from home-network addresses, so each
ErsatzTV channel's logo points at this repository's raw file address instead.

Files are named `<channel number>-<channel name>.png`, for example `101-the-playroom.png`, and
each is served at:

    https://raw.githubusercontent.com/spartyms2/ersatztv-logos/main/<file name>

## Changing a logo

1. Replace the file here, keeping its name (or add a new one for a new channel).
2. Commit and push.
3. If the file name changed or the channel is new, update that channel's logo address in ErsatzTV.

Plex and GitHub cache images, so a replaced logo can take a while to appear.

The source artwork and unused variations live outside this repository, in the neighbouring
`channel-logos`, `not-used` and `templates` folders, and are not published.
