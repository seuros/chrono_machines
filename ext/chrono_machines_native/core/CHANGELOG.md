# Changelog

## [0.13.1](https://github.com/seuros/chrono_machines/compare/chrono-machines-v0.13.0...chrono-machines-v0.13.1) (2026-12-31)


### Bug Fixes

* **deps:** require magnus 0.10 and matryona-machines 0.8 ([2c6daa9](https://github.com/seuros/chrono_machines/commit/2c6daa94ebeefebd55dc46bb73f461da4473f249))

## [0.13.0](https://github.com/seuros/chrono_machines/compare/chrono-machines-v0.12.0...chrono-machines-v0.13.0) (2026-11-17)


### Features

* const shape constructors and a hint ceiling apart from the cap ([57dc398](https://github.com/seuros/chrono_machines/commit/57dc398d4213247c97e1822382277b6e49e06d4e))

## [0.12.0](https://github.com/seuros/chrono_machines/compare/chrono-machines-v0.11.1...chrono-machines-v0.12.0) (2026-11-16)


### ⚠ BREAKING CHANGES

* rebuild on Data shapes, a native Retry streak and nanosecond spans

### Features

* rebuild on Data shapes, a native Retry streak and nanosecond spans ([1301183](https://github.com/seuros/chrono_machines/commit/1301183c52c03c6ae77a0eb96f6fdbd24bf97474))

## [0.11.1](https://github.com/seuros/chrono_machines/compare/chrono-machines-v0.11.0...chrono-machines-v0.11.1) (2026-11-06)


### Bug Fixes

* dedup retry builder failure path and test closures ([846ed9c](https://github.com/seuros/chrono_machines/commit/846ed9cf852a383ea4c5b341162685f243bd7c69))

## [0.11.0](https://github.com/seuros/chrono_machines/compare/chrono-machines-v0.10.0...chrono-machines-v0.11.0) (2026-11-06)


### Features

* Backoff tracker for loops that back off on failure and reset on success ([a415dcb](https://github.com/seuros/chrono_machines/commit/a415dcbfc4e11a038049d166fc1cfcdf60917294))


### Bug Fixes

* keep test modules out of the packaged crate ([fa18ff0](https://github.com/seuros/chrono_machines/commit/fa18ff0f9a0980d9fdcb805ae007ecff5cbac553))

## [0.10.0](https://github.com/seuros/chrono_machines/compare/chrono-machines-v0.9.0...chrono-machines-v0.10.0) (2026-11-01)


### ⚠ BREAKING CHANGES

* `chrono_machines::fibonacci` returns f64, and `max_attempts` outside 1..255 is rejected instead of silently computed on one backend only.

### Features

* honour an ambient deadline during retries ([97b24d0](https://github.com/seuros/chrono_machines/commit/97b24d0b73751a6a25f1ee703cb251ff43ed167a))


### Bug Fixes

* Fibonacci backoff no longer saturates on the native backend ([213413c](https://github.com/seuros/chrono_machines/commit/213413ce86af8107396d8462449e7cebd2430e17))
* ship the core's test files so the packaged crate builds ([89b1de5](https://github.com/seuros/chrono_machines/commit/89b1de5067b222de580d761ce17b439e8b689533))

## [0.9.0](https://github.com/seuros/chrono_machines/compare/chrono-machines-v0.8.1...chrono-machines-v0.9.0) (2026-10-14)


### ⚠ BREAKING CHANGES

* **core:** RetryError::cause() returns &E and into_cause() returns E instead of Option.

### Features

* **core:** RetryError always carries its cause ([e5222a3](https://github.com/seuros/chrono_machines/commit/e5222a3c394974ba86605944f02d820345cbae8e))

## [0.8.1](https://github.com/seuros/chrono_machines/compare/chrono-machines-v0.8.0...chrono-machines-v0.8.1) (2026-10-10)


### Performance Improvements

* allocate outside the policy registry lock; adopt clippy pedantic and nursery ([80b40d8](https://github.com/seuros/chrono_machines/commit/80b40d87e5869c74b356a71425639ebf560cec4e))

## [0.8.0](https://github.com/seuros/chrono_machines/compare/chrono-machines-v0.7.0...chrono-machines-v0.8.0) (2026-09-14)


### Bug Fixes

* trigger release ([02184d5](https://github.com/seuros/chrono_machines/commit/02184d51f6831f53ae6142ea5092710d456363d5))

## [0.7.0](https://github.com/seuros/chrono_machines/compare/chrono-machines-v0.6.0...chrono-machines-v0.7.0) (2026-09-14)


### Features

* **core:** delay_from - server-hinted retry delays (HTTP Retry-After)  ([#25](https://github.com/seuros/chrono_machines/issues/25)) ([2dcf987](https://github.com/seuros/chrono_machines/commit/2dcf9871939b70c053144e9fc296914a3b6105e5))

## [0.6.0](https://github.com/seuros/chrono_machines/compare/chrono-machines-v0.5.0...chrono-machines-v0.6.0) (2026-08-23)


### Features

* **core:** re-export rand so BackoffStrategy is implementable downstream ([dc1cf49](https://github.com/seuros/chrono_machines/commit/dc1cf494df0124032bec6aee6e4f6a33e43abbfb))

## [0.5.0](https://github.com/seuros/chrono_machines/compare/chrono-machines-v0.4.0...chrono-machines-v0.5.0) (2026-08-23)


### ⚠ BREAKING CHANGES

* **native:** add async retry driver ([#21](https://github.com/seuros/chrono_machines/issues/21))

### Features

* fix release ([ad40d8f](https://github.com/seuros/chrono_machines/commit/ad40d8f5b6629e49ba2d5f0cb7f213a1cc1e30c7))
* **native:** add async retry driver ([#21](https://github.com/seuros/chrono_machines/issues/21)) ([766f207](https://github.com/seuros/chrono_machines/commit/766f20799bcc0c36f7ca6a904fadff227549fee7))

## [0.4.0](https://github.com/seuros/chrono_machines/compare/chrono-machines-v0.3.2...chrono-machines-v0.4.0) (2026-06-24)


### Features

* **native:** make core crate no_std capable ([#15](https://github.com/seuros/chrono_machines/issues/15)) ([76129a3](https://github.com/seuros/chrono_machines/commit/76129a31ad75142641e4a29a82424ad26fb9ecd6))

## [0.3.2](https://github.com/seuros/chrono_machines/compare/chrono-machines-v0.3.1...chrono-machines-v0.3.2) (2026-06-15)


### Bug Fixes

* **native:** deduplicate backoff jitter, fibonacci, and retry-failure logic ([46f861a](https://github.com/seuros/chrono_machines/commit/46f861acc7e29024fc35dafb39aaec22db33440d))

## [0.3.1](https://github.com/seuros/chrono_machines/compare/chrono-machines-v0.3.0...chrono-machines-v0.3.1) (2026-03-19)


### Bug Fixes

* **native:** upgrade rand to 0.10 ([#10](https://github.com/seuros/chrono_machines/issues/10)) ([d7e2738](https://github.com/seuros/chrono_machines/commit/d7e2738552a98e4f528055f671cfdfbdb02b0c7a))

## [0.3.0](https://github.com/seuros/chrono_machines/compare/chrono-machines-v0.2.1...chrono-machines-v0.3.0) (2025-12-19)


### Features

* add async support, error classification ([#6](https://github.com/seuros/chrono_machines/issues/6)) ([3d6d2c6](https://github.com/seuros/chrono_machines/commit/3d6d2c6e06de58247c74cdcef94e78a099b11e31))
* add constant and fibonacci backoff strategies with native acceleration ([582ba9c](https://github.com/seuros/chrono_machines/commit/582ba9ccd84072ec4ccf5d3340eced27cc4d1925))
* Add Rust native speedup with fluent retry DSL ([#4](https://github.com/seuros/chrono_machines/issues/4)) ([ac980bf](https://github.com/seuros/chrono_machines/commit/ac980bfda450b4e63739e4dc3c19513dd989e819))
