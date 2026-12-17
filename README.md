# N8trix Clock · Animation previews

N8trix uses this [preview catalogue](https://elechtma.github.io/N8trix-media/v1/catalogue.json) in the clock's web dashboard and Home Assistant. The browser loads a clip when you select it. **Show on clock** sends a separate command to your own device.

This repository contains selected public artwork only. Each filename is the SHA-256 digest of the preview followed by its format. Older devices can keep using earlier files when the artwork changes. The catalogue lists WebP character sheets with 64 × 64 frames in rows of eight, and standalone 64 × 64 GIFs. The clock determines which animations are installed and available.

N8trix builds on [DigiFrame by Manohar C](https://github.com/manoharc07/DigiFrame). See the [upstream licence and required notice](docs/UPSTREAM.md). Third-party rights remain with their respective owners.
