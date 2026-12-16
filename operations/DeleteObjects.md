# DeleteObjects

[Request](#request) → [Response](#response-200-success)

Deletes multiple objects from a bucket in a single HTTP request.

**Batch Operations:** This operation allows clients to delete up to 1,000 keys in a single transaction, significantly reducing request overhead compared to individual delete requests. The request body contains an XML list of the object keys to delete. For versioned buckets, specific version identifiers can also be specified to permanently delete those versions.

**Response Modes:** The operation supports two modes for returning results:
- **Verbose Mode (Default):** The response includes a detailed status (success or failure) for every key specified in the request.
- **Quiet Mode:** The response only includes entries for keys that encountered an error during deletion. Successful deletions do not return any information.

**Permissions:** Requesters must have permission to perform delete operations on the target bucket. Under the standard S3 IAM policy model, this requires the `s3:DeleteObject` action. Deleting specific object versions requires the `s3:DeleteObjectVersion` action. If any deletion attempt is denied by policy, the response will record a permission error for that key.

## Request

```HTTP
POST /{bucket}?delete HTTP/1.1
```

### Path: `bucket`

The name of the bucket containing the objects to delete.

### Header: `x-amz-mfa`

> **Avoid:** MFA delete configurations are legacy and unsupported by many engines.

### Header: `x-amz-request-payer`

Confirms that the requester understands they will be charged for processing the request. This header is required when accessing buckets configured with requester-pays billing enabled.

### Header: `x-amz-bypass-governance-retention`

Specifies whether to bypass Object Lock Governance-mode retention configurations to delete the object versions.

### Header: `x-amz-expected-bucket-owner`

The account identifier of the expected bucket owner. If the actual owner does not match, the request fails with an HTTP `403 Forbidden` error.

### Header: `x-amz-sdk-checksum-algorithm`

Indicates the algorithm to use to calculate the checksum for the request body (e.g., `CRC32`, `CRC32C`, `SHA1`, `SHA256`). Specifying this enables integrity validation of the delete list payload.

### Body: `<Delete>`

The container for the list of objects to delete and the quiet/verbose mode setting.

#### `<Object>`

An object entry to delete (up to 1,000 entries per request).

##### `<Key>`

The key name of the object to delete. Characters not supported by XML 1.0 must be escaped.

##### `<VersionId>`

The version ID of the specific object version to delete, if versioning is enabled.

##### `<ETag>`

Performs a conditional delete, deleting the object only if its ETag matches the specified value.

##### `<LastModifiedTime>`

Performs a conditional delete, deleting the object only if its last modified timestamp matches the specified value.

##### `<Size>`

Performs a conditional delete, deleting the object only if its size in bytes matches the specified value.

#### `<Quiet>`

A boolean flag enabling quiet response mode. When set to `true`, successful deletions are omitted from the response and only errors are returned.

## Response: `200` Success

```HTTP
HTTP/1.1 200 OK
Content-Type: application/xml

<?xml version="1.0" encoding="UTF-8"?>
<DeleteResult>
	<Deleted>
		<Key>string</Key>
		<VersionId>string</VersionId>
		<DeleteMarker>boolean</DeleteMarker>
		<DeleteMarkerVersionId>string</DeleteMarkerVersionId>
	</Deleted>
	<Error>
		<Key>string</Key>
		<VersionId>string</VersionId>
		<Code>string</Code>
		<Message>string</Message>
	</Error>
</DeleteResult>
```

### Response Header: `x-amz-request-charged`

Indicates if the request was charged under requester-pays billing rules.

### Body: `<DeleteResult>`

#### `<Deleted>`

A container element indicating a successfully deleted object, including the key, version ID, and version deletion status.

##### `<Key>`

The key of the deleted object.

##### `<VersionId>`

The version ID of the deleted object, if applicable.

##### `<DeleteMarker>`

Indicates whether the deleted object version was a delete marker (`true`) or not (`false`), or whether a delete marker was created as the current version.

##### `<DeleteMarkerVersionId>`

The version ID of the delete marker created or deleted by the operation, if applicable.

#### `<Error>`

A container element describing an object deletion that encountered an error, including the key, version ID, error code, and error message.

##### `<Key>`

The key of the object that failed to delete.

##### `<VersionId>`

The version ID of the object that failed to delete, if applicable.

##### `<Code>`

The error code identifying the reason the deletion failed.

##### `<Message>`

A human-readable error message describing the deletion failure.
