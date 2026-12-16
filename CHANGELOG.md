# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.3] - 2026-12-16

### Changed

- **deps:** gg v0.52.10 → v0.52.12 (GPOS/GSUB layout tables parsed once per font, glyph-mask text keeps its atlas pages — #581, by @grant-pairti; carries wgpu v0.35.12 — GLES `CopyTextureToBuffer` gogpu/wgpu#518, Metal point-list gogpu/wgpu#521 — by @samyfodil; goffi v0.6.10, webgpu v0.6.2 indirect); gpucontext v0.32.2 → v0.32.3; gputypes v0.9.3

## [0.2.2] - 2026-12-15

### Changed

- **deps:** gg v0.52.5 → v0.52.10; gpucontext v0.32.2, gputypes v0.9.3
- Requires Go 1.27 or newer (was Go 1.25).
- CI: test suite on the stable Go release plus `test-minimum` on the go.mod floor, `GOTOOLCHAIN: local`, and a README/go.mod Go-version parity check behind a single "Required checks" gate.

## [0.2.1] - 2026-08-26

### Changed

- **deps:** gg v0.52.3 → v0.52.5 (raster device scale fix, recording DrawStringAnchored anchor fix)

## [0.2.0] - 2026-08-25

### Added

- **Clip path intersection** (#3, @besmpl) — successive `SetClip` calls now generate nested `<g clip-path="...">` groups for correct SVG intersection semantics

### Fixed

- **SVG transform matrix order** (#2, @besmpl) — coefficient order corrected to match SVG `matrix(a,b,c,d,e,f)` spec
- **Image source rectangles** (#1, @besmpl) — `DrawImage` now honors crop rectangles in SVG output
- **Path API migration** — updated from `Path.Elements()` to `Path.Iterate()` for gg v0.52.3 compatibility

### Changed

- **deps:** gg v0.23.0 → v0.52.3, gpucontext v0.6.0 → v0.28.0, gputypes v0.2.0 → v0.5.2
- **style:** replaced `WriteString(Sprintf)` with `Fprintf` (QF1012)

[0.2.0]: https://github.com/gogpu/gg-svg/releases/tag/v0.2.0

## [0.1.0] - 2026-02-03

### Added

- **SVG Backend** for gg's recording system
  - `Backend` — implements `recording.Backend`, `recording.WriterBackend`, `recording.FileBackend`
  - Auto-registration via blank import (`import _ "github.com/gogpu/gg-svg"`)
  - Solid color fills and strokes
  - Linear and radial gradients (with spread modes)
  - Path operations (fill, stroke, clip)
  - Transformations (matrix)
  - Stroke styles (width, cap, join, dash patterns)
  - State management (Save/Restore via groups)
  - Text rendering
  - Image embedding (PNG data URI)
  - XML escaping for security

- **Output Format**
  - Standard SVG 1.1 with XML declaration
  - SVG namespace
  - Definitions section for gradients and clip paths
  - Proper attribute encoding

- **Project Infrastructure**
  - LICENSE (MIT)
  - CONTRIBUTING.md
  - CODE_OF_CONDUCT.md
  - SECURITY.md
  - GitHub Actions CI (build, test, lint on Linux/macOS/Windows)
  - golangci-lint configuration

### Notes

- Pure Go implementation (no external dependencies beyond gg)
- Sweep gradients fallback to first stop color (SVG limitation)
- Text uses default font (custom font embedding not supported)
- Images are embedded as PNG data URIs (increases file size)
- Part of the [gogpu](https://github.com/gogpu) ecosystem

[0.1.0]: https://github.com/gogpu/gg-svg/releases/tag/v0.1.0
