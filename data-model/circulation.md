# Circulation

> [!NOTE]
> This page is specific to **RERO ILS**: circulation exists in no other RERO+ application.

Circulation — requests, checkouts, checkins, transits — is built on top of [`invenio-circulation`], which RERO ILS extends heavily in `rero_ils/modules/loans/` and `rero_ils/modules/items/`.

Two state charts govern it: one for the **item**, one for the **loan**.

## Reference documentation

The circulation reference lives with the code, next to the diagrams it describes:

* [`doc/circulation/README.md`][doc] — the loan state chart, every state and every action, with their parameters
* [`doc/circulation/actions.md`][actions] — detail of each action of the module
* [`doc/circulation/scenarios.md`][scenarios] — the actions composed into complete scenarios; these are the scenarios the [E2E tests](../tests/e2e-tests.md) reproduce
* [`doc/circulation/circulation_item_statechart.pdf`][itemchart] — the item state chart ([graffle source][graffle])

The `.svg`/`.png` diagrams are generated from the `.dot` sources with `make` in `doc/circulation/`.

## Implementation

| | |
| --- | --- |
| Loan resource and transitions | `rero_ils/modules/loans/` |
| Item side of the circulation actions | `rero_ils/modules/items/api/circulation.py` |
| Circulation policies | `rero_ils/modules/circ_policies/` |
| Professional interface | `rero-ils-ui`, `admin` project |

[`invenio-circulation`]: https://github.com/inveniosoftware/invenio-circulation
[doc]: https://github.com/rero/rero-ils/blob/staging/doc/circulation/README.md
[actions]: https://github.com/rero/rero-ils/blob/staging/doc/circulation/actions.md
[scenarios]: https://github.com/rero/rero-ils/blob/staging/doc/circulation/scenarios.md
[itemchart]: https://github.com/rero/rero-ils/blob/staging/doc/circulation/circulation_item_statechart.pdf
[graffle]: https://github.com/rero/rero-ils/blob/staging/doc/circulation/circulation_item_statechart.graffle
