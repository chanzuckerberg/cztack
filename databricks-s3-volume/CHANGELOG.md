# Changelog

## [0.5.0](https://github.com/chanzuckerberg/cztack/compare/databricks-s3-volume-v0.4.0...databricks-s3-volume-v0.5.0) (2026-12-10)


### ⚠ BREAKING CHANGES

* **databricks:** aws-s3-private-bucket's lifecycle_rules now defaults to [] and is deprecated. Lifecycle configuration is managed by the Nautilus S3 lifecycle management service.

### Features

* **databricks:** AID-149 - Databricks bucket modules create buckets with no lifecycle rule ([#959](https://github.com/chanzuckerberg/cztack/issues/959)) ([c60e8e3](https://github.com/chanzuckerberg/cztack/commit/c60e8e35954be755b5036ce78cb4082d8d8669fc))

## [0.4.0](https://github.com/chanzuckerberg/cztack/compare/databricks-s3-volume-v0.3.0...databricks-s3-volume-v0.4.0) (2026-11-03)


### ⚠ BREAKING CHANGES

* requires Terraform >= 1.7. Inputs are renamed from <level>_<tier>_grant_principals to <level>_<code>_members (manage -> mng, usage -> usg). With create_catalog = true, catalog-level grants not configured in the module are revoked. Catalog rw no longer grants CREATE_SCHEMA; use catalog_crt_members. Catalog and schema r and rw grant more privileges, including Volume privileges inherited by every Volume inside. See the module README.

### Features

* shared Unity Catalog privilege tiers in databricks-s3-volume ([#940](https://github.com/chanzuckerberg/cztack/issues/940)) ([f5f881c](https://github.com/chanzuckerberg/cztack/commit/f5f881cf2e29548a67b4d730004a64b14c681b69))

## [0.3.0](https://github.com/chanzuckerberg/cztack/compare/databricks-s3-volume-v0.2.0...databricks-s3-volume-v0.3.0) (2026-06-18)


### Features

* ADI-165 Enabled file events on dbx external location ([#880](https://github.com/chanzuckerberg/cztack/issues/880)) ([79c6212](https://github.com/chanzuckerberg/cztack/commit/79c6212a003728c87294e24ac730a6a40f8ca768))

## [0.2.0](https://github.com/chanzuckerberg/cztack/compare/databricks-s3-volume-v0.1.4...databricks-s3-volume-v0.2.0) (2026-03-26)


### Features

* added enable_file_events flag ([#837](https://github.com/chanzuckerberg/cztack/issues/837)) ([e4753f6](https://github.com/chanzuckerberg/cztack/commit/e4753f6d89b8a67d41d8d6412e58a42487dc5b32))

## [0.1.4](https://github.com/chanzuckerberg/cztack/compare/databricks-s3-volume-v0.1.3...databricks-s3-volume-v0.1.4) (2026-03-05)


### Bug Fixes

* updating catalog storage cred with read_only = false ([#822](https://github.com/chanzuckerberg/cztack/issues/822)) ([f606455](https://github.com/chanzuckerberg/cztack/commit/f6064550767c7cd9a9c8b71b18d7cc9fcc01037b))

## [0.1.3](https://github.com/chanzuckerberg/cztack/compare/databricks-s3-volume-v0.1.2...databricks-s3-volume-v0.1.3) (2026-01-13)


### Bug Fixes

* typo with external dns sources ([#803](https://github.com/chanzuckerberg/cztack/issues/803)) ([80c27fc](https://github.com/chanzuckerberg/cztack/commit/80c27fcacd9ea7d0d3e856ad91f8d9f2bc8a0ef7))

## [0.1.2](https://github.com/chanzuckerberg/cztack/compare/databricks-s3-volume-v0.1.1...databricks-s3-volume-v0.1.2) (2026-01-06)


### Bug Fixes

* Add s3:GetObjectVersion to Databricks Volume Unity Catalog IAM role ([#787](https://github.com/chanzuckerberg/cztack/issues/787)) ([c4f02bf](https://github.com/chanzuckerberg/cztack/commit/c4f02bff44398af82f9bd2dc88f49ef0a1baa535))

## [0.1.1](https://github.com/chanzuckerberg/cztack/compare/databricks-s3-volume-v0.1.0...databricks-s3-volume-v0.1.1) (2025-12-23)


### Bug Fixes

* allow overriding and having no unity_aws_role_name ([#785](https://github.com/chanzuckerberg/cztack/issues/785)) ([50192f9](https://github.com/chanzuckerberg/cztack/commit/50192f96abe5e1a724b8907314c6153394994117))
