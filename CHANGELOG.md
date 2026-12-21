# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.7](https://github.com/judoscale/judoscale-java/compare/judoscale-java-v0.1.6...judoscale-java-v0.1.7) (2026-12-21)


### Bug Fixes

* include booted_at metadata with every report ([#14](https://github.com/judoscale/judoscale-java/issues/14)) ([6a68ad2](https://github.com/judoscale/judoscale-java/commit/6a68ad2859e82b7463b7c059e31e2b2da757ce82))

## [0.1.6](https://github.com/judoscale/judoscale-java/compare/judoscale-java-v0.1.5...judoscale-java-v0.1.6) (2026-03-05)


### Bug Fixes

* Add exponential backoff to retry attempts when sending API requests ([#12](https://github.com/judoscale/judoscale-java/issues/12)) ([26f04dc](https://github.com/judoscale/judoscale-java/commit/26f04dc685200fb0b3d29de8e1e52d229b8a9ed3))

## [0.1.5](https://github.com/judoscale/judoscale-java/compare/judoscale-java-v0.1.4...judoscale-java-v0.1.5) (2026-02-09)


### Bug Fixes

* Add `runtime_version` to report the integration/framework version ([#9](https://github.com/judoscale/judoscale-java/issues/9)) ([d21da7d](https://github.com/judoscale/judoscale-java/commit/d21da7dfa87eada0d267bac457139799da930254))

## [0.1.4](https://github.com/judoscale/judoscale-java/compare/judoscale-java-v0.1.3...judoscale-java-v0.1.4) (2026-02-03)


### Bug Fixes

* Extract common functionality into core & fix adapter metadata in reports ([#6](https://github.com/judoscale/judoscale-java/issues/6)) ([24a11db](https://github.com/judoscale/judoscale-java/commit/24a11dbcd7c3bca502ecc7f0477eb2c4d61ce5d0))
* Include container and pid metadata in reports ([#7](https://github.com/judoscale/judoscale-java/issues/7)) ([58c5224](https://github.com/judoscale/judoscale-java/commit/58c5224da63c167b5289db1d24117eec688a8eaf))

## [0.1.3](https://github.com/judoscale/judoscale-java/compare/judoscale-java-v0.1.2...judoscale-java-v0.1.3) (2026-01-29)


### Features

* Add legacy support for Spring Boot 2.x / Java 8 via a new judoscale-spring-boot-2-starter ([5d83e8b](https://github.com/judoscale/judoscale-java/commit/5d83e8bc9b124302c5a9d10c73e923e8d6ff2a16))


### Bug Fixes

* Minor bugfixes & cleanup ([757a4c8](https://github.com/judoscale/judoscale-java/commit/757a4c82e1cba269b49f039884369798ad24c512))

## [0.1.2](https://github.com/judoscale/judoscale-java/compare/judoscale-java-v0.1.1...judoscale-java-v0.1.2) (2026-01-26)


### Bug Fixes

* testing release workflow ([74ef1c1](https://github.com/judoscale/judoscale-java/commit/74ef1c196a96d0048e922af8079a2053925e2803))

## [0.1.1](https://github.com/judoscale/judoscale-java/compare/judoscale-java-v0.1.0...judoscale-java-v0.1.1) (2026-01-26)


### Features

* initial release ([c010c90](https://github.com/judoscale/judoscale-java/commit/c010c9050d12a5a3209886630325b49f87f0ba9f))


### Bug Fixes

* testing release workflow ([860e2b2](https://github.com/judoscale/judoscale-java/commit/860e2b2ef95b91a7639b29920d964b183ad1074d))

## [0.1.0](https://github.com/judoscale/judoscale-java/releases/tag/judoscale-java-v0.1.0) (2026-01-26)

### Added
- Initial release of `judoscale-core` library
- Initial release of `judoscale-spring-boot-starter`
- Request queue time measurement from `X-Request-Start` header
- Application time measurement for each request
- Utilization tracking (percentage of time processing requests)
- Automatic metric reporting to Judoscale API
- Support for Heroku, Render, and NGINX timestamp formats
- Configuration via `application.properties` or environment variables
- Sample Spring Boot application

### Configuration Options
- `judoscale.enabled` - Enable/disable the library (default: true)
- `judoscale.report-interval-seconds` - Reporting interval (default: 10)
- `judoscale.max-request-size-bytes` - Max size before ignoring queue time (default: 100000)
- `judoscale.ignore-large-requests` - Whether to ignore large requests (default: true)
