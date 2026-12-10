# Decision Maker

A browser-based scoring worksheet for comparing up to four options. Enter the same ratings for each option and see how the scoring rule ranks them.

[Open Decision Maker](https://decision-jagratahuja.vercel.app/)

## Scoring

| Criterion | Weight |
| --- | ---: |
| Importance | 2 |
| Long-term value | 2 |
| Urgency | 1.5 |
| Enjoyment | 1 |

Each criterion is rated from 1 to 5. [The scoring implementation](src/App.tsx) multiplies ratings by the weights, sums them and sorts options by the total. The results view highlights shared top scores when options tie. Options and their ratings are restored from local storage.

## Run locally

Use Node.js 18 or later and npm. This is a React and TypeScript app built with Vite, Tailwind CSS and Lucide icons.

```bash
npm ci
npm run dev
```

Open the address Vite prints. Add named options, rate them and run the comparison. Use `npm run build` for the production bundle or `npm run typecheck` to check the TypeScript project.

## Status and limitations

Version 2 provides a working comparison flow. The rankings depend on the ratings you enter and a fixed weighting scheme. Data stays in the current browser. Editable weights and a way to compare past decisions would be useful additions.

## Attribution and license

Jagrat Ahuja started the repository. The v2 implementation and release include commits credited to [`monikyvitorial-lang`](https://github.com/monikyvitorial-lang).

MIT License, as declared in the project documentation.
