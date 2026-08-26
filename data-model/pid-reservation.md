# Reserving a range of PIDs

> [!NOTE]
> This page is specific to **RERO ILS**. The underlying PID statuses come from `invenio-pidstore` and apply everywhere; the CLI command does not.

Before loading a batch of records, you can reserve the PIDs they will use. The reserved PIDs get the `RESERVED` status, so nothing else can mint them in the meantime.

```bash
uv run invenio reroils utils reserve_pid_range --help
```

| Option | |
| --- | --- |
| `-t`, `--pid_type` | PID type of the resource, as configured in `config.py` (e.g. `itm` for items) |
| `-n`, `--records_number` | number of PIDs to reserve |
| `-u`, `--unused` | also set the status of the unused PIDs (the gaps) to `NEW` |

## Examples

Reserve 100 PIDs to load patrons:

```bash
uv run invenio reroils utils reserve_pid_range -t ptrn -n 100
```

Reserve 2 PIDs to load organisations, and set the unused gaps to `NEW`:

```bash
uv run invenio reroils utils reserve_pid_range -t org -n 2 -u
```

## PID statuses

| Status | Meaning |
| --- | --- |
| `NEW` | minted, not registered with the provider |
| `RESERVED` | reserved for a future record, not yet registered |
| `REGISTERED` | registered, resolves to a record |
| `REDIRECTED` | redirected to another PID |
| `DELETED` | deleted or deactivated |
