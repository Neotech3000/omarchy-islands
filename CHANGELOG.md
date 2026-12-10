# Changelog

## [Unreleased]

## [1.2.0] - 2026-12-09

### Added

- Hover-prioritized island sizing that protects the center anchor and gives the hovered section first claim on constrained width.
- Whole-widget trimming for narrow horizontal layouts, avoiding partial widget clipping and island overlap.
- Accent-colored island borders and shadows.
- Support for center-begin and center-end sections on the center island.

### Changed

- Forked as `neotech3000.islands` so it can be installed alongside the upstream plugin.
- Updated from upstream Islands 1.1.0, including Omarchy 4.6 and Qt 6.12 compatibility.
- Documented the private-repository install flow and the custom layout behavior.

### Attribution

- Based on [Islands by Daniel Lobo](https://github.com/DanielLob-o/Islands), which is MIT licensed.
- `Bar.qml` and `BarModel.js` derive from Omarchy's MIT-licensed bar.
