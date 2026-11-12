# End-to-end testing

[Playwright](https://playwright.dev) smoke tests live in `tests/e2e/`, a
separate npm package from the theme. With the Docker stack running:

```sh
cd tests/e2e
npm install       # first time only
npm test
```

See [`tests/e2e/README.md`](tests/e2e/README.md) for more details, including:

- Scope
- Environment variables
- How testing runs in CI (`.github/workflows/test.yml`) on pull
requests and pushes to `main`.