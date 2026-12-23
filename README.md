# [jluszcz.com](https://jluszcz.com)

[![Status Badge](https://github.com/jluszcz/jluszcz.com/actions/workflows/minify-and-upload-to-s3.yml/badge.svg)](https://github.com/jluszcz/jluszcz.com/actions/workflows/minify-and-upload-to-s3.yml)

Jacob Luszcz's personal website — a static HTML page with social media links.

## Overview

- `index.html` — single-page site built with Bootstrap 5 and inline Font Awesome icons
- `jluszcz.tf` — Terraform configuration for AWS infrastructure

## Infrastructure

Managed with Terraform (state stored in S3 at `jluszcz-tf-state`):

- **S3** — private bucket serving the static site
- **CloudFront** — CDN distribution with HTTPS redirect, HTTP/2+3, security headers, and OAC-based S3 access
- **ACM** — TLS certificate for `jluszcz.com` and `www.jluszcz.com`
- **Route 53** — hosted zone with A and AAAA records for apex and `www`, plus a TXT record for Bluesky ATProto verification
- **IAM** — OIDC-based GitHub Actions role, assumable only from `main`, scoped to `s3:PutObject` on `index.html`, plus invalidating the site's CloudFront distribution

## Deployment

Pushing to `main` triggers the [Minify and Upload to S3](.github/workflows/minify-and-upload-to-s3.yml)
workflow, which assumes an IAM role via OIDC, minifies `index.html`, uploads it
to the bucket, and then invalidates the CloudFront distribution.

Three things the deploy depends on:

- **The upload sets `--content-type` explicitly.** The minified HTML is written
  to `index.min`, which has no extension for the CLI to infer a MIME type from,
  so without it the page is served as `binary/octet-stream`, which browsers
  won't render because the site sends `nosniff`.
- **The upload sets `Cache-Control: public, max-age=0, s-maxage=86400`.** Browsers
  revalidate on every visit, and CloudFront keeps the page until it is
  invalidated, or for a day at most.
- **The `CLOUDFRONT_DISTRIBUTION_ID` repository secret** must be set, or the
  invalidation step fails. Without the invalidation, CloudFront can serve the old
  page for up to a day after a successful deploy. Get the value from Terraform:

  ```sh
  gh secret set CLOUDFRONT_DISTRIBUTION_ID --body "$(terraform output -raw cloudfront_distribution_id)"
  ```

Terraform changes must be applied before merging a change that depends on them —
the deploy role's permissions come from `jluszcz.tf`, so a workflow that uploads
a new file or calls a new AWS API fails with `AccessDenied` until `terraform
apply` has run. Note that `s3:PutObject` is scoped to `index.html` alone, so
**adding any second file to the site requires a Terraform change first.**
