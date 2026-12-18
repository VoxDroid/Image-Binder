# Changelog

All notable historical changes to **Image Binder** are documented in this file.

## [Archived] - 2026-12-18

### Documentation
- Added archival / historical project notices across `README.md`, `CONTRIBUTING.md`, `SECURITY.md`, and `SUPPORT.md`.
- Fixed broken badge and license links (`master` branch and `LICENSE.txt`).
- Corrected the documented `.NET Framework` requirement from `4.7.2` to `4.8` to match `Binder.csproj` and `packages.config`.
- Added this `CHANGELOG.md` to record the project's historical lifecycle prior to archiving.

## [1.0.0] - 2024-01-10

### Added
- Initial Windows Forms desktop release (`ImageBinderv1.0.0.msi`) targeting `.NET Framework 4.8`.
- Drag-and-drop and folder-recursive image selection for `JPG`, `JPEG`, and `PNG` files.
- Configurable compression quality slider (1–100%) and lossless mode.
- Insertion-order and alphabetical sorting options with live preview thumbnails.
- PDF metadata fields (title, author, subject, keywords), async binding with progress bar and abort support, Always-on-Top toggle, and configurable tooltips.
