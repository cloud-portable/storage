---
id: D-001
status: accepted
date: 2026-12-18
spec: "0.1"
add:
  core: [HeadBucket/**, ListObjectsV2/**, HeadObject/**, GetObject/**, PutObject/**, CopyObject/**, DeleteObject/**, DeleteObjects/**, CreateMultipartUpload/**, UploadPart/**, UploadPartCopy/**, CompleteMultipartUpload/**, AbortMultipartUpload/**, ListParts/**, ListMultipartUploads/**, rules/sigv4, rules/path-style-addressing]
---
# Core operations proposal

Add spec-core.yaml: defines the core set of operations an app needs to store, find, read, copy and delete objects, including objects too large for one request.
