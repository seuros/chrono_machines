# Changelog

## [0.12.1](https://github.com/seuros/chrono_machines/compare/chrono_machines_native-v0.12.0...chrono_machines_native-v0.12.1) (2026-12-31)


### Bug Fixes

* **deps:** require magnus 0.10 and matryona-machines 0.8 ([2c6daa9](https://github.com/seuros/chrono_machines/commit/2c6daa94ebeefebd55dc46bb73f461da4473f249))

## [0.12.0](https://github.com/seuros/chrono_machines/compare/chrono_machines_native-v0.11.0...chrono_machines_native-v0.12.0) (2026-11-17)


### Features

* const shape constructors and a hint ceiling apart from the cap ([57dc398](https://github.com/seuros/chrono_machines/commit/57dc398d4213247c97e1822382277b6e49e06d4e))

## [0.11.0](https://github.com/seuros/chrono_machines/compare/chrono_machines_native-v0.10.1...chrono_machines_native-v0.11.0) (2026-11-16)


### ⚠ BREAKING CHANGES

* rebuild on Data shapes, a native Retry streak and nanosecond spans

### Features

* rebuild on Data shapes, a native Retry streak and nanosecond spans ([1301183](https://github.com/seuros/chrono_machines/commit/1301183c52c03c6ae77a0eb96f6fdbd24bf97474))


### Bug Fixes

* require deadline_machines 0.2.0 and fix Retry's class at load ([761e409](https://github.com/seuros/chrono_machines/commit/761e409a28b103b81f9b47d836d1ff8b60cb8af2))

## [0.10.1](https://github.com/seuros/chrono_machines/compare/chrono_machines_native-v0.10.0...chrono_machines_native-v0.10.1) (2026-11-01)


### Bug Fixes

* enable the rb-sys compiled fallback so new Rubies can build ([2d58288](https://github.com/seuros/chrono_machines/commit/2d5828801a84e2038bb166b44961680b59073402))

## [0.10.0](https://github.com/seuros/chrono_machines/compare/chrono_machines_native-v0.9.1...chrono_machines_native-v0.10.0) (2026-11-01)


### ⚠ BREAKING CHANGES

* `chrono_machines::fibonacci` returns f64, and `max_attempts` outside 1..255 is rejected instead of silently computed on one backend only.

### Bug Fixes

* Fibonacci backoff no longer saturates on the native backend ([213413c](https://github.com/seuros/chrono_machines/commit/213413ce86af8107396d8462449e7cebd2430e17))

## [0.9.1](https://github.com/seuros/chrono_machines/compare/chrono_machines_native-v0.9.0...chrono_machines_native-v0.9.1) (2026-10-10)


### Performance Improvements

* allocate outside the policy registry lock; adopt clippy pedantic and nursery ([80b40d8](https://github.com/seuros/chrono_machines/commit/80b40d87e5869c74b356a71425639ebf560cec4e))

## [0.9.0](https://github.com/seuros/chrono_machines/compare/chrono_machines_native-v0.8.0...chrono_machines_native-v0.9.0) (2026-10-05)


### Features

* require Ruby 4.0, magnus 0.9, Ractor-safe native ext ([316d6f5](https://github.com/seuros/chrono_machines/commit/316d6f5e3de0f58e33d0a124eec4efafefb78cab))

## [0.8.0](https://github.com/seuros/chrono_machines/compare/chrono_machines_native-v0.6.0...chrono_machines_native-v0.8.0) (2026-09-14)


### Bug Fixes

* trigger release ([02184d5](https://github.com/seuros/chrono_machines/commit/02184d51f6831f53ae6142ea5092710d456363d5))

## [0.6.0](https://github.com/seuros/chrono_machines/compare/chrono_machines_native-v0.5.0...chrono_machines_native-v0.6.0) (2026-09-14)


### Features

* **core:** delay_from - server-hinted retry delays (HTTP Retry-After)  ([#25](https://github.com/seuros/chrono_machines/issues/25)) ([2dcf987](https://github.com/seuros/chrono_machines/commit/2dcf9871939b70c053144e9fc296914a3b6105e5))

## [0.5.0](https://github.com/seuros/chrono_machines/compare/chrono_machines_native-v0.3.0...chrono_machines_native-v0.5.0) (2026-08-23)


### Features

* fix release ([ad40d8f](https://github.com/seuros/chrono_machines/commit/ad40d8f5b6629e49ba2d5f0cb7f213a1cc1e30c7))

## [0.3.0](https://github.com/seuros/chrono_machines/compare/chrono_machines_native-v0.2.3...chrono_machines_native-v0.3.0) (2026-06-24)


### Features

* **native:** make core crate no_std capable ([#15](https://github.com/seuros/chrono_machines/issues/15)) ([76129a3](https://github.com/seuros/chrono_machines/commit/76129a31ad75142641e4a29a82424ad26fb9ecd6))


### Bug Fixes

* **native:** use workspace dependency for chrono-machines in ffi ([fdeca2f](https://github.com/seuros/chrono_machines/commit/fdeca2f938e2647107793cfcf4c5c7c77e62e09b))

## [0.2.3](https://github.com/seuros/chrono_machines/compare/chrono_machines_native-v0.2.2...chrono_machines_native-v0.2.3) (2026-06-15)


### Bug Fixes

* **native:** deduplicate backoff jitter, fibonacci, and retry-failure logic ([46f861a](https://github.com/seuros/chrono_machines/commit/46f861acc7e29024fc35dafb39aaec22db33440d))

## [0.2.2](https://github.com/seuros/chrono_machines/compare/chrono_machines_native-v0.2.1...chrono_machines_native-v0.2.2) (2026-05-25)


### Bug Fixes

* remove unused Magnus embed feature ([3b0877a](https://github.com/seuros/chrono_machines/commit/3b0877a11f768a135c877980320cae53fa58cd3d))

## [0.2.1](https://github.com/seuros/chrono_machines/compare/chrono_machines_native-v0.2.0...chrono_machines_native-v0.2.1) (2026-03-19)


### Bug Fixes

* **native:** upgrade rand to 0.10 ([#10](https://github.com/seuros/chrono_machines/issues/10)) ([d7e2738](https://github.com/seuros/chrono_machines/commit/d7e2738552a98e4f528055f671cfdfbdb02b0c7a))

## [0.2.0](https://github.com/seuros/chrono_machines/compare/chrono_machines_native-v0.1.0...chrono_machines_native-v0.2.0) (2025-12-19)


### Features

* add async support, error classification ([#6](https://github.com/seuros/chrono_machines/issues/6)) ([3d6d2c6](https://github.com/seuros/chrono_machines/commit/3d6d2c6e06de58247c74cdcef94e78a099b11e31))
* add constant and fibonacci backoff strategies with native acceleration ([582ba9c](https://github.com/seuros/chrono_machines/commit/582ba9ccd84072ec4ccf5d3340eced27cc4d1925))
* Add Rust native speedup with fluent retry DSL ([#4](https://github.com/seuros/chrono_machines/issues/4)) ([ac980bf](https://github.com/seuros/chrono_machines/commit/ac980bfda450b4e63739e4dc3c19513dd989e819))


### Bug Fixes

* add Ruby 4.0.0-preview3 to test matrix ([#9](https://github.com/seuros/chrono_machines/issues/9)) ([df8a3a2](https://github.com/seuros/chrono_machines/commit/df8a3a23acf5ea37b115ab7d05936331b4ae2018))
