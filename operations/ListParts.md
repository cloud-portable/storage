# ListParts

[Request](#request) → [Response](#response-200-success)

Lists the parts that have been uploaded for a specific multipart upload.

**Multipart Workflow:** To list the parts, the requester must specify the upload identifier (`uploadId`) obtained during the initialization of the multipart upload (via `CreateMultipartUpload`). The returned parts are sorted by part number.

**Pagination:** By default, this operation returns up to 1,000 parts. If there are more parts available, the response includes an `IsTruncated` field set to `true` and a `NextPartNumberMarker`. To retrieve the subsequent parts, make a follow-up request with the `part-number-marker` parameter set to the value of `NextPartNumberMarker`. Requesters can also restrict the page size using the `max-parts` query parameter.

**Permissions:** The client credentials must be authorized to perform this operation on the target bucket. Under the standard S3 IAM policy model, this requires the `s3:ListMultipartUploadParts` action.

## Request

```HTTP
GET /{bucket}/{key} HTTP/1.1
```

### Path: `bucket`

The name of the bucket associated with the multipart upload.

### Path: `key`

The object key for which the multipart upload was initiated.

### Query: `max-parts`

Sets the maximum number of parts to return in the response.

### Query: `part-number-marker`

Specifies the part number after which the listing should begin. Only parts with higher part numbers will be returned.

### Query: `uploadId`

The upload identifier that uniquely identifies the multipart upload.

### Header: `x-amz-request-payer`

Confirms that the requester understands they will be charged for processing the request. This header is required when accessing buckets configured with requester-pays billing enabled.

### Header: `x-amz-expected-bucket-owner`

The account identifier of the expected bucket owner. If the actual owner does not match, the request fails with an HTTP `403 Forbidden` error.

### Header: `x-amz-server-side-encryption-customer-algorithm`

Specifies the server-side encryption algorithm (e.g., `AES256`) used to encrypt the object. This parameter must be provided if the multipart upload was initiated using customer-provided encryption keys (SSE-C).

### Header: `x-amz-server-side-encryption-customer-key`

Specifies the customer-provided encryption key. This key must match the key used when the multipart upload was initiated.

### Header: `x-amz-server-side-encryption-customer-key-md5`

Provides the MD5 digest of the customer-provided encryption key for integrity validation.

## Response: `200` Success

```HTTP
HTTP/1.1 200 OK
Content-Type: application/xml

<?xml version="1.0" encoding="UTF-8"?>
<ListPartsResult>
	<Bucket>string</Bucket>
	<Key>string</Key>
	<UploadId>string</UploadId>
	<PartNumberMarker>string</PartNumberMarker>
	<NextPartNumberMarker>string</NextPartNumberMarker>
	<MaxParts>integer</MaxParts>
	<IsTruncated>boolean</IsTruncated>
	<Part>
		<PartNumber>integer</PartNumber>
		<LastModified>timestamp</LastModified>
		<ETag>string</ETag>
		<Size>integer</Size>
		<ChecksumCRC32>string</ChecksumCRC32>
		<ChecksumCRC32C>string</ChecksumCRC32C>
		<ChecksumCRC64NVME>string</ChecksumCRC64NVME>
		<ChecksumSHA1>string</ChecksumSHA1>
		<ChecksumSHA256>string</ChecksumSHA256>
		<ChecksumSHA512>string</ChecksumSHA512>
		<ChecksumMD5>string</ChecksumMD5>
		<ChecksumXXHASH64>string</ChecksumXXHASH64>
		<ChecksumXXHASH3>string</ChecksumXXHASH3>
		<ChecksumXXHASH128>string</ChecksumXXHASH128>
	</Part>
	<Initiator>
		<ID>string</ID>
		<DisplayName>string</DisplayName>
	</Initiator>
	<Owner>
		<DisplayName>string</DisplayName>
		<ID>string</ID>
	</Owner>
	<StorageClass>string</StorageClass>
	<ChecksumAlgorithm>string</ChecksumAlgorithm>
	<ChecksumType>string</ChecksumType>
</ListPartsResult>
```

### Response Header: `x-amz-abort-date`

If a lifecycle configuration rule matches the object and is set to abort incomplete multipart uploads, this header indicates when the initiated multipart upload becomes eligible for deletion.

### Response Header: `x-amz-abort-rule-id`

Indicates the ID of the lifecycle rule that defines the abort action for incomplete multipart uploads.

### Response Header: `x-amz-request-charged`

Indicates if the request was charged under requester-pays billing rules.

### Body: `<ListPartsResult>`

#### `<Bucket>`

The name of the bucket to which the multipart upload was initiated.

#### `<Key>`

The object key for which the multipart upload was initiated.

#### `<UploadId>`

The upload identifier that uniquely identifies the multipart upload.

#### `<PartNumberMarker>`

The part number marker specifying where the listing begins. Only parts with a number strictly greater than this marker are returned.

#### `<NextPartNumberMarker>`

When the response is truncated, this specifies the part number marker to use in subsequent requests to retrieve the next page of parts.

#### `<MaxParts>`

The maximum number of parts returned in this response.

#### `<IsTruncated>`

Indicates whether the returned list of parts is truncated. If `true`, more parts are available to be listed.

#### `<Part>`

Container for elements related to a specific part. A response can contain zero or more `Part` elements.

##### `<PartNumber>`

Positive integer between 1 and 10,000 identifying the part.

##### `<LastModified>`

Timestamp indicating when the part was uploaded.

##### `<ETag>`

Entity tag returned when the part was uploaded.

##### `<Size>`

Size in bytes of the uploaded part data.

##### `<ChecksumCRC32>`

The Base64-encoded, 32-bit CRC32 checksum of the part, if uploaded with CRC32 integrity verification.

##### `<ChecksumCRC32C>`

The Base64-encoded, 32-bit CRC32C checksum of the part, if uploaded with CRC32C integrity verification.

##### `<ChecksumCRC64NVME>`

The Base64-encoded, 64-bit CRC64NVME checksum of the part, if uploaded with CRC64NVME integrity verification.

##### `<ChecksumSHA1>`

The Base64-encoded, 160-bit SHA1 digest of the part, if uploaded with SHA1 integrity verification.

##### `<ChecksumSHA256>`

The Base64-encoded, 256-bit SHA256 digest of the part, if uploaded with SHA256 integrity verification.

##### `<ChecksumSHA512>`

The Base64-encoded, 512-bit SHA512 digest of the part, if uploaded with SHA512 integrity verification.

##### `<ChecksumMD5>`

The Base64-encoded, 128-bit MD5 digest of the part, if uploaded with MD5 integrity verification.

##### `<ChecksumXXHASH64>`

The Base64-encoded, 64-bit XXHASH64 checksum of the part, if uploaded with XXHASH64 integrity verification.

##### `<ChecksumXXHASH3>`

The Base64-encoded, 64-bit XXHASH3 checksum of the part, if uploaded with XXHASH3 integrity verification.

##### `<ChecksumXXHASH128>`

The Base64-encoded, 128-bit XXHASH128 checksum of the part, if uploaded with XXHASH128 integrity verification.

#### `<Initiator>`

Identifies the user or account that initiated the multipart upload.

##### `<ID>`

The canonical user or principal identifier of the initiator.

##### `<DisplayName>`

An optional human-readable display name for the initiator. Many storage engines omit this element.

#### `<Owner>`

Identifies the owner of the object once the upload is completed.

##### `<ID>`

The canonical identifier of the owner.

##### `<DisplayName>`

An optional human-readable display name for the owner. Many storage engines omit this element.

#### `<StorageClass>`

The storage class to be applied to the completed object.

#### `<ChecksumAlgorithm>`

The algorithm used to compute the checksum for the object, if configured.

#### `<ChecksumType>`

The method used to combine individual part checksums into an object-level checksum.
