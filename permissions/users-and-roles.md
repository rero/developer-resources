# Users, roles and actions

Three Invenio modules manage users, roles and permissions. They are dependencies of every RERO+ application, so these commands work the same in `rero-ils`, `sonar` and `rero-mef` — run them inside the project environment (`uv run …`, or directly if the venv is activated).

What each application builds on top of them — the `Policy`/`Generator` layer that actually decides who can do what on a record — is described in [the permissions policy](policy.md).

## invenio-accounts — users

```bash
uv run invenio users create -a software@rero.ch --password <password>
uv run invenio users activate software@rero.ch
uv run invenio users deactivate software@rero.ch
```

`-a` activates the account directly, skipping the confirmation email.

## invenio-access — roles and actions

### Roles

Each application defines its own. In RERO ILS the professional roles are in `rero_ils/modules/users/models.py`:

| Role | |
| --- | --- |
| `patron` | end user |
| `pro_read_only` | professional, read only |
| `pro_acquisition_manager` | |
| `pro_catalog_manager` | |
| `pro_circulation_manager` | |
| `pro_library_administrator` | |
| `pro_user_manager` | |
| `pro_entity_manager` | |
| `pro_statistic_manager` | |
| `pro_full_permissions` | all the librarian roles at once |

```bash
uv run invenio roles create -d "description" <role_name>
uv run invenio roles remove <user> <role_name>
uv run invenio roles add <user> <role_name>
```

### Actions

```bash
uv run invenio access list                       # all the registered actions
uv run invenio access show -e <user>             # actions assigned to a user
uv run invenio access show -r <role>             # actions assigned to a role
uv run invenio access allow <action> role <role>
uv run invenio access allow <action> user <user>
uv run invenio access deny <action> role <role>
uv run invenio access remove role|user|global <action> …
```

The link between roles and actions is created during `poe setup`, by `rero_ils/modules/cli/fixtures.py`.

## invenio-admin — the administration interface

Available at <https://localhost:5000/admin>. It exposes the raw Invenio models (users, roles, OAuth tokens, …) and is a development tool, not a librarian interface — the professional interface is at `/professional/`.

## See also

* [Permissions policy](policy.md)
* [Access tokens](access-tokens.md)
