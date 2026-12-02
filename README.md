# Historical LastDB sample records

This corpus preserves synthetic rows and schema identities from the May 2026
registry. Apps now declare their own schemas in `lastdb-app.json` at the
signed source revision. Start with the [LastDB app API](https://github.com/EdgeVector/lastdb/blob/main/docs/app-api.md) and [LastDB schema types and advice](https://github.com/EdgeVector/lastdb/blob/main/schema_service/README.md).

The hosted Schema Service and its `/v1/snapshot` endpoint are retired.
Sample identities describe the historical definitions only. Check the
fields and keys against your app's schema before using a row.

- `manifest.json` records the schema identities, row counts and generation metadata.
- `samples/<descriptive_name>.json` contains generated rows with no real user data.
- `tools/validate-format.py` checks the retained files and manifest offline.
- `tools/generate.ts` and `tools/validate.ts` preserve the original snapshot tooling.

## Consuming the samples

```bash
# Direct read — the URL is stable
curl -sSL https://raw.githubusercontent.com/EdgeVector/canonical-samples/main/samples/Message.json | jq .

# Or check out the repo
git clone https://github.com/EdgeVector/canonical-samples.git
cat canonical-samples/samples/Recipe.json
```

## Validation

```bash
python3 tools/validate-format.py
```

This checks the retained data and manifest. Current live schema type validation
requires current published definitions and is not claimed by this check.

## Historical generation

Regeneration is on-demand. There is no cron, no webhook, no auto-update.
The retained generator targets the retired snapshot API. A future regeneration
must first bind its inputs to current published schema definitions and update
the generator. Keep this corpus unchanged until that work is accepted.

See [CONTRIBUTING.md](CONTRIBUTING.md) for the full contribution flow.

## License

Apache-2.0. See [LICENSE](LICENSE).
