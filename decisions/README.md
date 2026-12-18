# Decisions

Why each element of Core and the extensions is there.

The decisions are an append-only log. D-001 brings in the Tier 1 operations with every element AWS's model gives them. Each decision after it adds elements to Core or an extension, or removes them, and says why. Replaying the accepted decisions in order gives exactly what the spec yamls list.

Anything never added needs no decision. A decision may also add or remove nothing, and just explain.

## Format

```markdown
---
id: D-003
status: accepted          # proposed | accepted | superseded
date: 2026-12-18
spec: "0.2"
remove:
  core: [PutObject/headers/if-*]
add:
  conditional-writes: [PutObject/headers/if-*]
evidence:
  - facts/garage/tests/2.6.0/PutObject/headers/if-none-match
---
# Title

Why, in a few sentences.
```

`core` is Core; any other name is the extension specified in `spec-<name>.yaml`. Within a decision, adds apply before removes.

## Element ids

An id is the element's path in a spec yaml, using wire names:

- `PutObject` an operation
- `PutObject/headers/if-none-match` a request header
- `ListObjectsV2/query/prefix` a query parameter
- `DeleteObjects/xml/Object.Key` a request body field
- `GetObject/response/headers/etag` a response header
- `ListObjectsV2/response/xml/Contents.Size` a response body field
- `GetObject/response/errors/NoSuchKey` an error
- `rules/sigv4` a rule: a requirement in `spec.md` that applies beyond a single operation

Ids come from the pinned model ([`provenance.yaml`](../provenance.yaml)) and from the rules decisions add. In patterns, `*` matches within one segment and `**` across segments, including none.

## Checks

`storage-spec decisions` checks that:

- every add adds at least one element, and every remove removes at least one that's in
- the replay equals each spec yaml, rules included
- every rule in a spec yaml has an anchor in `spec.md`, and every anchor a rule
