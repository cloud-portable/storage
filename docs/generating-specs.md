# Generating Portable Storage Specs

_How we get to a vendor-neutral, machine-readable object storage spec subset._

**The gist**

- Pin a canonical [AWS S3 Smithy spec] snapshot in [provenance.yaml](../provenance.yaml) and filter it down to the operations defined in [tier-1.yaml](../tier-1.yaml).
- Write vendor-neutral API docs in [`operations/*.md`](../operations/index.md) for that subset.
- Compile the sliced Smithy structure and Markdown docs into a clean Smithy AST JSON spec (stripping the original upstream documentation).
- Translate the Smithy spec into an OpenAPI 3.1 YAML spec for general tooling consumption.

Once the baseline spec is agreed:

- We test tools and services against it.
- We `diff` other API specs against our baseline.

**The layout**

### `storage` repo

* **`provenance.yaml`**: Pins the exact historical source URL, SHA-256 digest, and license used to bootstrap the baseline shapes.
* **`tier-1.yaml`**: Defines the allowed operations for Tier 1.
* **`operations/*.md`**: Self-contained Markdown documentation for each operation.
* **Spec Outputs**: The generated `tier-1.smithy.json` and `tier-1.openapi.yaml`.

### `storage-spec-cli` repo

* **`bootstrap`**: Fetches the pinned Smithy AST (cached under gitignored `build/cache/`) and scaffolds any missing Markdown files in `operations/`.
* **`compile`**: Slices the Smithy AST for a tier, replaces upstream documentation traits with local Markdown prose, and outputs Smithy JSON and OpenAPI YAML specs.
* **`diff`**: Compares two Smithy ASTs and outputs a Markdown compatibility report.

## Getting started

Ensure both the `storage` and `storage-spec-cli` repositories are cloned as siblings. Link the CLI globally to run it locally:

```bash
cd ../storage-spec-cli
npm install
npm run build
npm link
cd ../storage
```

The `storage-spec` binary is now available globally.

### Workflow

1. **Scaffold missing operation docs (`bootstrap`)** — Only needed when adding new operations (e.g. starting Tier 2). Existing edited `.md` files are skipped unless `--force` is passed:
   ```bash
   storage-spec bootstrap
   ```
2. **Refine the docs** — Edit the Markdown files in `operations/` to be vendor-neutral and concise.
3. **Compile the specs (`compile`)** — Slice the pinned Smithy model and embed `operations/*.md` into the final Smithy AST and OpenAPI artifacts (failing if any shape/member is missing a Markdown heading or has drifting descriptions across shared XML members):
   ```bash
   storage-spec compile
   ```
4. **Generate HTML Documentation**
   Builds the OpenAPI YAML into a client-facing HTML document:
   ```bash
   npx @redocly/cli build-docs ./tier-1.openapi.yaml -o ./docs/index.html -t ./docs/template.hbs
   ```

## Specification Formats

### Smithy AST JSON (`tier-1.smithy.json`)

* Serves as the primary source of truth.
* **Rationale**: S3 routes multiple distinct operations (e.g., `CopyObject` and `PutObject`) to identical HTTP paths and methods using headers and query parameters, and relies on AWS SigV4 traits. Smithy models these protocol-specific traits and signatures natively.
* **Usage**: Client routing engines, service proxies, and compliance validators.

### OpenAPI 3.1 YAML (`tier-1.openapi.yaml`)

* Developer-facing REST representation.
* **Rationale**: Exposes S3 features to standard API tooling ecosystems (Redocly, Postman, SDK generators).
* **Limitations**: The S3 API does things that cannot be described in OpenAPI. See: [openapi-issues.md](./openapi-issues.md)


[AWS S3 Smithy spec]: https://github.com/aws/api-models-aws/tree/main/models/s3/service/2006-03-01
