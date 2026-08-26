# Elasticsearch

`rero-ils`, `sonar` and `rero-mef` all index every resource in **Elasticsearch 7** and serve their searches, facets and sort options from it. PostgreSQL stays the source of truth; Elasticsearch is a derived, rebuildable index.

The development stack starts it with `docker compose up -d` — see [dev installation](../setup/dev-installation.md). `rero-ils` builds a custom image (`docker/elasticsearch/`, ES 7.10.2 with the ICU plugin) because its analysers need it.

> [!NOTE]
> Invenio supports OpenSearch as well, and we are expected to migrate at some point. Until then, every application pins `invenio-search[elasticsearch7]` in its `pyproject.toml`, which in turn pins `urllib3` — hence the `pip-audit` exceptions listed at the top of `scripts/test`.

## Vocabulary

| Term | Meaning |
| --- | --- |
| **index** | a collection of documents, roughly a SQL table |
| **document** | one indexed record, roughly a SQL row |
| **field** | one entry of a document |
| **alias** | a stable name pointing to one or more real indices — always search through the alias, never the versioned index name |
| **mapping** | the declaration of how each field is stored, indexed and analysed |
| **analyzer** | turns a text value into a stream of tokens (`char_filter` → `tokenizer` → `token filter`) |
| **query** | a search that ranks results by score |
| **filter** | a boolean condition, no scoring, cacheable |
| **aggregation** | what the interface exposes as facets |

## Where the mappings live

Each module ships its own mapping, declared through an entry point in `pyproject.toml`:

```toml
[project.entry-points."invenio_search.mappings"]
documents = "rero_ils.modules.documents.mappings"
items = "rero_ils.modules.items.mappings"
...
```

The file itself lives at `<package>/.../<resource>/mappings/v7/<index>/<resource>-v0.0.1.json`, where `v7` is the Elasticsearch major version. It declares both the analysis settings and the field mapping:

```json
{
  "settings": {
    "analysis": {
      "analyzer": {
        "autocomplete": {
          "type": "custom",
          "tokenizer": "standard",
          "filter": ["lowercase", "icu_normalizer", "icu_folding",
                     "french_elision", "italian_elision", "edge_ngram_filter"]
        }
      }
    }
  },
  "mappings": {
    "date_detection": false,
    "numeric_detection": false,
    "properties": {
      "pid": {"type": "keyword"},
      "organisation_pid": {"type": "keyword"}
    }
  }
}
```

Rules of thumb when touching a mapping:

* `keyword` for anything filtered, faceted or sorted on; `text` for anything searched in full text.
* Keep the mapping in sync with the JSON schema — in particular, a field whose schema sets a `maxLength` should have a coherent [`ignore_above`](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/ignore-above.html).
* A mapping change is **not** applied to an existing index: the index has to be recreated and the records reindexed.

See the [checklist for a new field](new-field-checklist.md).

## Command line

```bash
uv run invenio index --help

uv run invenio index init             # create the indices and put the mappings
uv run invenio index destroy          # delete all the indices
uv run invenio index list             # list the indices
uv run invenio index queue init       # initialise the indexing queue
uv run invenio index reindex          # push all the records to the indexing queue
uv run invenio index run              # consume the queue and index
uv run invenio index update_mapping   # update the mapping of an existing alias
```

Applications often wrap these in their own namespace — in `rero-ils`, `invenio reroils index` adds a few commands, and `uv run invenio reroils utils dump_search_mappings` dumps the mappings actually in use, which is handy to check what really landed in the cluster.

Reindexing everything, in practice:

```bash
uv run invenio index destroy --yes-i-know
uv run invenio index init
uv run invenio index reindex --yes-i-know
uv run invenio index run
```

## Poking at the cluster

The container exposes the HTTP API on port 9200:

```bash
curl http://localhost:9200/_cat/indices?v            # indices, doc counts, sizes
curl http://localhost:9200/_cat/aliases?v            # aliases
curl http://localhost:9200/documents/_mapping        # mapping actually applied
curl http://localhost:9200/documents/_search?q=pid:1 # raw query
```

## References

1. [Elasticsearch 7.10 documentation](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/index.html)
2. [invenio-search](https://invenio-search.readthedocs.io)
