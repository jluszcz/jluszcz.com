# AGENTS.md

Single-page personal site: one hand-written `index.html` and `jluszcz.tf` for all
the AWS infrastructure. HTML validation (`vnu-jar`) runs only in CI so local
development needs no Java. The npm tools the workflows run are pinned in
`.github/tools/package.json` rather than inline because Dependabot only bumps
versions it finds in a manifest.

See `README.md` for the infrastructure overview and deploy steps.

## The site is exactly one file

`s3:PutObject` in `jluszcz.tf` is scoped to `${bucket}/index.html`, so adding a
second file to the site — an image, a favicon, a manifest — requires widening
that policy and running `terraform apply` *before* the deploy will succeed.
Otherwise the upload fails with `AccessDenied`.

The same ordering applies to any new AWS API the workflow calls: apply first,
then merge.

Because the bucket blocks public access and is readable only through
CloudFront's OAC, a file `index.html` references but that was never uploaded
returns **403, not 404**. Don't read that as a permissions bug.

## The icon credit must stay a `<!--!` comment

The Font Awesome icons are CC BY 4.0, so the served page has to carry the
credit. The deploy minifies with `--remove-comments`, which spares only comments
that start with `!`.

## The bucket must use SSE-S3

`sse_algorithm` is `AES256`, and changing it to `aws:kms` takes the whole site
down with `403 AccessDenied` (`server: AmazonS3`). CloudFront's OAC fetches the
origin as the `cloudfront.amazonaws.com` service principal, which needs
`kms:Decrypt` granted in the KMS *key policy*. With no `kms_master_key_id` S3
uses the AWS-managed `aws/s3` key, whose policy cannot be edited — so OAC can
never decrypt the object, no matter how correct the bucket policy looks.

A customer-managed key would work, but it also needs `kms:GenerateDataKey` and
`kms:Encrypt` added to the GitHub deploy role. The page is public by design, so
KMS buys no confidentiality here.

Changing this setting does **not** re-encrypt `index.html` — S3 default
encryption only applies to new objects. After the apply, re-upload the object
(pushing to `main` does it) or the old KMS-encrypted version keeps 403ing.

## Uploads must set `--content-type` explicitly

The minified HTML is written to `index.min`, which has no file extension, so the
AWS CLI infers no MIME type and defaults to `binary/octet-stream`. The page still
renders — browsers sniff it — so a missing content type goes unnoticed until a
`nosniff` header breaks the site.

## Every deploy invalidates CloudFront

The page is uploaded with `s-maxage=86400`, so without an invalidation a green
deploy would still serve the old page for up to a day. The deploy waits for the
invalidation, so a passing check means the change is actually live. An
invalidation can't reach browsers, which is why `max-age` is 0. `no-cache` is not
a substitute: it applies to CloudFront too, leaving the edge lifetime to the
distribution's minimum TTL.
