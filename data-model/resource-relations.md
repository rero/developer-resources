# Resource relations

> [!NOTE]
> This page is specific to **RERO ILS**.

Which RERO ILS resource points to which. A relation is a `{"$ref": "https://…/api/<resource>/<pid>"}` link declared in the JSON schema of the resource; **bold** means the schema declares it as required. Almost every link targets `https://bib.rero.ch`; the entity links of a document are the exception and may point at `https://mef.rero.ch`.

The generated chart is in the code: [`doc/reroils_resources.svg`][chart] (regenerate it with `make` in `doc/`).

| Resource | Points to |
| --- | --- |
| `acq_accounts` | **budgets**, **libraries**, organisations, acq_accounts *(parent account)* |
| `acq_order_lines` | **acq_accounts**, **acq_orders**, **documents**, libraries, organisations |
| `acq_orders` | **vendors**, **libraries**, organisations, acq_orders |
| `acq_receipt_lines` | **acq_receipts**, acq_order_lines, libraries, organisations |
| `acq_receipts` | **acq_orders**, acq_accounts, libraries, organisations |
| `budgets` | organisations |
| `circ_policies` | **organisations**, libraries, patron_types, item_types |
| `collections` | **organisations**, **libraries**, items |
| `documents` | documents *(see below)*, local_entities, and remote MEF entities |
| `files` | **documents**, **libraries** |
| `holdings` | **organisations**, **libraries**, **locations**, **documents**, **item_types** *(`circulation_category`)*, vendors |
| `ill_requests` | **patrons**, **locations** *(`pickup_location`)*, documents |
| `items` | **organisations**, **libraries**, **documents**, **item_types** *(`type`)*, locations, holdings |
| `item_types` | **organisations** |
| `libraries` | **organisations** |
| `loans` | documents, items, organisations, patrons |
| `local_fields` | organisations, and a `parent` that is a document, an item or a holding |
| `locations` | **libraries**, locations |
| `notifications` | loans, items, acq_orders |
| `patrons` | libraries, patron_types, patron_transactions |
| `patron_types` | **organisations**, libraries |
| `patron_transactions` | **patrons**, libraries, loans, notifications, organisations |
| `patron_transaction_events` | **patron_transactions** *(`parent`)*, libraries, patrons |
| `stats_cfg` | **libraries** |
| `templates` | **organisations**, patrons *(`creator`)* |
| `vendors` | **organisations** |

`organisations`, `local_entities`, `remote_entities`, `stats` and `operation_logs` declare no outgoing `$ref` at all.

### How a document links out

A document points to **other documents** through its relation fields, each one a `{"$ref": "https://bib.rero.ch/api/documents/<pid>"}` — or a free-text label instead, since the schema accepts `oneOf` the two:

`partOf` *(host document)*, `supplement`, `supplementTo`, `otherEdition`, `otherPhysicalFormat`, `issuedWith`, `precededBy`, `succeededBy`, `relatedTo`, `hasReproduction`, `reproductionOf`.

It points to **entities** — agents, concepts, places — through `contribution`, `subjects` and `genreForm`. Those links take one of two forms, and the schema pattern accepts both:

* a **local** entity: `https://bib.rero.ch/api/local_entities/<pid>`;
* a **remote** MEF entity: `https://mef.rero.ch/api/{agents,concepts,places}/{gnd,idref,rero}/<id>` — a different host, resolved through [rero-mef](https://github.com/rero/rero-mef).

Each of these fields also accepts a plain local value instead of a link, for the cases where no entity exists.

## Notes

* A `patron` is not a `user`: `patrons` carries the library-side data and points to a `user_id`; the account itself lives in `invenio-accounts`. See [users and roles](../permissions/users-and-roles.md).
* Most resources carry an `organisation` link, directly or through their library. That link is what [`RestrictedByOrganisation`](../permissions/policy.md) filters on.
* **The table above is not what protects a record from deletion.** Nothing derives the guard from the `$ref` graph: each resource declares its own links explicitly, in `get_links_to_me()` and `reasons_not_to_delete()`. See [deletion is guarded per resource](#deletion-is-guarded-per-resource).
* The `parent` pattern of `local_fields` is written `^https://bib.rero.ch/api/documents|items|holdings/.*?$`. The alternation is not grouped, so as a regex it is looser than intended — read it as the *intent* (document, item or holding), not as the constraint actually enforced.

## Deletion is guarded per resource

`IlsRecord.delete()` refuses to run when `can_delete` is false, and `can_delete` is derived from `reasons_not_to_delete()`. But **the base implementation in `rero_ils/modules/api.py` returns an empty dict** — no reason, therefore deletable:

```python
def get_links_to_me(self, get_pids=False):
    return {}

def reasons_not_to_delete(self):
    return {}

@property
def can_delete(self):
    reasons = self.reasons_not_to_delete()
    return len(reasons) == 0, reasons
```

So the protection exists **only where a resource overrides these methods**, and each override is hand-written: it runs explicit Elasticsearch queries against the resources known to point back. `Library.get_links_to_me()`, for instance, queries locations, patrons, acquisition receipts, statistics configurations and migrations one by one.

About twenty resources implement it — the acquisition ones, `items`, `holdings`, `documents`, `libraries`, `locations`, `organisations`, `patrons`, `patron_types`, `item_types`, `circ_policies`, `vendors`, `entities`, `patron_transactions`, `stats_cfg`. Those that do **not** — `collections`, `ill_requests`, `loans`, `local_fields`, `notifications`, `patron_transaction_events`, `operation_logs`, `stats` — inherit the permissive base and can be deleted whatever points at them.

The result is surfaced to the interface by `/api/permissions/<route>/<pid>`, which returns both `delete.can` and the `delete.reasons` — that is how the professional interface greys out a delete button and explains why.

> [!WARNING]
> Adding a `$ref` to the table above does **not** create a deletion guard. If your new link must prevent the deletion of its target, add it to that target's `get_links_to_me()` yourself.
>
> [!NOTE]
> `uv run invenio reroils utils check_pid_dependencies` is unrelated to any of this: it is a **fixture linter**. It reads `data/pid_dependencies_big.json` and checks the JSON files of the `data/` directory for dangling `$ref` PIDs, before they are loaded. It is called by `scripts/create_csvs`, never against a live database.

## Regenerating this table

The links are declared in the JSON schemas, sub-schemas included — which is why a quick look at `<resource>-v0.0.1.json` alone is misleading, most of a document's links live in its `document_*` sub-schemas. To list them all:

```bash
cd rero-ils
for d in $(find rero_ils -type d -name jsonschemas | sort); do
  echo -n "$(echo $d | sed 's|rero_ils/modules/||; s|/jsonschemas||') -> "
  grep -rhoE 'https://(bib|mef)\.rero\.ch/api/[a-z_]+' "$d" | sort -u | tr '\n' ' '
  echo
done
```

[chart]: https://github.com/rero/rero-ils/blob/staging/doc/reroils_resources.svg
