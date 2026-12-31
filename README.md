# N8trix Clock · Animation previews and optional artwork

N8trix uses this [preview catalogue](https://elechtma.github.io/N8trix-media/v1/catalogue.json) in the clock's web dashboard and Home Assistant. The browser loads a clip when you select it. **Show on clock** sends a separate command to your own device.

This repository contains selected public artwork only. Each filename is the SHA-256 digest of the preview followed by its format. Older devices can keep using earlier files when the artwork changes. The catalogue lists WebP character sheets with 64 × 64 frames in rows of eight, and standalone 64 × 64 GIFs. The clock determines which animations are installed and available.

N8trix builds on [DigiFrame by Manohar C](https://github.com/manoharc07/DigiFrame). See the [upstream licence and required notice](docs/UPSTREAM.md). Third-party rights remain with their respective owners.


## Optional calendar artwork

The two v10 downloads under `docs/packs/v10/` are generated from the verified panel files. They are separate from the preview catalogue. Canadian holidays have 15 files including Family Day. The Jewish pack has 37. The clock can show greetings without either download. The browser checks the selected group and the clock verifies each eligible file against the firmware catalogue before replacing it. No firmware is included.

### Holiday GIFs from 1.5.58 onward

From 1.5.59, adding a calendar automatically starts artwork setup. The clock keeps the next 45 days of holiday GIFs locally when space permits. **Keep local** saves a favourite year-round. On 1.5.58 the 45-day schedule is optional. Both versions download individual holiday GIFs from the same immutable URLs under `v1/` as the dashboards. The filename contains only the firmware-pinned SHA-256 digest and the .gif suffix. The clock checks HTTPS certificates, file size and digest before playback. Keep old versions available for older firmware. Publish and verify these files and both packs before distributing the matching firmware. The 16 character files and Shabbat remain local. Hanukkah uses a firmware renderer with a separate night-eight preview.
