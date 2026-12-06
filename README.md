# Starcrest Ship Workshop

A mobile-friendly, browser-based viewer for Starcrest `.ship` files.

## Current version: 0.1

- Load a `.ship` or JSON file from your device.
- Detect and decompress GZIP-compressed JSON locally in the browser.
- Render ship components in a touch-friendly 3D viewport.
- Inspect component counts and part types.
- Export an unchanged compressed `.ship` copy.

All file processing happens locally in your browser. No ship file is uploaded to a server.

## GitHub Pages

1. Open **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select the `main` branch and `/(root)`, then save.
4. Wait for the Pages deployment to finish.

The site URL will be:

https://overengineeredgames-ctrl.github.io/STARCREST-SHIP-WORKSHOP/

**Repository visibility note:** this repository is currently private. GitHub Pages availability for private repositories depends on the account's plan. If Pages cannot be enabled, change the repository to public (only if you're comfortable making its source code public) or use a plan that supports Pages for private repositories.

## Compatibility notes

Version 0.1 was built around the sample `Cargo Bob.ship` structure: a GZIP-compressed JSON object with a ship name (`n`), parts array (`p`), and format flag (`v`). Component geometry is currently shown as simple boxes; accurate per-part models and ship editing are future work.

This is an independent community project and is not affiliated with the Starcrest developers.
