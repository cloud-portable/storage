| Version | 0.1 |
| :--- | :--- |
| Editors | @deaves, @olizilla |
| Updated | 2026-12-18 |
| Status | Draft |

# Cloud Portable Storage

Defines "S3-compatible": a useful, minimal and well supported subset of the full S3 surface area. The portable core that works everywhere. If you target this spec, you can build useful apps and minimise your lock-in.

## Core

A provider supports Core when it supports every operation in [`spec-core.yaml`](spec-core.yaml), with the headers, query parameters, XML fields and errors listed for it. An operation's path parameters and body come with it. Anything not listed is outside Core: a provider can offer more, but relying on it may reduce the number of alternate providers you can switch to.

The routes and implementation details for each operation are in [`docs/`](docs/index.md).

Providers MUST also:

- <a id="rules/sigv4"></a>Accept AWS Signature Version 4 in the `Authorization` header. See [signing](docs/rules.md#signing).

Providers SHOULD:

- <a id="rules/path-style-addressing"></a>Support path-style addressing, `https://{endpoint}/{bucket}/{key}`. See [addressing](docs/rules.md#addressing).

## Extensions

An extension adds operations and elements on top of Core. Relying on extentions may reduce the number of alternate providers you can switch to. Supporting one is optional. A provider may claim support for "Core" or, for example, "Core + Bucket Management".

### Bucket Managemetn

Create, delete and list buckets through the S3 API. A provider supports Bucket Management when it supports every operation in [`spec-bucket-management.yaml`](spec-bucket-management.yaml). 

This is an extention as some providers require buckets to be managed out of band, and useful apps can be built without creating or deleting buckets at runtime.

## How we choose

We bootstrap from AWS's model of the S3 API, pinned in [`provenance.yaml`](provenance.yaml). An element makes it into Core when it's:

- **Essential.** A Core operation needs it to work, or mainstream S3 clients rely on it by default.
- **Provider-neutral.** It means the same on every provider. Nothing tied to one provider's accounts, billing, key management or storage classes.
- **Available on any bucket.** It works without a bucket setting turned on first. Elements that need one, like versioning's, belong in extensions.
- **Fit for purpose.** Where two elements do the same job, and are well supported, Core recommends the best tool for the job.

## Changing the spec

Each change to Core is recorded in [`decisions/`](decisions/README.md). Propose changes as an [issue] first. See [CONTRIBUTING.md] for more.

Versions before 1.0 are drafts and can change.

[issue]: https://github.com/cloud-portable/storage/issues
[pull request]: https://github.com/cloud-portable/storage/pulls
[CONTRIBUTING.md]: ./CONTRIBUTING.md
