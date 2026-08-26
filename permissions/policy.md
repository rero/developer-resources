# Permissions policy

The first half of this page — identities, needs, policies and generators — is the Invenio permission model, and holds for any RERO+ application. The examples come from **RERO ILS**, which has the most elaborate implementation.

RERO ILS originally restricted actions to **roles**. It now restricts them to **actions**, through the `Policy` mechanism of `invenio-records-permissions`.

* finer-grained permissions, and customisable per installation;
* built on the native Flask notions (`Permission`, `Need`);
* compatible with a future migration to `invenio-records-resources`.

The "librarian" and "system librarian" roles were replaced by a set of professional roles — see [users and roles](users-and-roles.md) for the current list (`pro_read_only`, `pro_catalog_manager`, `pro_circulation_manager`, …).

## Identity

Flask exposes the `Identity` of the current user (`flask.g.identity`). Its `provides` attribute holds the set of `Need` this identity carries.

A `Permission` is validated when the intersection between the `Need` it requires and the `Need` the identity provides is **not empty**.

> [!IMPORTANT]
> It is therefore an **OR** condition. There is no way, with Flask permissions, to require two `Need` *together*.

Anonymous:

```python
>>> from flask import g
>>> g.identity
<AnonymousIdentity provides={
    Need(method='system_role', value='any_user')
}>
```

Logged in:

```python
>>> login_user(patron_martigny.user)
>>> g.identity
<Identity id="1" provides={
    Need(method='system_role', value='any_user'),
    Need(method='system_role', value='authenticated_user'),
    Need(method='id', value=1)
}>
```

Invenio already fills the identity with the `Need` derived from the user id and their roles (`Need(method='role', value='patron')`). Any other `Need` can be added through the Flask-Principal signal:

```python
from flask_principal import identity_loaded

@identity_loaded.connect
def on_identity_loaded(sender, identity):
    user = load_custom_data(current_user)
    if user.has_blue_eyes:
        identity.provides.add(Need('eye-color', 'blue'))
    identity.provides.add(Need('age', user.age))
```

This is how RERO ILS injects `OrganisationNeed`, `LibraryNeed` and `OwnerNeed`, which the generators below rely on.

## Policy and generators

A `Policy` lists the actions that can be performed on a resource, and who can perform them. Actions are named `can_<action>`; each is a list of `Generator`.

Base class in `rero_ils/modules/permissions.py`, where **everything is denied by default**:

```python
class RecordPermissionPolicy(_RecordPermissionPolicy):
    can_search = [Disable()]
    can_read = [Disable()]
    can_create = [Disable()]
    can_update = [Disable()]
    can_delete = [Disable()]
    can_read_files = [Disable()]
    can_update_files = [Disable()]
```

Each resource implements its own policy in `<module>/permissions.py`:

```python
class ItemPermissionPolicy(RecordPermissionPolicy):
    can_search = [AllowedByAction(search_action)]
    can_read = [AllowedByAction(read_action)]
    can_create = [AllowedByActionRestrictByManageableLibrary(create_action)]
    can_update = [AllowedByActionRestrictByManageableLibrary(update_action)]
    can_delete = [AllowedByActionRestrictByManageableLibrary(delete_action)]
```

A `Generator` may implement three methods:

* `needs()` — the `Need` that grant access. An empty list means **denied** (empty intersection). One matching `Need` is enough: **OR**.
* `excludes()` — the `Need` that deny access. A single match denies, and **`excludes` always wins over `needs`**.
* `query_filter()` — restricts what a search returns.

### The generators of RERO ILS

| Generator | Grants the action when… |
| --- | --- |
| `AllowedByAction` | the user has the `ActionNeed` |
| `AllowedByActionRestrictByOrganisation` | …and the record belongs to their organisation |
| `AllowedByActionRestrictByManageableLibrary` | …and the record belongs to a library they manage |
| `AllowedByActionRestrictByOwnerOrOrganisation` | …and, for a patron, the record is their own; for a librarian, it belongs to their organisation |
| `DisallowedIfRollovered` | denies on a rollovered acquisition record |
| `DisallowedByOrderStatus` | denies depending on the status of the order |

The restricting ones follow the same pattern: check the `Need` derived from the record, and return an empty list — hence *denied* — if the identity does not provide it.

```python
class AllowedByActionRestrictByOrganisation(AllowedByAction):
    """Allow if the user and the record have the same organisation."""

    def needs(self, record=None, *args, **kwargs):
        if record:
            required_need = OrganisationNeed(record.organisation_pid)
            if required_need not in g.identity.provides:
                return []
        return super().needs(record, **kwargs)
```

This only works because `OrganisationNeed` is added to the identity at login — without it, the generator would always deny.

## ActionNeed and the role ⇄ action link

Flask-Principal provides `ActionNeed`, a `Need` subclass. Invenio links a role (or a user) to an `ActionNeed` and stores the relation in the database, through `invenio-access`. So one can state that **RoleA** has access to the **ReadResourceX** action, that **User#1** does not, and so on.

In RERO ILS:

* each resource implements at least the five CRUD actions: `search`, `read`, `create`, `update`, `delete`;
* the role ⇄ action links are created during `poe setup`, by `rero_ils/modules/cli/fixtures.py`.

See [users and roles](users-and-roles.md) for the `invenio access` commands.

## What the interface sees

The professional interface never re-implements the rules: it asks the API.

| Route | Returns |
| --- | --- |
| `/api/permissions/<route_name>` | `list` and `create` for a resource |
| `/api/permissions/<route_name>/<record_pid>` | plus `read`, `update`, `delete` for that record |
| `/api/permissions/by_role?role=<role>` | all the permissions of one or more roles (`role=all` for every role) |
| `/api/permissions/by_patron/<patron_pid>` | all the permissions of one patron |

The answer is computed from the same policies, so the buttons the UI displays and what the API actually authorises cannot drift apart.
