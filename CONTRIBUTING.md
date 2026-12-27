# Contributing

Thanks for helping improve arabic-money-js. Issues and pull requests are
welcome — especially real-world amount strings the parser gets wrong
(please include the exact input string and what it should parse to).

## Setup

```bash
npm install
npm run typecheck
npm test
```

`npm test` builds the ESM and CommonJS outputs into `dist/` and runs the
test suite with Node's built-in test runner. There are no runtime
dependencies, and it should stay that way.

## Guidelines

- **Minor units are integers.** Never introduce float arithmetic for money;
  conversions go through the exact decimal helpers in `src/index.ts`.
- **Parsing must not guess.** Ambiguous input returns `null` rather than a
  best-effort amount. New aliases (symbols, Arabic names, plurals) need a
  test, and must not match inside a longer word.
- **Add tests** for every behavior change in `tests/arabic-money.test.mjs`,
  covering both digit systems where relevant.
- Keep the public API small and typed; new options should have sensible
  defaults that match current behavior.
- Update the README when you change or add public API.

## Pull requests

1. Fork and create a branch from `main`.
2. Make the change with tests; ensure `npm run typecheck` and `npm test`
   pass.
3. Describe the problem and the fix in the PR. Small, focused PRs are
   reviewed fastest.
