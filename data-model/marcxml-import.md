# Importing a MARCXML record through the API

> [!NOTE]
> This page is specific to **RERO ILS**.

The document API accepts MARCXML, which is how external tools (EZPUMP, for instance) push records into RERO ILS. Authentication goes through an [access token](../permissions/access-tokens.md).

Assuming the record is in `document.xml`:

```bash
curl -k -L \
  -H "Authorization: Bearer <access-token>" \
  -H "Content-Type: application/marcxml+xml" \
  --data-binary "@./document.xml" \
  -X POST https://localhost:5000/api/documents/
```

`-k` skips the certificate check, which is needed against the self-signed certificate of a development server — drop it everywhere else.
