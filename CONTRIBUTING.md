# Contributing

Considerate contributions welcome. Here's how it all fits together today:

- [`spec-core.yaml`](spec-core.yaml) the set of operation ids that make it into the core. Used as an allow-list filter for over the full s3 api spec
- [`spec-bucket-management.yaml`](spec-bucket-management.yaml) same but for the extention for creating and deleting buckets
- [`spec.md`](spec.md) A single prose spec definition for core and all extentensions
- [`decisions/`](decisions/README.md) why each element is in, as an append-only log
- [`docs/`](docs/index.md) implementation details, one page per operation and [`rules.md`](docs/rules.md) for what applies to all of them.
- [`provenance.yaml`](provenance.yaml) the pinned AWS S3 Smithy model the element names come from
- [`dist/`](dist/) the generated Smithy and OpenAPI specs; don't edit by hand
- [`contributing/`](contributing/) notes on the Smithy and OpenAPI tooling

## Changing the spec

To propose a spec change open a PR with:

- A decision doc in `decisions/`, saying what it adds or removes and why ([format](decisions/README.md))
- update the spec yaml to match, and `spec.md` if a rule changes
- use the storage-spec cli to update the docs .e.g. trimming removed headers, to scaffolding out newly in scope operations.

Accepted decisions aren't edited. To change one, add a decision that reverses it.

## Tooling

The [`storage-spec`](https://github.com/cloud-portable/storage-spec-cli) CLI does the checking and generating. Clone it next to this repo and link it:

```shell
cd ../storage-spec-cli
npm install && npm run build && npm link
cd ../storage
```

Then, from this repo:

- `storage-spec decisions` check the decisions replay to exactly what the spec yamls list
- `storage-spec why <id>` show an element's history, e.g. `storage-spec why PutObject/headers/if-none-match`
- `storage-spec compile` check `docs/` covers every element, and generate `dist/`
- `storage-spec diff <base> <compare>` compare two Smithy models by element id, e.g. a newer AWS model against the pin

The CLI downloads the pinned model on first use and caches it in `build/`, which is gitignored.

## Other stories

- Why aren't we using smithy tooling for this: https://github.com/cloud-portable/storage/issues/15
- Why our openAPI definition is the way it is: https://github.com/cloud-portable/storage/issues/14
