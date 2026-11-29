# Contributing

Thanks for helping. Small, focused pull requests are easiest to review.

## Pick an issue

- Start with an issue labelled [good first issue](https://github.com/JayRichh/trekk/labels/good%20first%20issue). [help wanted](https://github.com/JayRichh/trekk/labels/help%20wanted) issues are a step up.
- Comment on the issue to say you are taking it.
- Each issue names the files, a "Check:" line that tells you when it is done, and a hint.

## Run it locally

You need a current Node LTS and npm.

```bash
git clone https://github.com/<you>/trekk.git
cd trekk
npm ci
npm run dev        # http://localhost:5173
```

Pages that load trail data need the variables listed in [environment-variables.md](environment-variables.md), plus `VITE_MAPBOX_TOKEN` for the map (used in the code but not yet in that file), set in a `.env.local` file that you never commit (it is already in `.gitignore`). The .NET backend in `Backend/` is optional for front-end work (`run-trekk.bat` starts both).

## Before you open a pull request

```bash
npm run build:deploy
```

`npm run build` runs the strict type check and still fails on existing errors: see the open build issue.

## Open the pull request

1. Fork the repo and create a branch from `main`, for example `fix/loading-spinner-status`.
2. Commit with a short message that says what changed.
3. Push and open a pull request against `main`. Write `Closes #<issue number>` in the description.
4. Say how you checked it (the issue's "Check:" line), and add a before/after screenshot for anything visible.
