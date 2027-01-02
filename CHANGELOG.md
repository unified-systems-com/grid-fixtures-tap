# Changelog

## [0.5.1](https://github.com/unified-systems-com/grid-fixtures-tap/compare/v0.5.0...v0.5.1) (2027-01-02)


### Bug Fixes

* require tap 0.10.0 ([6540495](https://github.com/unified-systems-com/grid-fixtures-tap/commit/6540495d2d7fa85e8f599fd10009974b58fbc2f2))
* require tap 0.10.0 ([38c138b](https://github.com/unified-systems-com/grid-fixtures-tap/commit/38c138b99e5384aa9b6e9928c3f2d14d2562e5cb))

## [0.5.0](https://github.com/unified-systems-com/grid-fixtures-tap/compare/v0.4.3...v0.5.0) (2026-12-31)


### ⚠ BREAKING CHANGES

* requires tap 0.10; tap 0.9 and earlier are no longer supported.

### Bug Fixes

* run on tap 0.10 ([d5a830a](https://github.com/unified-systems-com/grid-fixtures-tap/commit/d5a830aaca4de23a0667237db6991cc9d5c01fb2))

## [0.4.3](https://github.com/unified-systems-com/grid-fixtures-tap/compare/v0.4.2...v0.4.3) (2026-12-07)


### Bug Fixes

* raise the tap floor to v0.7.1 with the boot-record identity block (tap[#1760](https://github.com/unified-systems-com/grid-fixtures-tap/issues/1760)) ([a30f40c](https://github.com/unified-systems-com/grid-fixtures-tap/commit/a30f40cea15342fef8ab7036716aa19aa658411b))
* raise the tap floor to v0.7.1 with the boot-record identity block (tap[#1760](https://github.com/unified-systems-com/grid-fixtures-tap/issues/1760)) ([cfdac5c](https://github.com/unified-systems-com/grid-fixtures-tap/commit/cfdac5cbc569b529d8032d4fdfdd04e522cc47ad))

## [0.4.2](https://github.com/unified-systems-com/grid-fixtures-tap/compare/v0.4.1...v0.4.2) (2026-12-05)


### Bug Fixes

* **grift:** seeded CARES nodes inherit their dimension from core ([aa01a4f](https://github.com/unified-systems-com/grid-fixtures-tap/commit/aa01a4f51c38455601db508e53a16b800c5f107c))
* **grift:** seeded CARES nodes inherit their dimension from core ([846511f](https://github.com/unified-systems-com/grid-fixtures-tap/commit/846511f9c3efee7d146cacc03f965dbc3e110186))

## [0.4.1](https://github.com/unified-systems-com/grid-fixtures-tap/compare/v0.4.0...v0.4.1) (2026-12-03)


### Features

* cut over the canary collector to the run report (tap[#1447](https://github.com/unified-systems-com/grid-fixtures-tap/issues/1447)) ([35b8600](https://github.com/unified-systems-com/grid-fixtures-tap/commit/35b860063e4d8e0998db444068057ac7d273abe7))
* cut over to the run report (tap[#1447](https://github.com/unified-systems-com/grid-fixtures-tap/issues/1447)) ([341cc5a](https://github.com/unified-systems-com/grid-fixtures-tap/commit/341cc5ac4e19023ac6cf39c531b03f496b69b9a6))
* require core v0.6.4, the run report's release ([b8c739d](https://github.com/unified-systems-com/grid-fixtures-tap/commit/b8c739d8d429bad5166ff047bbe7da3eee6a90aa))

## [0.4.0](https://github.com/unified-systems-com/grid-fixtures-tap/compare/v0.3.7...v0.4.0) (2026-11-29)


### ⚠ BREAKING CHANGES

* needs TAP >= 0.6.0; a database holding the pre-reset chain must be reloaded.

### Features

* reset to one 0001_baseline at the TAP 0.6.0 floor ([b9618c0](https://github.com/unified-systems-com/grid-fixtures-tap/commit/b9618c0107a8bc42ecf20c17e782d75582b5f4b6))
* run configurations: the cold-boot canary cut-over ([a5f9a4b](https://github.com/unified-systems-com/grid-fixtures-tap/commit/a5f9a4bbc3306c6848cde4bf9b1227b01f64fdf0))

## [0.3.7](https://github.com/unified-systems-com/grid-fixtures-tap/compare/v0.3.6...v0.3.7) (2026-11-25)


### Bug Fixes

* raise requires_tap to 0.5.0 and run plugin-ci on tap v0.5.0 ([cf44b17](https://github.com/unified-systems-com/grid-fixtures-tap/commit/cf44b1764cd11af0014db711994606f8dd2775ab))
* ship the history event-time migration ([75f05f0](https://github.com/unified-systems-com/grid-fixtures-tap/commit/75f05f00a10b170c1eb835910c49374fd2b119e8))
* ship the history event-time migration (tap[#1374](https://github.com/unified-systems-com/grid-fixtures-tap/issues/1374)) ([299a38f](https://github.com/unified-systems-com/grid-fixtures-tap/commit/299a38f23b8f7f5b441b3e50f6c086826ced2218))

## [0.3.6](https://github.com/unified-systems-com/grid-fixtures-tap/compare/v0.3.5...v0.3.6) (2026-11-25)


### Bug Fixes

* **grift:** write the format "1" header from core's build_header in the canary ([c3fe5aa](https://github.com/unified-systems-com/grid-fixtures-tap/commit/c3fe5aad9f58bfa952f5d6e89d7ac7666b6ad4fe))
* **grift:** write the format "1" header from core's build_header in the canary ([0e1642d](https://github.com/unified-systems-com/grid-fixtures-tap/commit/0e1642df7cd45637dc92e45a061474e38de60a52))

## [0.3.5](https://github.com/unified-systems-com/grid-fixtures-tap/compare/v0.3.4...v0.3.5) (2026-11-24)


### Bug Fixes

* ship the spine-copies migration and restamp the GRIFT document at format "1" ([6d56635](https://github.com/unified-systems-com/grid-fixtures-tap/commit/6d5663542fd111631c67f6d496f22b932f9f5569))
* ship the spine-copies migration for core v0.4.9 ([e0257df](https://github.com/unified-systems-com/grid-fixtures-tap/commit/e0257df4baaf5f80ce594e8af97af3eaa8da497e))

## [0.3.4](https://github.com/unified-systems-com/grid-fixtures-tap/compare/v0.3.3...v0.3.4) (2026-11-17)


### Bug Fixes

* **grid_fixtures:** give the dimension seed batch its required edges list ([#29](https://github.com/unified-systems-com/grid-fixtures-tap/issues/29)) ([aad6560](https://github.com/unified-systems-com/grid-fixtures-tap/commit/aad6560d4f71835baa2ada06b672e4189dfed0f9))

## [0.3.3](https://github.com/unified-systems-com/grid-fixtures-tap/compare/v0.3.2...v0.3.3) (2026-11-13)


### Features

* **grid_fixtures:** seed the tap.playground dimension node ([#27](https://github.com/unified-systems-com/grid-fixtures-tap/issues/27)) ([b29f569](https://github.com/unified-systems-com/grid-fixtures-tap/commit/b29f5697c8f542f95310d7a9be3b424ff2cabcc1))

## [0.3.2](https://github.com/unified-systems-com/grid-fixtures-tap/compare/v0.3.1...v0.3.2) (2026-11-05)


### Bug Fixes

* **boot:** pin the commit beside every git source's rev in the CI record ([43f14ac](https://github.com/unified-systems-com/grid-fixtures-tap/commit/43f14ac35884bf768bb5678febf73e23b5a74d50))
* **boot:** pin the commit beside every git source's rev in the CI record [via bom-bom] ([81bd058](https://github.com/unified-systems-com/grid-fixtures-tap/commit/81bd058761a7576bc91b44126ecf3f8287e7ba5a))
* **build:** release the renamed distribution as 0.3.2 ([d0eaae6](https://github.com/unified-systems-com/grid-fixtures-tap/commit/d0eaae6e7e6e1d8aeeecf7c92188b681fde42be4))
* **build:** release the renamed distribution as 0.3.2 ([d77827d](https://github.com/unified-systems-com/grid-fixtures-tap/commit/d77827d92346693212c28f7517ea914058179f98))
