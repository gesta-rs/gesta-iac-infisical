# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.0](https://github.com/gesta-rs/gesta-iac-infisical/compare/v0.1.0...v0.2.0) - 2026-12-26

### Other

- Lock gesta-iac 0.4.0 from crates.io
- Use gesta-iac 0.4 for infisical

## [0.1.0](https://github.com/gesta-rs/gesta-iac-infisical/releases/tag/v0.1.0) - 2026-12-25

First release, for `gesta-iac` 0.3. It replaces `gesta-infisical` 0.2.0: the README says how to move.

### Added

- `Infisical` logs in with an OIDC token when `INFISICAL_MACHINE_IDENTITY_ID` is set.
- `INFISICAL_DOMAIN` names a self-hosted instance when `INFISICAL_API_URL` is not set.
