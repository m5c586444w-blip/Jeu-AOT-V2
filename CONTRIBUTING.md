# Contributing

Issues and pull requests are welcome, in English or French.

## Report a bug

Open an issue with the steps to reproduce, what you expected, what happened, and your browser and OS.

## Propose a change

1. For anything large, open an issue first.
2. You need Node.js 22 or later. Run `npm ci`, then `npm run dev`.
3. Before opening a pull request, run `npm run verify` and include the result.

## Rules

- `src/sim` stays pure and deterministic: no DOM, no Pixi, no `Math.random`, no `Date.now`, no `any`.
- Balance values go in `data/`, not in the code.
- Do not add any file, image, sound, model or texture taken from the original work or from fan creations.
- New assets need an entry in `docs/ASSETS_LICENSES.md` and in the asset manifest.
- Code contributions are provided under the MIT license (see `NOTICE.md` for its scope).
