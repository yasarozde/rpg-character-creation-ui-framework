# RPG Character-Creation UI Analysis Framework

An open framework for analysing how the interface of a role-playing game's character-creation screen guides, limits and represents the player's identity.

**Status: early draft.** The coding scheme and the data template are published first so the method can be reviewed, reused and improved before the dataset is filled in.

## Why

Research on avatars and identity in games is broad in psychology and sociology. How the *interface itself* (menu structure, visual hierarchy, palettes, typography, iconography, the options on offer) steers and restricts identity construction is much less studied in visual communication design. This project gives researchers, UI/UX designers and game developers a shared, reusable way to describe and compare character-creation screens.

## What is here

| Path | Contents |
| --- | --- |
| `docs/coding-scheme.md` | The variables, their definitions and allowed values |
| `docs/sampling.md` | How games are selected (purposive sampling criteria) |
| `docs/ethics-and-copyright.md` | What may and may not be stored in the dataset |
| `data/screens-template.csv` | Empty annotation table, one row per screen |
| `LICENSE` | MIT for any code, CC BY 4.0 for the documents and data |

## How to use it

1. Read `docs/sampling.md` and select a game that fits.
2. Capture the character-creation flow yourself, for your own analysis.
3. Fill one row of `data/screens-template.csv` per screen, following `docs/coding-scheme.md`.
4. Do not commit screenshots (see `docs/ethics-and-copyright.md`).

## Contributing

Issues and pull requests are welcome: a variable that is unclear, a missing category, a better sampling rule, or annotations for a game that follows the sampling criteria. Please write a short note of your reasoning with any change to the coding scheme.

## Citing

Please cite the repository and its version or commit when you use the scheme.

## License

Code: MIT. Documents and data: CC BY 4.0. See `LICENSE`.
