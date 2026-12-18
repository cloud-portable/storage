# Rules

What applies to every operation: how requests are signed and addressed. The requirements are in [`spec.md`](../spec.md); this page explains them.

## Signing

Every request is signed with AWS Signature Version 4 (SigV4), using an access key ID and secret key from your provider. The signature covers the method, path, query string, the headers you choose to sign, and a hash of the body. The algorithm is described in [Authenticating requests (AWS Signature Version 4)][sigv4].

The signature goes in the `Authorization` header:

```http
GET /photos/cat.jpg HTTP/1.1
Host: storage.example.com
x-amz-date: 20261217T120000Z
x-amz-content-sha256: UNSIGNED-PAYLOAD
Authorization: AWS4-HMAC-SHA256 Credential=AKIDEXAMPLE/20261217/auto/s3/aws4_request, SignedHeaders=host;x-amz-content-sha256;x-amz-date, Signature=<hex>
```

The credential scope names a region and the service `s3`. Each provider tells you what region to sign with. Some use real region names, some use `auto` or `us-east-1` everywhere.

## Addressing

Providers address buckets in one of two styles:

- **Path-style:** `https://storage.example.com/{bucket}/{key}`
- **Virtual-hosted:** `https://{bucket}.storage.example.com/{key}`

Path-style works out of the box on most self-hosted engines; virtual-hosted style needs a configured root domain, wildcard DNS and a wildcard TLS certificate.

Treat the style as part of your endpoint config, alongside the endpoint URL, region and credentials. Most SDKs call the setting something like `force_path_style`. Let the SDK build object and presigned URLs: an app that builds `https://{bucket}.{endpoint}/{key}` by hand only works with providers that use that style.

[sigv4]: https://docs.aws.amazon.com/AmazonS3/latest/API/sig-v4-authenticating-requests.html
