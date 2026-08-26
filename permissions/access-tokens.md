# Access tokens

A personal OAuth token lets an external system call the API on behalf of a user. `invenio-oauth2server` provides it in every RERO+ application; in RERO ILS it is used to POST MARCXML documents through the document API — see [importing MARCXML records](../data-model/marcxml-import.md).

## Create a token

RERO ILS wraps it in its own command, which additionally accepts a chosen token value:

```bash
# let the server generate the token
uv run invenio reroils utils token-create -n <name> -u <user-email>

# or impose its value
uv run invenio reroils utils token-create -n <name> -u <user-email> -t <access-token>
```

| Option | |
| --- | --- |
| `-n`, `--name` | name of the token (required) |
| `-u`, `--user` | user ID or email (required) |
| `-s`, `--scope` | OAuth scope, repeatable |
| `-i`, `--internal` | mark the token as internal |
| `-t`, `--access_token` | impose the token value instead of generating one |

The plain `invenio-oauth2server` commands work in every project:

```bash
uv run invenio tokens create -n <name> -u <user-email>
uv run invenio tokens delete -n <name> -u <user-email>
```

> [!WARNING]
> A token grants the permissions of its user. Treat it as a password: never commit it, and prefer a dedicated account with the narrowest role that does the job.

## Use a token

```bash
curl -H "Authorization: Bearer <access-token>" https://localhost:5000/api/documents/
```

## See also

* [Users, roles and actions](users-and-roles.md)
* [Permissions policy](policy.md)
