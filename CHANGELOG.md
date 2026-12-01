## [0.0.3] - 2026-12-01

### Changed

- The verification of the draft Release retries up to six times, five seconds apart, before the run fails.
- A draft Release that the API lists with a short delay no longer turns the release run red.
- The wording of the retry loop is pinned by the structure tests, so the retry behavior is kept by future edits.

## [0.0.2] - 2026-12-01

### Changed

- The release workflow creates the draft GitHub Release with one GitHub CLI call that attaches the wheel, the sdist and `SHA256SUMS.txt` together.
- Workflow actions are updated to versions that run on Node.js 24.

### Fixed

- Publishing a Release works when release immutability is enabled, because every file is attached while the Release is a draft.

## [0.0.1] - 2026-11-30

### Added

- Test workflow on Ubuntu, Windows and macOS, with the lowest supported Python, that also checks the public text of the repository and of pull request commit messages.
- Release workflow that builds the wheel and sdist, checks that the tag matches the files, writes `SHA256SUMS.txt`, attests the build and prepares a draft GitHub Release.
- Checks that the draft Release carries the wheel, the sdist and `SHA256SUMS.txt` before anything is published.
- A minimal module with `--version`, so that the tests and the build have something to run.
