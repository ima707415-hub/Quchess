# Quchess ♛

**Quchess** is an independent chess platform project built from the open-source Lila codebase.

## Brand

- **Logo:** Emerald Queen, in emerald green with gold details.
- **Visual direction:** deep forest backgrounds, restrained emerald accents, warm gold highlights.
- **Theme palette:** `#101A16`, `#182720`, `#244735`, `#3F8059`, `#D7E5D9`, `#C6A96B`.

## Project status

This repository is a fork of [Lila](https://github.com/lichess-org/lila), the open-source chess server behind Lichess. Quchess is a work in progress; the upstream application architecture and build process are retained.

A static landing-page concept is available at `public/quchess-preview.html`. It demonstrates the Quchess visual direction and links to the existing Lila application. It is not a replacement for the live game frontend and does not itself implement chess rules or matchmaking.

The initial Quchess brand assets are in `public/quchess-logo.svg` and `public/quchess-theme.css`. The stylesheet is a starting point for integration into the frontend build, not a claim that every screen has already been restyled.

## Development

Follow the upstream [Lila development guide](https://github.com/lichess-org/lila/blob/master/CONTRIBUTING.md) and repository setup instructions. The UI is built from the TypeScript and SCSS packages in the upstream project.

## License and attribution

Lila is licensed under **GNU AGPL-3.0-or-later**. Quchess retains the upstream license and notices. If you run a modified version as a network service, comply with the AGPL source-offer requirements and preserve applicable third-party notices. See [COPYING](COPYING) and the upstream [Lila repository](https://github.com/lichess-org/lila).
