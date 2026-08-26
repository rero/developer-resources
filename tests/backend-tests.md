# Backend tests (pytest)

Every RERO+ Python project — applications and libraries alike — tests with [pytest], through the same [`poe`](../setup/uv.md) tasks.

## Running the tests

```bash
uv run poe run_tests       # what the CI runs: checks + full suite
uv run poe tests           # pytest alone, with the project settings
uv run poe tests_debug     # -s -vv --no-cov: stdout visible, no coverage
```

`uv run poe run_tests` wraps a shell script (`scripts/test`, sometimes `run-tests.sh`) which runs the same **pretests** as the CI before the suite itself:

* `pip-audit` — known vulnerabilities in the dependencies;
* `ruff format --check` and `ruff check` — formatting and linting.

`rero-ils` adds two of its own: `invenio reroils utils check_json` (the JSON files — schemas, fixtures — are valid) and `invenio reroils utils check_license` (SPDX headers are present).

> [!NOTE]
> When `pip-audit` reports a vulnerability we cannot fix — a pin forced by an upstream dependency — the exception is added at the top of `scripts/test`, with the CVE and the version that would fix it in a comment. Read that block before adding one of your own.

Or call pytest directly on what you are working on:

```bash
uv run pytest tests/api/items/test_items_rest.py
uv run pytest tests/api -k circulation
uv run pytest tests/unit --no-cov -x     # stop at the first failure
```

`--no-cov` is noticeably faster while iterating; coverage is enabled by default through the pytest settings in `pyproject.toml`.

### Running a subset

In the applications, `run_tests` also accepts the name of a directory of the suite:

```bash
uv run poe run_tests unit
uv run poe run_tests api
uv run poe run_tests external   # tests hitting external services
```

The exact list differs per project — read the `if` blocks at the bottom of `scripts/test`.

## Layout of the suite

The applications share the same shape:

```text
tests/
  conftest.py        # the shared fixtures — most of the suite depends on them
  data/              # test fixture data
  fixtures/          # the fixture modules, imported by conftest.py
  unit/              # pure Python, no application context needed
  ui/                # Flask views and templates
  api/               # REST API, permissions, business scenarios
  e2e/               # browser tests, when there are any
```

Libraries are flatter: a single `tests/` directory, often with `conftest.py` plus a handful of modules.

## Fixtures

Almost every test in an application builds on the fixtures declared in `tests/conftest.py` and the `tests/fixtures/` modules. Reuse them rather than creating records inline — the naming convention makes it obvious what a fixture provides (in `rero-ils`: `item_lib_martigny`, `patron_martigny`, `librarian_sion`, …).

Because they are expensive, most of them are module- or session-scoped. If your test mutates a fixture record, restore it or use a function-scoped copy, otherwise you break the tests that run after yours.

> [!IMPORTANT]
> A change to a shared fixture affects the whole suite. That is one of the cases where a [review](../contributing/pull-requests.md) is worth asking for, even for a `test:` commit.

For the RERO ILS fixture data specifically, see [test fixture data](test-fixtures.md).

## References

1. [pytest]
2. [pytest-invenio](https://pytest-invenio.readthedocs.io)

[pytest]: https://docs.pytest.org
