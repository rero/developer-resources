# uv and poe

## uv

[uv] is the Python package and project manager used across **all** RERO+ Python projects — applications and libraries alike. It replaced `pipenv`, then `poetry`. It manages the Python version, the virtual environment (`.venv/`), the dependencies and the lock file (`uv.lock`).

```bash
uv python install 3.14      # install a Python version
uv python pin 3.14          # pin it for this project
uv sync                     # install the dependencies from uv.lock
uv sync --frozen            # …without re-resolving: what bootstrap and the CI do
uv add <package>            # add a dependency (updates pyproject.toml + uv.lock)
uv lock --upgrade           # refresh the lock file
uv run <command>            # run a command inside the project environment
uv pip list                 # what is actually installed
```

`uv run <command>` is the normal way to run anything. If you prefer not to prefix every command, activate the environment once: `source .venv/bin/activate`.

> [!NOTE]
> `uv.lock` is committed, and the release workflow updates it — see [how to publish a release](../contributing/releases.md).

## poe

Project tasks are declared under `[tool.poe.tasks]` in `pyproject.toml` and run with [poethepoet]:

```bash
uv run poe --help          # the tasks of this project, with their help
```

### In every Python project

| Task | What it does |
| --- | --- |
| `uv run poe format` | `ruff format` — see [coding recommendations](../coding/recommendations.md) |
| `uv run poe lint` | `ruff check` |
| `uv run poe run_tests` | the full check the CI runs: audit, formatting, linting, then the suite |

Most projects also expose `uv run poe tests` (`pytest` alone) and `uv run poe tests_debug` (`pytest -s -vv --no-cov`); the smallest libraries only have `run_tests`. See [backend tests](../tests/backend-tests.md).

### In the applications only

`rero-ils`, `sonar` and `rero-mef` wrap their `scripts/` in tasks:

| Task | What it does |
| --- | --- |
| `uv run poe bootstrap` | install Python + npm dependencies, build the assets |
| `uv run poe setup` | create and load the instance (fixtures, index) |
| `uv run poe server` | start the development server (`-p` to change the port) |
| `uv run poe console` | open an `invenio shell` on the instance |
| `uv run poe update` | after a pull: bootstrap, then `alembic upgrade` and mapping updates (`rero-ils`, `rero-mef`) |

### In the projects with message catalogs

`rero-ils`, `sonar` and `flask-wiki` expose the Babel tasks — `extract_messages`, `update_catalog`, `init_catalog`, `compile_catalog`. For the two that are plugged into Weblate, only `extract_messages` is run by the CI and committing the output of the others is never right; see [how translations work](../translations/overview.md).

### Project-specific

`rero-ils` adds `setup_e2e` and the `e2e*` tasks for the [Playwright tests](../tests/e2e-tests.md).

The task list differs from one project to another — always check `uv run poe --help` first.

[uv]: https://docs.astral.sh/uv/
[poethepoet]: https://poethepoet.natn.io/
