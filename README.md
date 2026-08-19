# Developer Resources

This documentation project serves as a starting point and reference for contributors of RERO+ projects. It summarizes technologies and modules used to develop and create an [Invenio application][1], and more specifically a [RERO ILS application][2].

Feel free to add:

* scripts and tools
* documentation about each technology
* examples
* etc.

[1]: https://invenio.readthedocs.io
[2]: https://github.com/rero/rero-ils

## Getting started

New to RERO+ development? Start here:

* [RERO ILS development environment installation](rero-instances/rero-ils/dev_installation.md)
* [Coding recommendations](coding/recommendations.md)
* [Git workflow](git-github/workflow.md) and [pull requests and code review](git-github/pull-requests.md)

## Coding

* [General recommendations](coding/recommendations.md): imports, typing, serialization, etc.
* [Editor configuration](coding/editor-configurations.md): commit message template, etc.
* [RERO ILS debugging specifics](coding/rero-ils-debug-specifics.md)

## Git & GitHub

* [Git workflow](git-github/workflow.md): branches, deployments, contributor flow
* [Pull requests and code review](git-github/pull-requests.md): workflow, when a
  human review is needed, what a reviewer looks at
* [How to publish a release](rero-instances/release-publication.md) (automated with semantic-release)

## RERO projects and instances

* [Development environment installation (RERO ILS)](rero-instances/rero-ils/dev_installation.md)
* [uv](rero-instances/uv.md): Python packaging and environment manager used across projects
* [Docker](rero-instances/docker.md)
* [`russian_dolls`](https://github.com/rero/rero-ils/blob/staging/scripts/russian_dolls): to install `ng-core` in `rero-ils-ui` and `rero-ils-ui` in `rero-ils`

### ng-core

* [How to check result from ng-core into RERO ILS](rero-instances/ng-core/ng-core-integration.md)

### RERO ILS UI

* [UI integration](rero-instances/rero-ils-ui/ui-integration.md): how to integrate UI in RERO ILS
* [Migrate from a NodeJS version to another](interface/nvm.md#migration)

## Data

* [Data graph generation](data/data-graph-generation.md): generate a graph to
  visualize the data structure
* [Resource relations](data/resource-relations.md)

### Data model

* [Jsonschema](data/jsonschema.md): how to write a jsonschema for RERO+ apps
* [Checklist](data/data-model-checklist.md) for implementing a new field in the data model

### Database

All database stuff.

* [`invenio-db` module](data/invenio-db.md)
* [`invenio-pidstore` module](data/invenio-pidstore.md)
* [`invenio-records` module](data/invenio-records.md)
* [Sqlalchemy](data/sqlalchemy.md)
  * examples: [data/examples/](data/examples/)
* [PID reservation (CLI)](data/pid-reservation.md)
* [POST MARCXML via CURL and access token](data/post-marcxml-curl.md)

### Indexing

* [Elasticsearch](data/elasticsearch.md)
* [`invenio-indexer` module](data/invenio-indexer.md)
* [`invenio-records-rest` module](data/invenio-records-rest.md)
* [`invenio-search` module](data/invenio-search.md)

## Interface

* [invenio-assets](interface/invenio-assets.md)
* [invenio-theme](interface/invenio-theme.md)
* [invenio-records-ui](interface/invenio-records-ui.md)
* [invenio-search-ui](interface/invenio-search-ui.md)
* [nvm](interface/nvm.md)
* [Layout charter](interface/layout-charter.md)
* [Layout for document views (textual representation)](interface/layout-document-views.md)
* [Organisation views layout customization](interface/org-layout-customization.md)

## Circulation

* [RERO ILS circulation module](circulation/circulation-module.md) (built on top of `invenio-circulation`)

## Permissions

* [Permissions policy](permissions/policy.md)
* [invenio-user-management](permissions/invenio-user.md)
* [Generate an access token](permissions/generate_oauth_token.md)

## Tests

* [pytest](tests/pytest.md)
* [cypress](tests/cypress.md)
* [Manual QA protocol (user acceptance testing)](tests/qa.md)
* RERO ILS [data for tests](tests/data-for-test.md)
* [Load testing](tests/load-testing/load-testing.md)
  * [Results example](tests/load-testing/ils-test-tests-result.md)

## Translation

* [How translations work](translations/translations-overview.md): extraction,
  the `translations` branch, Weblate
* [Translations workflow](translations/translations-workflow.md): what to do day
  to day, and at release time
* [Weblate configuration](translations/weblate-configuration.md): component
  settings, traps and troubleshooting
