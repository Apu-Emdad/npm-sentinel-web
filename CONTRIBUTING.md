# Contributing to npm-sentinel-web

Thanks for helping. This project is open source under the [MIT license](LICENSE). Bug reports, UI fixes, docs and new ideas are all welcome.

## Before you start

- Look through the [open issues](https://github.com/Apu-Emdad/npm-sentinel-web/issues) first. Someone may already be on it.
- For a bug or a new idea, open an issue and describe it. For a big change, wait for a reply before you write code.
- Small fixes (typos, docs) can go straight to a pull request.
- This is the dashboard only. Scan logic lives in [npm-sentinel-api](https://github.com/Apu-Emdad/npm-sentinel-api).

## Set up

You need Node 24 and Yarn 4 (through Corepack). The dashboard talks to the API, so run [npm-sentinel-api](https://github.com/Apu-Emdad/npm-sentinel-api) too. See the [README](README.md) for the environment variable and ports.

```bash
corepack enable
yarn install
cp .env.example .env
yarn dev
```

## Project layout

```
src/
  app/            App, router, providers, not-found page
  features/       One folder per feature (pages, components, api)
  shared/         Layout, shared UI, constants
  theme/          Mantine theme and global CSS
```

## Code rules

- Use TypeScript and function components. Prefer arrow functions: `const x = () => {}`.
- Put code in the feature folder it belongs to. Move it to `shared/` only when two features need it.
- Call `useQuery` and `useMutation` inside the page. API functions take one params argument.
- Use Mantine components and the theme tokens. Keep both light and dark mode working.
- Keep each filter and its page number in one `filters` state object on list pages.
- Do not add a new library for something small.
- There are no automated UI tests. Run the app and check your change in the browser. Add a screenshot to the pull request for any visual change.

## Before you open a pull request

CI runs the same checks.

```bash
yarn lint
yarn typecheck
yarn format:check
yarn build
```

Run `yarn format` to fix formatting.

## Pull requests

- One issue, one branch, one pull request.
- Branch name: `<type>/<issue>-<short-slug>`, for example `fix/8-empty-state`.
- Use conventional commits: `feat:`, `fix:`, `docs:`, `chore:`, `test:`, `ci:`, `refactor:`.
- Link the issue in the pull request body, for example `Closes #8`.
- Keep the change small and focused.

## Reporting a security problem

Do not open a public issue for a security hole. Use [GitHub private vulnerability reporting](https://github.com/Apu-Emdad/npm-sentinel-web/security/advisories/new) instead.
