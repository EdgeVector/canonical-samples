# Contributing to the historical sample corpus

Keep the sample rows and recorded schema identities intact. The generator
and TypeScript validator depend on a retired service endpoint. Do not send
credentials or attempt to regenerate the corpus against that endpoint.

Use the offline format check that CI runs.

```sh
python3 tools/validate-format.py
```

The check covers JSON syntax, duplicate fields, manifest identities,
row counts and sample membership. Compatibility with a current app
requires comparison with the app's schema at its signed revision.

For future regeneration, propose an explicit schema source and an updated
generator before changing samples. See [LastDB schema types and advice](https://github.com/EdgeVector/lastdb/blob/main/schema_service/README.md).

## Anonymization

Use synthetic records only. Format checks cannot detect personal data.
If a sample appears to contain real data, report its location without
repeating the sensitive values.

## License

By contributing you agree to license your contribution under Apache-2.0
(see [LICENSE](LICENSE)).
