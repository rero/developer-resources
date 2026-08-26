# Test fixture data

> [!NOTE]
> This page is specific to **RERO ILS**. For the general shape of a test suite, see [backend tests](backend-tests.md).

The tests do not use the fixtures of the public demo site (`rero-ils/data/`). They have their own, smaller and stable set in **`rero-ils/tests/data/`**:

| File | Contains |
| --- | --- |
| `data.json` | the core fixtures: organisations, libraries, locations, item types, patron types, circulation policies, patrons, documents, items, holdings |
| `documents.json` | documents used by the metadata tests |
| `acquisition.json` | vendors, budgets, accounts, orders, receipts |
| `holdings.json`, `local_fields.json` | serial holdings and local fields |
| `mef.json`, `apisources.yml` | entity (MEF) responses used by the mocks |
| `migration.xml`, `xml/` | MARCXML records for the import tests |
| `policies/`, `help/` | circulation policies and wiki pages |

They are loaded by the fixtures declared in `tests/conftest.py` and `tests/fixtures/`; a test almost never reads these files directly. See [backend tests](backend-tests.md).

A visual overview of how this data is structured is in [data-for-tests.pdf](data-for-tests.pdf).

> [!IMPORTANT]
> Changing a file in `tests/data/` affects the whole suite. Prefer adding a record to modifying an existing one, and mention the change explicitly when you [open the PR](../contributing/pull-requests.md).
