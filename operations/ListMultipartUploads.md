# ListMultipartUploads

[Request](#request) → [Response](#response-200-success)

Lists in-progress multipart uploads in a bucket.

**In-Progress Uploads:** An in-progress multipart upload is a session that has been initiated via `CreateMultipartUpload` but has not yet been completed (using `CompleteMultipartUpload`) or aborted (using `AbortMultipartUpload`).

**Pagination and Sorting:** The operation returns up to 1,000 multipart uploads per response. If there are more uploads matching the criteria, the response returns `<IsTruncated>true</IsTruncated>` along with `<NextKeyMarker>` and `<NextUploadIdMarker>`. Clients must pass these values in subsequent requests as `key-marker` and `upload-id-marker` query parameters to paginate through the remaining results. Multipart uploads are sorted first by key in ascending order, and then by initiation time for uploads sharing the same key.

**Permissions:** Requesters must have permission to list multipart uploads. Under the standard S3 IAM policy model, this requires the `s3:ListBucketMultipartUploads` action.

## Request

```HTTP
GET /{bucket}?uploads HTTP/1.1
```

### Path: `bucket`

The name of the bucket containing the in-progress multipart uploads to list.

### Query: `delimiter`

A character used to group keys that share a common prefix. Using a delimiter groups keys containing that delimiter into `CommonPrefixes` results, returning only the unique common prefix rather than all matching uploads.

### Query: `encoding-type`

Specifies the encoding method to use for object keys in the response (e.g. `url`). This is useful for handling keys that contain characters not supported by standard XML 1.0 parsers.

### Query: `key-marker`

Specifies the object key after which listing should begin. This is used in conjunction with `upload-id-marker` to paginate results. If `upload-id-marker` is also specified, the listing includes uploads for keys equal to the marker if their upload IDs are lexicographically greater than the marker.

### Query: `max-uploads`

Sets the maximum number of multipart uploads to return in the response body (between 1 and 1,000).

### Query: `prefix`

Restricts the returned uploads to those whose object keys begin with the specified prefix.

### Query: `upload-id-marker`

Together with `key-marker`, specifies the multipart upload identifier after which listing should begin. If `key-marker` is not specified, this parameter is ignored. When both are specified, the listing includes uploads for keys equal to the `key-marker` only if their upload IDs are lexicographically greater than `upload-id-marker`.

### Header: `x-amz-expected-bucket-owner`

The account identifier of the expected bucket owner. If the actual owner does not match, the request fails with an HTTP `403 Forbidden` error.

### Header: `x-amz-request-payer`

Confirms that the requester understands they will be charged for processing the request. This header is required when accessing buckets configured with requester-pays billing enabled.

## Response: `200` Success

```HTTP
HTTP/1.1 200 OK
Content-Type: application/xml

<?xml version="1.0" encoding="UTF-8"?>
<ListMultipartUploadsResult>
	<Bucket>string</Bucket>
	<KeyMarker>string</KeyMarker>
	<UploadIdMarker>string</UploadIdMarker>
	<NextKeyMarker>string</NextKeyMarker>
	<Prefix>string</Prefix>
	<Delimiter>string</Delimiter>
	<NextUploadIdMarker>string</NextUploadIdMarker>
	<MaxUploads>integer</MaxUploads>
	<IsTruncated>boolean</IsTruncated>
	<Upload>
		<UploadId>string</UploadId>
		<Key>string</Key>
		<Initiated>timestamp</Initiated>
		<StorageClass>string</StorageClass>
		<Owner>
			<DisplayName>string</DisplayName>
			<ID>string</ID>
		</Owner>
		<Initiator>
			<ID>string</ID>
			<DisplayName>string</DisplayName>
		</Initiator>
		<ChecksumAlgorithm>string</ChecksumAlgorithm>
		<ChecksumType>string</ChecksumType>
	</Upload>
	<CommonPrefixes>
		<Prefix>string</Prefix>
	</CommonPrefixes>
	<EncodingType>string</EncodingType>
</ListMultipartUploadsResult>
```

### Response Header: `x-amz-request-charged`

Indicates if the request was charged under requester-pays billing rules.

### Body: `<ListMultipartUploadsResult>`

#### `<Bucket>`

The name of the bucket containing the listed multipart uploads.

#### `<KeyMarker>`

The object key marker at which listing began.

#### `<UploadIdMarker>`

The upload identifier marker at which listing began.

#### `<NextKeyMarker>`

When a response is truncated, this specifies the key marker to pass in the subsequent request to retrieve the next page of results.

#### `<Prefix>`

The prefix string used to filter results, if specified in the request.

#### `<Delimiter>`

The delimiter character used to group keys, if specified in the request.

#### `<NextUploadIdMarker>`

When a response is truncated, this specifies the upload identifier marker to pass in the subsequent request to retrieve the next page of results.

#### `<MaxUploads>`

The maximum number of uploads requested in the query.

#### `<IsTruncated>`

A boolean flag indicating whether there are more results than were returned in this response.

#### `<Upload>`

A container element detailing a single in-progress multipart upload session.

##### `<UploadId>`

Upload identifier that uniquely identifies the multipart upload.

##### `<Key>`

Key of the object for which the multipart upload was initiated.

##### `<Initiated>`

Timestamp indicating when the multipart upload was initiated.

##### `<StorageClass>`

The storage class used to store the object.

##### `<Owner>`

Specifies the owner of the object being uploaded.

###### `<ID>`

The canonical identifier of the owner.

###### `<DisplayName>`

An optional human-readable display name for the owner. Many storage engines omit this element.

##### `<Initiator>`

Identifies the principal who initiated the multipart upload.

###### `<ID>`

The canonical user or principal identifier of the initiator.

###### `<DisplayName>`

An optional human-readable display name for the initiator. Many storage engines omit this element.

##### `<ChecksumAlgorithm>`

The algorithm used to compute the checksum of the object, if configured.

##### `<ChecksumType>`

The checksum type used to calculate the object's checksum value.

#### `<CommonPrefixes>`

A container listing distinct prefixes grouped by the delimiter parameter.

##### `<Prefix>`

The shared key prefix string up to and including the delimiter.

#### `<EncodingType>`

The encoding method used for object keys in the response (such as `url`), if specified in the request. When present, values in the `Delimiter`, `KeyMarker`, `Prefix`, `NextKeyMarker`, and `Key` elements are encoded.
