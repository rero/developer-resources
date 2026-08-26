# End-to-end tests (Playwright)

> [!NOTE]
> This page is specific to **RERO ILS**, the only project with browser tests so far.

RERO ILS runs its browser tests with [Playwright], driven by `pytest` (`pytest-playwright`). They live in `tests/e2e/` in the `rero-ils` repository and exercise the whole stack — Angular interface, Flask backend, REST API — against a **running instance**.

> [!NOTE]
> **Cypress is gone.** It was replaced by Playwright, which is run by the same `pytest` as the rest of the suite, is part of the CI, and covers Chromium, Firefox and WebKit.

## In short

```bash
# 1. a running stack, loaded with the minimal E2E fixtures (~3-5 min)
uv run poe setup_e2e
uv run poe server

# 2. in another terminal
uv run poe e2e            # Chromium + Firefox + WebKit, cross-browser tests
uv run poe e2e_chromium   # Chromium only, but *all* tests
```

`uv run poe setup` also works but takes around 15 minutes; `setup_e2e` loads only what the tests need (organisations, libraries, locations, item types, patron types, circulation policies, users).

The browsers are installed by `scripts/bootstrap`; if needed: `uv run playwright install chromium firefox webkit`.

## Markers

* `e2e` — every test of `tests/e2e/`. They are excluded from the default `pytest` run (`--ignore=tests/e2e` in `pyproject.toml`), so `uv run poe tests` never starts a browser.
* `chromium_only` — tests of the Angular professional interface that only run under Chromium.

## Full documentation

The reference lives with the code and is kept up to date there: [`rero-ils/tests/e2e/README.md`](https://github.com/rero/rero-ils/blob/staging/tests/e2e/README.md) — test structure, the circulation scenarios A–E, the GitHub Actions workflow and the reasons behind the `chromium_only` marker.

The circulation scenarios themselves are described in [`rero-ils/doc/circulation/scenarios.md`](https://github.com/rero/rero-ils/blob/staging/doc/circulation/scenarios.md).

## See also

* [Backend tests](backend-tests.md)
* [Manual QA protocol](qa-protocol.md) — what the automated tests do *not* cover

[Playwright]: https://playwright.dev/python/
