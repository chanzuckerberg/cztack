# Changelog

## [0.3.0](https://github.com/chanzuckerberg/cztack/compare/databricks-workspace-e2-v0.2.3...databricks-workspace-e2-v0.3.0) (2026-12-10)


### ⚠ BREAKING CHANGES

* **databricks:** aws-s3-private-bucket's lifecycle_rules now defaults to [] and is deprecated. Lifecycle configuration is managed by the Nautilus S3 lifecycle management service.

### Features

* **databricks:** AID-149 - Databricks bucket modules create buckets with no lifecycle rule ([#959](https://github.com/chanzuckerberg/cztack/issues/959)) ([c60e8e3](https://github.com/chanzuckerberg/cztack/commit/c60e8e35954be755b5036ce78cb4082d8d8669fc))

## [0.2.3](https://github.com/chanzuckerberg/cztack/compare/databricks-workspace-e2-v0.2.2...databricks-workspace-e2-v0.2.3) (2026-03-27)


### Bug Fixes

* ADI-101 - make deployment_name var in dbx workspace configurable ([#838](https://github.com/chanzuckerberg/cztack/issues/838)) ([4e18435](https://github.com/chanzuckerberg/cztack/commit/4e1843510bec09f0c39e311d3387bba84c83c9ff))

## [0.2.2](https://github.com/chanzuckerberg/cztack/compare/databricks-workspace-e2-v0.2.1...databricks-workspace-e2-v0.2.2) (2026-01-13)


### Bug Fixes

* typo with external dns sources ([#803](https://github.com/chanzuckerberg/cztack/issues/803)) ([80c27fc](https://github.com/chanzuckerberg/cztack/commit/80c27fcacd9ea7d0d3e856ad91f8d9f2bc8a0ef7))

## [0.2.1](https://github.com/chanzuckerberg/cztack/compare/databricks-workspace-e2-v0.2.0...databricks-workspace-e2-v0.2.1) (2025-12-18)


### Bug Fixes

* CDI-4634 - dbx permission assignment ([#781](https://github.com/chanzuckerberg/cztack/issues/781)) ([dbc296b](https://github.com/chanzuckerberg/cztack/commit/dbc296b617bf7ecef96cfb9e70d28918b2827e10))

## [0.2.0](https://github.com/chanzuckerberg/cztack/compare/databricks-workspace-e2-v0.1.0...databricks-workspace-e2-v0.2.0) (2025-12-18)


### Features

* add dbx workspace group names to output ([#779](https://github.com/chanzuckerberg/cztack/issues/779)) ([97081bc](https://github.com/chanzuckerberg/cztack/commit/97081bce787a66501d499d3e424ce94bb2f82ec3))
