# Checklist: adding a field to the data model

A field is never only a schema change. Going through this list saves a round of review — and a data migration. It is written for the Invenio applications (`rero-ils`, `sonar`, `rero-mef`); not every step applies to every project.

## Data model

1. **JSON schema** — add the property, following the [JSON schema guidelines](jsonschema.md): order of the keywords, title, `minLength`/`maxLength`, `minItems`, `form` options.
2. **Elasticsearch mapping** — add the field to the mapping of the resource, with a type coherent with how it is queried (`keyword` to filter/facet/sort, `text` to search). See [Elasticsearch](elasticsearch.md).
3. **Alembic revision** — only if a SQL model changed. See [database migrations](database-migrations.md).
4. **Data migration** — if existing records must be rewritten or reindexed, prepare the script now: it is applied at [release time](../contributing/releases.md).

## Code

5. **Transformation code** — if the field comes from an external source: the `dojson` transformations, and the MARC21 import (`rero_ils/modules/imports/` in RERO ILS).
6. **Serializers** — the field must reach the API responses and the exports.
7. **Facets and sort options** — if it is searchable, declare the aggregation and its filter.

## Interface

8. **Editor** — check the generated form: label, order, help, placeholder.
9. **Views** — public detailed view, brief view, professional views.

## Tests and data

10. **Unit and API tests** — a new field with no test is a field nobody will dare change later.
11. **Fixtures** — `tests/data/` for the tests, and `data/` for the demo site. See [test fixtures](../tests/test-fixtures.md).

## Translations

12. Nothing to commit: the strings of the schema are extracted every night and reach Weblate on their own. Just make sure the titles and descriptions are written in English and are translatable. See [how translations work](../translations/overview.md).
