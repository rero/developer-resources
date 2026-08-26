# The Invenio modules our applications are built on

`rero-ils`, `sonar` and `rero-mef` are all [Invenio] 3 applications. Invenio is not a monolith: it is a set of Flask extensions — one per concern — that a project assembles and configures. So a large part of "understanding a RERO+ application" is knowing **which module owns what**, and going to read its documentation rather than ours.

The authoritative list is always the `dependencies` array of the project's `pyproject.toml`. The three applications share almost the same set; `rero-ils` has the largest, so it is the one used for the examples.

## How a module plugs in

Invenio modules discover each other through **entry points** declared in `pyproject.toml`. That is how an application registers its own resources into the framework, and the fastest way to find where a feature is wired. `rero-ils`, `sonar` and `rero-mef` all declare the same groups:

| Entry point group | The application declares |
| --- | --- |
| `invenio_base.apps` / `api_apps` | the extensions of the UI and API applications |
| `invenio_base.blueprints` / `api_blueprints` | the Flask blueprints (views, REST routes) |
| `invenio_base.finalize_app` | what runs once the application is fully built |
| `invenio_config.module` | `<package>/config.py` as the configuration source |
| `invenio_db.models` / `invenio_db.alembic` | the SQL models and the [migrations](../data-model/database-migrations.md) |
| `invenio_jsonschemas.schemas` | the [JSON schemas](../data-model/jsonschema.md) of each resource |
| `invenio_search.mappings` / `templates` | the [Elasticsearch mappings](../data-model/elasticsearch.md) |
| `invenio_pidstore.minters` / `fetchers` | how each resource mints and reads its PID |
| `invenio_records.jsonresolver` | resolution of the `$ref` between resources |
| `invenio_celery.tasks` | the asynchronous tasks |
| `invenio_i18n.translations` | the [translation](../translations/overview.md) catalogs |
| `invenio_assets.webpack` | the webpack bundles of the theme |
| `invenio_admin.views` | the views of the `/admin` interface |
| `invenio_oauth2server.scopes` | the scopes of the [access tokens](../permissions/access-tokens.md) |

A shared library plugs in the same way: `rero-invenio-files` declares its own services and previewer entry points, and an application picks them up simply by depending on it.

## Core and application

| Module | What it does | How we use it |
| --- | --- | --- |
| [invenio-base] | assembles the Flask application from the entry points | the two applications, UI and API |
| [invenio-app] | the ready-to-run WSGI applications, with the security defaults | entry point of the server |
| [invenio-config] | loads the configuration, in order of precedence | `<package>/config.py`, overridable by `INVENIO_*` environment variables |
| [invenio-db] | SQLAlchemy, PostgreSQL and Alembic | every SQL model; see [database migrations](../data-model/database-migrations.md) |
| [invenio-celery] | the asynchronous task queue | indexing, notifications, statistics, scheduled tasks |
| [invenio-cache] | the cache backend (Redis) | permission cache, editor messages (RERO ILS) |
| [invenio-logging] | logging, and Sentry integration | production error reporting |
| [invenio-mail] | outgoing e-mail | patron notifications, account e-mails |
| [invenio-i18n] | Babel, translation and language negotiation | see [how translations work](../translations/overview.md) |

## Records, PIDs and search

This is the heart of the data layer — the part worth reading upstream in full.

| Module | What it does | How we use it |
| --- | --- | --- |
| [invenio-records] | the record storage: a JSON document in PostgreSQL, versioned | base class of every resource — `IlsRecord` in `rero-ils`, `SonarRecord` in `sonar` |
| [invenio-pidstore] | persistent identifiers: minters, fetchers, resolvers, statuses | the `pid` of every resource; see [PID reservation](../data-model/pid-reservation.md) |
| [invenio-jsonschemas] | registry of the JSON schemas, and record validation | the schemas under `<package>/.../jsonschemas/` |
| [invenio-search] | the Elasticsearch client, indices, aliases and mappings | see [Elasticsearch](../data-model/elasticsearch.md) |
| [invenio-indexer] | sends the records to Elasticsearch, in bulk through a queue | `invenio index`, plus the per-project wrappers |
| [invenio-records-rest] | the REST API generated from the record configuration | `RECORDS_REST_ENDPOINTS` in `config.py` — the API of every resource |
| [invenio-records-ui] | the server-side detailed views of a record | the public record views rendered by Jinja |
| [invenio-records-resources] | the **newer** REST layer, service/component-oriented | the `files` module in `rero-ils`, the `resources/` package in `sonar` |

> [!NOTE]
> Invenio has **two generations of REST layer**, and our applications sit astride both. Most resources are still on `invenio-records-rest`; `invenio-records-resources` is the direction of travel, already used by the `files` module of `rero-ils` and by `sonar/resources/`. Do not mix the two idioms within one resource — see [coding recommendations](recommendations.md#data-serialization).

## Authentication and permissions

| Module | What it does | How we use it |
| --- | --- | --- |
| [invenio-accounts] | users, sessions, registration, login | the `User` behind every patron or submitter |
| [invenio-access] | the role ⇄ action ⇄ permission system | the project roles, and the `invenio access` commands |
| [invenio-records-permissions] | the `Policy` / `Generator` layer over records | see [the permissions policy](../permissions/policy.md) |
| [invenio-oauth2server] | personal OAuth tokens and scopes | see [access tokens](../permissions/access-tokens.md) |
| [invenio-oauthclient] | login through an external provider | available, not used |

## Interface

| Module | What it does | How we use it |
| --- | --- | --- |
| [invenio-theme] | the base Jinja templates and the `THEME_*` configuration | each application overrides them in its own `theme/` package |
| [invenio-assets] | webpack bundles and static file collection | `invenio collect`, `invenio webpack buildall` |
| [invenio-rest] | the REST building blocks, in particular content negotiation | `ContentNegotiatedMethodView`, for the hand-written API views |
| [invenio-admin] | the low-level `/admin` interface over the models | a development tool, not the librarian interface |

> [!NOTE]
> **`invenio-search-ui` is where the applications diverge.** `rero-mef` uses it — it has no Angular front-end, so the Invenio search interface *is* its interface. `rero-ils` and `sonar` declare it as a dependency but never use it: their search interface is the Angular one, see [integrating the front-end](../setup/ui-integration.md).
>
> `invenio-formatter` is declared by all three and used by none. Worth checking before assuming a template goes through it.

## Domain-specific

| Module | What it does | How we use it |
| --- | --- | --- |
| [invenio-circulation] | the loan state machine: request, checkout, checkin, transit | `rero-ils` only, extended in `rero_ils/modules/loans/`; see [circulation](../data-model/circulation.md) |
| [invenio-oaiserver] | exposes the records over OAI-PMH | `OAISERVER_*` configuration and the OAI sets |
| [invenio-oaiharvester] | harvests records from an OAI-PMH source | ebook harvesting in `rero-ils`, document harvesting in `sonar` and `rero-mef` |
| [invenio-files-rest] | file storage, buckets and object versions | through [rero-invenio-files] |
| [invenio-previewer] | preview of a file in the browser | attached PDFs (`rero-ils`, `sonar`) |
| [invenio-sip2] | a SIP2 interface between the ILS and the self-check machines | `rero-ils` only, in `rero_ils/modules/selfcheck/` |

## The RERO modules

Published by RERO+ on PyPI and reused across the applications. They are RERO+ projects like the others: same tooling, same [release process](../contributing/releases.md), and this documentation applies to them too.

| Module | What it does |
| --- | --- |
| [rero-invenio-base] | shared backend utilities: export converters (`xlsx_converter`), CLI helpers, Elasticsearch tasks |
| [rero-invenio-files] | file support for the RERO instances: record-with-file API, PDF generation, previewer |
| [rero-invenio-thumbnails] | thumbnail URLs for the document covers |
| [flask-wiki] | the file-based, Markdown wiki used for the help pages |

## Reading the source

Sooner or later you will read the module, not its documentation. The installed sources are in the project's virtual environment:

```bash
uv run python -c "import invenio_records, os; print(os.path.dirname(invenio_records.__file__))"
ls .venv/lib/python3.*/site-packages/invenio_records/
```

To list what is actually installed and at which version:

```bash
uv pip list | grep invenio
```

[Invenio]: https://invenio.readthedocs.io

[invenio-access]: https://invenio-access.readthedocs.io
[invenio-accounts]: https://invenio-accounts.readthedocs.io
[invenio-admin]: https://invenio-admin.readthedocs.io
[invenio-app]: https://invenio-app.readthedocs.io
[invenio-assets]: https://invenio-assets.readthedocs.io
[invenio-base]: https://invenio-base.readthedocs.io
[invenio-cache]: https://invenio-cache.readthedocs.io
[invenio-celery]: https://invenio-celery.readthedocs.io
[invenio-circulation]: https://invenio-circulation.readthedocs.io
[invenio-config]: https://invenio-config.readthedocs.io
[invenio-db]: https://invenio-db.readthedocs.io
[invenio-files-rest]: https://invenio-files-rest.readthedocs.io
[invenio-i18n]: https://invenio-i18n.readthedocs.io
[invenio-indexer]: https://invenio-indexer.readthedocs.io
[invenio-jsonschemas]: https://invenio-jsonschemas.readthedocs.io
[invenio-logging]: https://invenio-logging.readthedocs.io
[invenio-mail]: https://invenio-mail.readthedocs.io
[invenio-oaiharvester]: https://invenio-oaiharvester.readthedocs.io
[invenio-oaiserver]: https://invenio-oaiserver.readthedocs.io
[invenio-oauth2server]: https://invenio-oauth2server.readthedocs.io
[invenio-oauthclient]: https://invenio-oauthclient.readthedocs.io
[invenio-pidstore]: https://invenio-pidstore.readthedocs.io
[invenio-previewer]: https://invenio-previewer.readthedocs.io
[invenio-records]: https://invenio-records.readthedocs.io
[invenio-records-permissions]: https://invenio-records-permissions.readthedocs.io
[invenio-records-resources]: https://invenio-records-resources.readthedocs.io
[invenio-records-rest]: https://invenio-records-rest.readthedocs.io
[invenio-records-ui]: https://invenio-records-ui.readthedocs.io
[invenio-search]: https://invenio-search.readthedocs.io
[invenio-sip2]: https://invenio-sip2.readthedocs.io
[invenio-theme]: https://invenio-theme.readthedocs.io

[rero-invenio-base]: https://github.com/rero/rero-invenio-base
[rero-invenio-files]: https://github.com/rero/rero-invenio-files
[rero-invenio-thumbnails]: https://github.com/rero/rero-invenio-thumbnails
[flask-wiki]: https://github.com/rero/flask-wiki
