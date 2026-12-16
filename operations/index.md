# S3 Storage API

Vendor-neutral specification of S3-compatible object storage operations.

## Overview

Welcome to the S3 Storage API specification index. Each operation is documented in a self-contained file covering its HTTP request, parameters, headers, XML payloads, response, and error codes.

## Operations

| Operation | Description |
| :--- | :--- |
| [`HeadBucket`](HeadBucket.md) | Determines if a bucket exists and if you have permission to access it. |
| [`PutObject`](PutObject.md) | Adds an object to a bucket. |
| [`HeadObject`](HeadObject.md) | Retrieves metadata from an object without returning the object body. |
| [`GetObject`](GetObject.md) | Retrieves an object and its metadata from a bucket. |
| [`DeleteObject`](DeleteObject.md) | Removes an object from a bucket. |
| [`ListObjectsV2`](ListObjectsV2.md) | Lists some or all (up to 1,000) of the objects in a bucket per request. |
| [`CopyObject`](CopyObject.md) | Creates a server-side copy of an existing object. |
| [`DeleteObjects`](DeleteObjects.md) | Deletes multiple objects from a bucket using a single HTTP request. |
| [`CreateMultipartUpload`](CreateMultipartUpload.md) | Initiates a multipart upload and returns an upload ID. |
| [`UploadPart`](UploadPart.md) | Uploads a part in a multipart upload. |
| [`UploadPartCopy`](UploadPartCopy.md) | Uploads a part by copying data from an existing object. |
| [`CompleteMultipartUpload`](CompleteMultipartUpload.md) | Completes a multipart upload by assembling previously uploaded parts. |
| [`AbortMultipartUpload`](AbortMultipartUpload.md) | Aborts an in-progress multipart upload. |
| [`ListParts`](ListParts.md) | Lists the parts that have been uploaded for a specific multipart upload. |
| [`ListMultipartUploads`](ListMultipartUploads.md) | Lists in-progress multipart uploads in a bucket. |

