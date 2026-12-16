# Changelog

## [0.2.1](https://github.com/chanzuckerberg/cztack/compare/aws-s3-private-bucket-v0.2.0...aws-s3-private-bucket-v0.2.1) (2026-12-16)


### Misc

* **aws-s3-private-bucket:** AID-201 - point the README example at the latest release ([#964](https://github.com/chanzuckerberg/cztack/issues/964)) ([fa80107](https://github.com/chanzuckerberg/cztack/commit/fa801074ea373f0cdab39841771b20e16cf42ad5))

## [0.2.0](https://github.com/chanzuckerberg/cztack/compare/aws-s3-private-bucket-v0.1.2...aws-s3-private-bucket-v0.2.0) (2026-12-10)


### ⚠ BREAKING CHANGES

* **aws-s3-private-bucket:** aws-s3-private-bucket's lifecycle_rules now defaults to [] and is deprecated. On bump, new buckets get no lifecycle rule; existing buckets keep their live rule until the LMS replaces it, because inline lifecycle_rule is computed on AWS provider >= 4.9. The AWS provider floor rises from >= 3.76.1 to >= 4.9.0, so callers on 3.x fail at init instead of having every lifecycle rule deleted on apply. aws-cloudfront-logs-bucket keeps its own lifecycle_rules default; github-webhooks-to-s3 picks up [].

### Features

* **aws-s3-private-bucket:** AID-244 - lifecycle_rules defaults to [] ([#960](https://github.com/chanzuckerberg/cztack/issues/960)) ([ff61fde](https://github.com/chanzuckerberg/cztack/commit/ff61fde6dd1b084bf61c6e758cd948a40a298411))

## [0.1.2](https://github.com/chanzuckerberg/cztack/compare/aws-s3-private-bucket-v0.1.1...aws-s3-private-bucket-v0.1.2) (2026-08-11)


### Bug Fixes

* ADI-236 - bucket acc status param changed ([#911](https://github.com/chanzuckerberg/cztack/issues/911)) ([6f07bb3](https://github.com/chanzuckerberg/cztack/commit/6f07bb38b8e83765f3dceada036169a20af5ce56))

## [0.1.1](https://github.com/chanzuckerberg/cztack/compare/aws-s3-private-bucket-v0.1.0...aws-s3-private-bucket-v0.1.1) (2026-01-13)


### Bug Fixes

* typo with external dns sources ([#803](https://github.com/chanzuckerberg/cztack/issues/803)) ([80c27fc](https://github.com/chanzuckerberg/cztack/commit/80c27fcacd9ea7d0d3e856ad91f8d9f2bc8a0ef7))
