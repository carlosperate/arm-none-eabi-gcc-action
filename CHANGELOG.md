# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## v1.15.0 - (2026-12-16)
### Added
- New `16.2.Rel1` arm-none-eabi-gcc release.
### Fixed
- Updated deprecated macos-14 CI runner image.
### Changed
- Better CI error message when a GCC download fails.
### Security
- Security update for third party dependencies (#113, #115, #116, #117)

## v1.14.1 - (2026-10-20)
### Fixed
- Updated the `15.3.Rel2` checksums, as Arm replaced the binaries after
  release to fix the version reported by `arm-none-eabi-gcc --version` (#112).

## v1.14.0 - (2026-10-09)
### Added
- New `15.3.Rel2` arm-none-eabi-gcc release.
### Changed
- Add optional mirror/backup download URLs for the GCC releases.
- Removed URL redirection detection during action runtime, as it's unnecessary,
  so moved to CI checks.
- Improved CI checks and error messages.
### Security
- Security update for third party dependencies (#101, #103, #105, #106, #107, #108, #109, #110)

## v1.13.0 - (2026-07-06)
### Added
- New `15.3.Rel1` arm-none-eabi-gcc release. From this version Arm hosts the
  toolchain on Arm GitLab (the developer.arm.com downloads page is deprecated).
- Added SHA256 verification for toolchain downloads (#100)
### Changed
- Toolchain downloads have been moved to GitLab, which uses ephemeral AWS URLS,
  so action has been updated to correctly process them.
- Toolchain downloads page has been moved, so CI scripts have been updated.
### Security
- Security update for third party dependencies (#96, #97, #98, #99)

## v1.12.3 - (2026-04-09)
### Fixed
- Fix cache path validation error on Windows by providing require polyfill in ESM
  bundle so minimatch resolves path.sep correctly (actions/toolkit#2085) (#95).
### Changed
- As there can be OS specific issues when building the action, `test-build`
  job now runs on all supported OSes.

## v1.12.2 - 2026-04-08
### Changed
- Replace ncc with rollup, for compat with ESM-only dependencies.
- Updated most of the direct dependencies to their latest version.
### Security
- Security update for third party dependencies (#90, #91, #92, #93)

## v1.12.1 - 2026-03-19
### Changed
- Upgraded the running node version from v20 to v24 (#88 thanks @ETSells!)
- Minor refactor to switch `@actions/http-client` with `fetch` (441583d)
### Security
- Security update for third party dependencies (#85)

## v1.12.0 - 2025-12-21
### Added
- Add `15.2.Rel1` Arm GNU Toolchain release (#83)
### Changed
- Minor refactor of GCC versions data location

## v1.11.1 - 2025-11-29
### Fixed
- Arm has moved the GCC downloads to different servers.
  This action has been updated to be able to follow the URL redirections
  accordingly (#80), and the URLs have been updated (#79) (#81) (thanks @gschwaer!)
### Security
- Security update for third party dependencies (#73)

## v1.11.0 - 2025-11-02
### Added
- Add `14.3.Rel1` Arm GNU Toolchain release (#69)
### Security
- Security update for third party dependencies (#66) (#68) (#71)

## v1.10.1 - 2025-05-21
### Fixed
- Updated @actions/cache to v4 (#64). v3 is deprecated and was triggering a warning:
  Failed to restore: Cache service responded with 422
### Security
- Security update for third party dependencies (#63) (#65)

## v1.10.0 - 2024-12-12
### Added
- Add `14.2.Rel1` Arm GNU Toolchain release (#61)

## v1.9.1 - 2024-08-02
### Fixed
- In macOS arm64, if a GCC version doesn't have an arm64 release, use x86_64 instead
### Changed
- Better error message when a GCC version does not have a release for the platform

## v1.9.0 - 2024-07-15
### Added
- Add `13.3.Rel1` Arm GNU Toolchain release (#55)
- Add support for Linux arm64 GH Actions runners (#48) (thanks @leoli0605 !)
- Add support for macOS arm64 GH Actions runner
### Security
- Security update for third party dependencies (#52) (#53)

## v1.8.2 - 2024-05-29
### Changed
- Updated `@actions` `core` and `cache` dependency.

## v1.8.1 - 2024-01-29
### Changed
- Move action from node v16 to v20 (#50)

## v1.8.0 - 2023-10-31
### Added
- Add `13.2.Rel1` Arm GNU Toolchain release (#47)

## v1.7.1 - 2023-08-08
### Security
- Security update for third party dependencies.
    - https://github.com/carlosperate/arm-none-eabi-gcc-action/pull/44

## v1.7.0 - 2023-08-06
### Added
- Add `12.3.Rel1` Arm GNU Toolchain release (#43)

## v1.6.3 - 2023-07-10
### Security
- Security update for third party dependencies.
    - https://github.com/carlosperate/arm-none-eabi-gcc-action/pull/40

## v1.6.2 - 2023-06-27
### Security
- Security update for third party dependencies.
    - https://github.com/carlosperate/arm-none-eabi-gcc-action/pull/39

## v1.6.1 - 2023-04-12
### Security
- Security update for third party dependencies.
    - https://github.com/carlosperate/arm-none-eabi-gcc-action/pull/35
    - https://github.com/carlosperate/arm-none-eabi-gcc-action/pull/37

## v1.6.0 - 2022-12-28
### Added
- Add `12.2.Rel1` Arm GNU Toolchain release (#34)

## v1.5.2 - 2022-10-19
### Changed
- Updated `@actions/core` dependency to remove warnings about deprecations.
    - https://github.blog/changelog/2022-10-11-github-actions-deprecating-save-state-and-set-output-commands/
- Updated all the other dependencies as well

## v1.5.1 - 2022-08-19
### Security
- Security update for `@actions/core` dependency.
    - https://github.com/advisories/GHSA-7r3h-m5j6-3q42

## v1.5.0 - 2022-08-10
### Added
- Add `11.3.Rel1` Arm GNU Toolchain release (#25)

### Changed
- Convert GCC versions to Semver more strictly (no changes tu user facing functionality)

## v1.4.0 - 2022-04-20
### Added
- Add `11.2-2022.02` release (#24)
    - Note that on this release the toolchain has been renamed from
      "GNU Arm Embedded Toolchain" to "Arm GNU Toolchain"

### Changed
- Improve internal processing of 'latest' gcc release tag (#24)
- Updated node dependencies with security updates (#22, #23)

## v1.3.0 - 2021-11-08
### Added
- Compiler `bin/` directory path exported as an action output
- If a `path-env-var` input is provided, the compiler `bin/` directory path is
  exported as an environmental variable of that name

## v1.2.0 - 2021-11-03
### Added
- Caching is enabled for faster runs, time went down from usually around 30s
  to usually less than 5s.
- Some released did not provide MD5 values, so they have been manually
  calculated and added
- Improved documentation
- Improved testing

## v1.1.1 - 2021-10-25
### Fixed
- Updated `latest` tag to point to `10.3-2021.10`

## v1.1.0 - 2021-10-24
### Added
- Latest arm-none-eabi-gcc release: `10.3-2021.10`
- MD5 checks on the downloads

## v1.0.0 - 2021-10-19
Initial release.
