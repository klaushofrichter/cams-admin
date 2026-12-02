# Changelog

Release notes are cut from `## [Unreleased]` by the deploy workflow, which
then empties it on `main`.

## [Unreleased]


### Changed
- Internal cleanup, no visible change: the camera-move service shares a few helpers instead of repeating them.

### Fixed
- A move request that failed on the server is handled when the source proxy sends it again, instead of being ignored for an hour.
- Cancelling a move that does not exist answers "not found" again instead of "invalid copied".
- Start move: an old refusal no longer replaces the result of a newer start.
