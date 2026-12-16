# HeadBucket

[Request](#request) → [Response](#response-200-success) 𝄁 [Error](#errors)

Determines if a bucket exists and if the requester is authorized to access it.

**Metadata Probe:** The operation returns an HTTP `200 OK` status code if the target bucket exists and the client credentials are authorized to perform the action. If the bucket does not exist or access is denied, the storage engine returns standard HTTP status codes (such as `404 Not Found` or `403 Forbidden`). Because this is a `HEAD` request, no response body is returned with error details.

**Permissions:** Requesters must have permission to perform metadata checks or list the bucket. Under the standard S3 IAM policy model, this requires the `s3:ListBucket` action. The bucket owner has this permission by default.

## Request

```HTTP
HEAD /{bucket} HTTP/1.1
```

### Path: `bucket`

The name of the bucket to check.

### Header: `x-amz-expected-bucket-owner`

The account identifier of the expected bucket owner. If the actual owner does not match, the request fails with an HTTP `403 Forbidden` error.

## Response: `200` Success

```HTTP
HTTP/1.1 200 OK

```

### Response Header: `x-amz-bucket-arn`

The Amazon Resource Name (ARN) identifying the bucket, if returned by the storage engine.

### Response Header: `x-amz-bucket-location-type`

The location type classification of the bucket (e.g., Regional).

### Response Header: `x-amz-bucket-location-name`

The specific name of the location or zone where the bucket is deployed.

### Response Header: `x-amz-bucket-region`

The location region of the bucket.

### Response Header: `x-amz-access-point-alias`

Indicates whether the bucket name used in the request corresponds to an access point alias.

## Errors

### `404` `NotFound`

The specified bucket does not exist.
