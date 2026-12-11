# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/).

## [Unreleased]

## [1.0.1] - 2026-12-11

### Changed

- Internal modernisation with Rector: final service classes are `readonly`, `instanceof` checks replace `null`
  comparisons. No behaviour change.
- Development only: PHPUnit 11.5, 12.5 and 13.4 are allowed besides 10.5; the CI runs Symfony 7.4 instead of 6.4 and
  runs the non-unit suite even when the unit suite fails.

## [1.0.0] - 2026-10-12

- First release.
