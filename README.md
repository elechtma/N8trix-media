# N8trix Clock · Animation previews and optional artwork

N8trix uses this [preview catalogue](https://elechtma.github.io/N8trix-media/v1/catalogue.json) in the clock's web dashboard and Home Assistant. The browser loads a clip when you select it. **Show on clock** sends a separate command to your own device.

This repository contains selected public artwork only. Each filename is the SHA-256 digest of the preview followed by its format. Older devices can keep using earlier files when the artwork changes. The catalogue lists WebP character sheets with 64 × 64 frames in rows of eight, and standalone 64 × 64 GIFs. The clock determines which animations are installed and available.

N8trix builds on [DigiFrame by Manohar C](https://github.com/manoharc07/DigiFrame). See the [upstream licence and required notice](docs/UPSTREAM.md). Third-party rights remain with their respective owners.


## Optional calendar artwork

The three downloads in **docs/packs/v12/** match the media v12 firmware catalogue. Each calendar is optional. The clock can display greetings even if the transfer is interrupted.

| Calendar | Files | Includes |
| --- | ---: | --- |
| Canadian holidays | 15 | Family Day through Boxing Day |
| Seasonal celebrations | 6 | Valentine’s Day, St. Patrick’s Day and Halloween |
| Jewish holidays | 37 | Hebcal holidays and Shabbat |

Enable a calendar during setup or in **Settings → Connections**. Choose individual days in **Calendar**. The browser checks the pack version and group. The clock verifies each file before installing it. The v10 packs remain available for older firmware.

### Smart holiday GIF storage

The clock stores character artwork locally. Across all three packs, 19 character files and the Shabbat GIF stay on the clock. The other 38 GIFs follow a rolling 45-day schedule when space permits. Choose **Keep local** to save a favourite year-round. **Show on clock** can also fetch an online GIF into temporary memory. Hanukkah uses a firmware renderer with a separate night-eight preview.

The clock and dashboards use the same immutable GIF URLs under **v1/**. The clock checks the HTTPS certificate, file size and SHA-256 digest before playback. Retain the older hashed files and packs when adding a new version.
