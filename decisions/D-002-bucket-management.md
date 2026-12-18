---
id: D-002
status: accepted
date: 2026-12-18
spec: "0.1"
add:
  bucket-management: [CreateBucket/**, DeleteBucket/**, ListBuckets/**]
---
# Bucket management is an extension

Creating, deleting and listing buckets was Tier 2. It becomes the Bucket Management extension: many providers expect buckets to be created out of band, through a console or infrastructure tooling, and most apps don't need to create buckets at runtime ([#13](https://github.com/cloud-portable/storage/issues/13)).
