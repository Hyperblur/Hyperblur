# Contributing to Hyperblur

Thanks for helping. Issues and pull requests are welcome.

## Add or fix an item

1. Add or edit the file in `web/src/registry/hyperblur`. One file per item, no dependency besides React.
2. Describe it in `web/src/registry/meta.ts` (slug, title, description, category, tags, props, usage).
3. Add its demo in `web/src/registry/demos.tsx`.
4. Run `node web/scripts/check-css.mjs` so CSS class names stay unique across the catalog.
5. Open a pull request with a short description and, for visual changes, a screenshot or recording.

## Guidelines

- Keep each item self contained and copy-paste friendly.
- Respect `prefers-reduced-motion` for anything that animates.
- Make interactive parts reachable with the keyboard and give them accessible names.
- Prefer a bug fix over a rewrite. Small pull requests are reviewed faster.

## Report a bug

Open an issue with the item slug, what you expected, what happened, and your browser. A link to https://hyperblur.dev/effects/your-slug and a screenshot help a lot.

## License

By contributing you agree that your contribution is released under the MIT license of this repository.
