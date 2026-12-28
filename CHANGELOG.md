# Changelog

## [0.3.2](https://github.com/pwgreco/kardigan/compare/v0.3.1...v0.3.2) (2026-12-28)


### Bug Fixes

* bump the kubernetes group with 3 updates ([#22](https://github.com/pwgreco/kardigan/issues/22)) ([279e24c](https://github.com/pwgreco/kardigan/commit/279e24ce6ab6c0396dcc9102e1b36423a065cfb9))

## [0.3.1](https://github.com/pwgreco/kardigan/compare/v0.3.0...v0.3.1) (2026-12-08)


### Bug Fixes

* bump github.com/prometheus/common from 0.73.1 to 0.74.0 ([#12](https://github.com/pwgreco/kardigan/issues/12)) ([9b2abe1](https://github.com/pwgreco/kardigan/commit/9b2abe14ff537401079b2b3e3e83236aecd8864e))
* bump go.opentelemetry.io/otel/sdk from 1.46.0 to 1.47.0 ([#8](https://github.com/pwgreco/kardigan/issues/8)) ([7241ffd](https://github.com/pwgreco/kardigan/commit/7241ffdbbd66c3a1ba03c2a26a0228bf9e52b7ef))
* bump go.opentelemetry.io/otel/trace from 1.46.0 to 1.47.0 ([#9](https://github.com/pwgreco/kardigan/issues/9)) ([55896fa](https://github.com/pwgreco/kardigan/commit/55896fa6b5012a41f90944d7def93e1cc42a8b26))
* bump sigs.k8s.io/controller-runtime ([#11](https://github.com/pwgreco/kardigan/issues/11)) ([95408a4](https://github.com/pwgreco/kardigan/commit/95408a4508de46a822245ba3f0681485b11bf5fe))
* bump the kubernetes group across 1 directory with 3 updates ([#19](https://github.com/pwgreco/kardigan/issues/19)) ([01480bc](https://github.com/pwgreco/kardigan/commit/01480bc2563e53bcb6c8d0e2ad4ff2fd49c061c9))

## [0.3.0](https://github.com/pwgreco/kardigan/compare/v0.2.0...v0.3.0) (2026-11-12)


### Features

* first public release of Kardigan ([8318426](https://github.com/pwgreco/kardigan/commit/8318426d843ef932530b353f686897046dba5b03))

## 0.2.0 (2026-11-03)


### Features

* add cardinality reports with drop recommendations


### Bug Fixes

* ship dependency licences and notices in the image

## 0.1.1 (2026-11-03)


### Bug Fixes

* cross-compile the arm64 image instead of emulating it

## 0.1.0 (2026-11-03)


### Features

* add helm chart and release automation
* add mimir cardinality client
* add reconciler, budget evaluation and metrics
* define cardinalitybudget crd
* enforce a 30s minimum on budget interval
* run in-cluster with budgets by namespace
