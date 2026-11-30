# Changelog

## [0.3.1](https://github.com/pwgreco/kardigan/compare/v0.3.0...v0.3.1) (2026-11-30)


### Bug Fixes

* bump sigs.k8s.io/controller-runtime ([#11](https://github.com/pwgreco/kardigan/issues/11)) ([95408a4](https://github.com/pwgreco/kardigan/commit/95408a4508de46a822245ba3f0681485b11bf5fe))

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
