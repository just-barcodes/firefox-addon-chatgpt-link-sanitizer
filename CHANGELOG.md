# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.2] - 2026-12-19

### Changed

- New add-on icon.

## [0.1.1] - 2026-12-19

### Changed

- First version submitted for public listing on addons.mozilla.org. The addon code is unchanged
  from 0.1.0.
- Updated development dependencies and added npm overrides that pin patched versions of
  `minimatch` and `css-what`.

## [0.1.0] - 2026-09-14

### Added

- Network-level rule that strips `utm_source=chatgpt.com` from navigations.
- Content script on chatgpt.com that rewrites link hrefs in the page.
