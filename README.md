# RERO+ developer resources

Reference documentation for the contributors of the [RERO+][rero] projects: how to set up a development environment, how the team works, and the conventions shared by our [Invenio][invenio] applications and libraries.

Most of what follows applies to **every RERO+ project**. Where a page documents one project only, it says so at the top; where a convention has per-project variations, they are listed side by side.

Each page is meant to be short and current. When a topic is better documented in the code itself — circulation state charts, end-to-end tests — this repository points there rather than duplicating it.

## The projects

| | Repositories | Shape |
| --- | --- | --- |
| **Applications** | [rero-ils], [sonar], [rero-mef] | Invenio instances: `uv`, `poe bootstrap`/`setup`/`server`, Docker services |
| **Python libraries** | [rero-invenio-base], [rero-invenio-files], [rero-invenio-thumbnails], [flask-wiki] | published on PyPI, no instance to run: `uv sync` and `poe run_tests` |
| **Angular** | [ng-core], [rero-ils-ui], [sonar-ui] | published on npm, installed into an instance's static folder |

They share the same tooling (`uv`, `poe`, `ruff`), the same branch model, the same release automation and the same translation loop — so almost everything on this site applies to all of them.

RERO+ also maintains [invenio-sip2], which lives under the `inveniosoftware-contrib` organisation and follows the upstream Invenio conventions rather than ours.

## New here?

1. [Set up a development environment](setup/dev-installation.md)
2. [Coding recommendations](coding/recommendations.md) — linting, imports, editor settings
3. [The Invenio modules our applications are built on](coding/invenio-modules.md)
4. [Git workflow](contributing/git-workflow.md) and [pull requests](contributing/pull-requests.md)

## Setup

* [Development environment](setup/dev-installation.md) — install and run an application
* [uv and poe](setup/uv.md) — the Python and task tooling used in every project
* [Node versions (nvm)](setup/nvm.md)
* [Integrating the front-end](setup/ui-integration.md) — `ng-core` into `rero-ils-ui`/`sonar-ui`, and those into an application

## Contributing

* [Git workflow](contributing/git-workflow.md) — branches, deployments, contributor flow
* [Pull requests and code review](contributing/pull-requests.md) — when a human review is needed, and what a reviewer looks at
* [Publishing a release](contributing/releases.md) — automated with semantic-release, Python and Angular flavours

## Coding

* [Recommendations](coding/recommendations.md) — ruff, eslint, imports, typing, serialization
* [The Invenio stack](coding/invenio-modules.md) — which module owns what, and where its documentation is
* [Editor configuration](coding/editor-configuration.md) — commit message template and Conventional Commits cheatsheet

## Data model

* [JSON schema guidelines](data-model/jsonschema.md) — how to write a schema for a RERO+ application
* [Checklist for a new field](data-model/new-field-checklist.md)
* [Elasticsearch](data-model/elasticsearch.md) — mappings, indexing, CLI
* [Database migrations](data-model/database-migrations.md) — Alembic
* [Resource relations](data-model/resource-relations.md) — what points to what *(RERO ILS)*
* [Circulation](data-model/circulation.md) — loan and item state charts *(RERO ILS)*
* [Reserving a range of PIDs](data-model/pid-reservation.md) *(RERO ILS)*
* [Importing a MARCXML record](data-model/marcxml-import.md) *(RERO ILS)*

## Interface

* [Layout charter](interface/layout-charter.md) — buttons, links, form design *(RERO ILS)*
* [Per-organisation customization](interface/organisation-customization.md) *(RERO ILS)*

## Permissions

* [Permissions policy](permissions/policy.md) — identities, needs, policies and generators
* [Users, roles and actions](permissions/users-and-roles.md)
* [Access tokens](permissions/access-tokens.md)

## Tests

* [Backend tests](tests/backend-tests.md) — pytest and the `poe` tasks
* [End-to-end tests](tests/e2e-tests.md) — Playwright *(RERO ILS)*
* [Manual QA protocol](tests/qa-protocol.md) — user acceptance testing, in French *(RERO ILS)*
* [Test fixture data](tests/test-fixtures.md) *(RERO ILS)*

## Translations

* [How translations work](translations/overview.md) — extraction, the `translations` branch, Weblate
* [Translations workflow](translations/workflow.md) — day to day, and at release time
* [Weblate configuration](translations/weblate-configuration.md) — component settings, traps and troubleshooting

## Contributing to this documentation

Add scripts, tools, examples and explanations — but keep them **specific to RERO+**. Generic documentation about a third-party tool belongs in that tool's own documentation, and goes stale here.

Prefer writing a page that holds for every project, and flag the exceptions, rather than writing it for one project only. If a page really is project-specific, say so in a note under its title.

[rero]: https://github.com/rero
[invenio]: https://invenio.readthedocs.io
[rero-ils]: https://github.com/rero/rero-ils
[sonar]: https://github.com/rero/sonar
[rero-mef]: https://github.com/rero/rero-mef
[rero-invenio-base]: https://github.com/rero/rero-invenio-base
[rero-invenio-files]: https://github.com/rero/rero-invenio-files
[rero-invenio-thumbnails]: https://github.com/rero/rero-invenio-thumbnails
[invenio-sip2]: https://github.com/inveniosoftware-contrib/invenio-sip2
[flask-wiki]: https://github.com/rero/flask-wiki
[ng-core]: https://github.com/rero/ng-core
[rero-ils-ui]: https://github.com/rero/rero-ils-ui
[sonar-ui]: https://github.com/rero/sonar-ui
