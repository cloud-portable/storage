# Cloud Portable Storage reference

A provider-neutral reference for the operations in Cloud Portable Storage, and the [rules](rules.md) that apply to all of them. The requirements are in [`spec.md`](../spec.md).

## Core

| Operation | Route | What it does |
| :--- | :--- | :--- |
| [`HeadBucket`](HeadBucket.md) | `HEAD /{bucket}` | Checks a bucket exists and you can access it. |
| [`ListObjectsV2`](ListObjectsV2.md) | `GET /{bucket}?list-type=2` | Lists the objects in a bucket, a page at a time. |
| [`HeadObject`](HeadObject.md) | `HEAD /{bucket}/{+key}` | Gets an object's metadata. |
| [`GetObject`](GetObject.md) | `GET /{bucket}/{+key}` | Gets an object's body and metadata. |
| [`PutObject`](PutObject.md) | `PUT /{bucket}/{+key}` | Writes an object in one request. |
| [`CopyObject`](CopyObject.md) | `PUT /{bucket}/{+key}` with `x-amz-copy-source` | Copies an object server-side. |
| [`DeleteObject`](DeleteObject.md) | `DELETE /{bucket}/{+key}` | Deletes an object. |
| [`DeleteObjects`](DeleteObjects.md) | `POST /{bucket}?delete` | Deletes up to 1,000 objects in one request. |
| [`CreateMultipartUpload`](CreateMultipartUpload.md) | `POST /{bucket}/{+key}?uploads` | Starts a multipart upload. |
| [`UploadPart`](UploadPart.md) | `PUT /{bucket}/{+key}?partNumber={partNumber}&uploadId={uploadId}` | Uploads a part. |
| [`UploadPartCopy`](UploadPartCopy.md) | `PUT /{bucket}/{+key}?partNumber={partNumber}&uploadId={uploadId}` with `x-amz-copy-source` | Copies a part server-side. |
| [`CompleteMultipartUpload`](CompleteMultipartUpload.md) | `POST /{bucket}/{+key}?uploadId={uploadId}` | Joins the parts into one object. |
| [`AbortMultipartUpload`](AbortMultipartUpload.md) | `DELETE /{bucket}/{+key}?uploadId={uploadId}` | Cancels an upload and deletes its parts. |
| [`ListParts`](ListParts.md) | `GET /{bucket}/{+key}?uploadId={uploadId}` | Lists the parts of an upload. |
| [`ListMultipartUploads`](ListMultipartUploads.md) | `GET /{bucket}?uploads` | Lists the uploads in progress in a bucket. |

## Bucket Management

| Operation | Route | What it does |
| :--- | :--- | :--- |
| `CreateBucket` | `PUT /{bucket}` | Creates a bucket. |
| `DeleteBucket` | `DELETE /{bucket}` | Deletes an empty bucket. |
| `ListBuckets` | `GET /` | Lists your buckets. |
