# ListObjectsV2

[Request](#request) → [Response](#response-200-success) 𝄁 [Error](#errors)

Lists the objects within a bucket, returning up to 1,000 object keys per request.

**Pagination and Filtering:** You can use query parameters to filter results by prefix, group keys using a delimiter, or paginate through large datasets using a continuation token. Objects are sorted in lexicographical order by their key name.

**Permissions:** Requesters must have permission to list the contents of the bucket. Under the standard S3 IAM policy model, this requires the `s3:ListBucket` action.

## Request

```HTTP
GET /{bucket}?list-type=2 HTTP/1.1
```

### Path: `bucket`

The name of the bucket containing the objects to list.

### Query: `delimiter`

A character used to group keys that share a common prefix. Using a delimiter groups keys containing that delimiter into `CommonPrefixes` results, returning only the unique common prefix rather than all matching objects. Grouped prefixes are excluded from the results if they are not lexicographically greater than the `start-after` value (if specified).

### Query: `encoding-type`

Specifies the encoding method to use for object keys in the response (e.g. `url`). This is useful for handling keys that contain characters (such as control characters or non-ASCII characters) that are not supported by standard XML 1.0 parsers. When URL encoding is used, characters not compatible with XML are percent-encoded in UTF-8 format.

### Query: `max-keys`

Sets the maximum number of keys returned in the response body (between 1 and 1,000).

### Query: `prefix`

Restricts the returned keys to those that begin with the specified prefix.

### Query: `continuation-token`

A token returned by a previous truncated response, indicating that the listing should continue from where it left off. Clients must pass this value in subsequent requests to paginate through remaining results.

### Query: `fetch-owner`

By default, owner information is omitted from the response to optimize performance. Setting this parameter to `true` forces the server to return owner metadata for each listed object.

### Query: `start-after`

Specifies the object key after which listing should begin. This parameter can be any key in the bucket and is used to start the listing at a specific point without using a pagination token.

### Header: `x-amz-request-payer`

Confirms that the requester understands they will be charged for processing the request. This header is required when accessing buckets configured with requester-pays billing enabled.

### Header: `x-amz-expected-bucket-owner`

The account identifier of the expected bucket owner. If the actual owner does not match, the request fails with an HTTP `403 Forbidden` error.

### Header: `x-amz-optional-object-attributes`

A comma-separated list of optional object attributes to include in the response (such as `RestoreStatus`). Fields not explicitly requested are omitted.

## Response: `200` Success

```HTTP
HTTP/1.1 200 OK
Content-Type: application/xml

<?xml version="1.0" encoding="UTF-8"?>
<ListBucketResult>
	<IsTruncated>boolean</IsTruncated>
	<Contents>
		<Key>string</Key>
		<LastModified>timestamp</LastModified>
		<ETag>string</ETag>
		<ChecksumAlgorithm>string</ChecksumAlgorithm>
		<ChecksumType>string</ChecksumType>
		<Size>integer</Size>
		<StorageClass>string</StorageClass>
		<Owner>
			<DisplayName>string</DisplayName>
			<ID>string</ID>
		</Owner>
		<RestoreStatus>
			<IsRestoreInProgress>boolean</IsRestoreInProgress>
			<RestoreExpiryDate>timestamp</RestoreExpiryDate>
		</RestoreStatus>
	</Contents>
	<Name>string</Name>
	<Prefix>string</Prefix>
	<Delimiter>string</Delimiter>
	<MaxKeys>integer</MaxKeys>
	<CommonPrefixes>
		<Prefix>string</Prefix>
	</CommonPrefixes>
	<EncodingType>string</EncodingType>
	<KeyCount>integer</KeyCount>
	<ContinuationToken>string</ContinuationToken>
	<NextContinuationToken>string</NextContinuationToken>
	<StartAfter>string</StartAfter>
</ListBucketResult>
```

### Response Header: `x-amz-request-charged`

Indicates if the request was charged under requester-pays billing rules.

### Body: `<ListBucketResult>`

#### `<IsTruncated>`

A boolean flag indicating whether there are more results than were returned in this response.

#### `<Contents>`

Metadata about each object returned.

##### `<Key>`

The key name assigned to the object.

##### `<LastModified>`

Timestamp indicating when the object was last modified or created.

##### `<ETag>`

An opaque content identifier (Entity Tag) for the object payload. For single-part plaintext or standard server-side encrypted uploads, this is typically the MD5 digest of the object data; for multipart uploads or custom-key encryption, it is typically a composite hash such as `"<hash>-<parts>"` or an opaque string rather than a plain MD5 digest.

##### `<ChecksumAlgorithm>`

The algorithm used to compute the object's checksum, if configured.

##### `<ChecksumType>`

The checksum type used to calculate the object's checksum value.

##### `<Size>`

Size of the object in bytes.

##### `<StorageClass>`

The storage class used to store the object.

##### `<Owner>`

The owner of the object. Returned only when `fetch-owner=true` is specified in the request.

###### `<ID>`

The canonical identifier of the owner.

###### `<DisplayName>`

An optional human-readable display name for the owner. Many storage engines omit this element.

##### `<RestoreStatus>`

Specifies the archival restoration status of the object when requested via `x-amz-optional-object-attributes`.

###### `<IsRestoreInProgress>`

Indicates whether a restore from archive storage is currently in progress (`true`) or has completed (`false`).

###### `<RestoreExpiryDate>`

Timestamp indicating when the restored temporary copy will expire, populated after restoration has completed.

#### `<Name>`

The name of the bucket containing the listed objects.

#### `<Prefix>`

The prefix string used to filter results, if specified in the request.

#### `<Delimiter>`

The delimiter character used to group keys, if specified in the request.

#### `<MaxKeys>`

The maximum number of keys requested in the query.

#### `<CommonPrefixes>`

A container listing distinct prefixes grouped by the delimiter parameter. Each distinct prefix is returned as a `<Prefix>` child element and represents keys that share a common prefix up to the delimiter character. These grouped prefixes act similarly to subdirectories in the path structure.

##### `<Prefix>`

The shared key prefix string up to and including the delimiter.

#### `<EncodingType>`

The encoding method used for object keys in the response (such as `url`), if specified in the request. When present, values in the `Delimiter`, `Prefix`, `Key`, and `StartAfter` elements are encoded.

#### `<KeyCount>`

The number of keys (including rolled-up common prefixes) returned in this response page.

#### `<ContinuationToken>`

The pagination token that was passed in the request, if specified.

#### `<NextContinuationToken>`

When a response is truncated, this specifies the pagination token to pass in the subsequent request to retrieve the next page of results.

#### `<StartAfter>`

The `start-after` key that was passed in the request, if specified.

## Errors

### `404` `NoSuchBucket`
The specified bucket does not exist.

```HTTP
HTTP/1.1 404 Not Found
Content-Type: application/xml

<?xml version="1.0" encoding="UTF-8"?>
<Error>
	<Code>NoSuchBucket</Code>
	<Message>The specified bucket does not exist.</Message>
</Error>
```
