# changelog

[![Keep a Changelog](https://img.shields.io/badge/Keep%20a%20Changelog-1.0.0-informational)](https://keepachangelog.com/en/1.0.0/)
[![Semantic Versioning](https://img.shields.io/badge/Semantic%20Versioning-2.0.0-informational)](https://semver.org/spec/v2.0.0.html)
![clq validated](https://img.shields.io/badge/clq-validated-success)

Keep the newest entry at top, format date according to ISO 8601: `YYYY-MM-DD`.

Categories, defined in [changemap.json](.github/clq/changemap.json):

- *major* release trigger:
  - `Changed` for changes in existing functionality.
  - `Removed` for now removed features.
- *minor* release trigger:
  - `Added` for new features.
  - `Deprecated` for soon-to-be removed features.
- *bugfix* release trigger:
  - `Fixed` for any bugfixes.
  - `Security` in case of vulnerabilities.

## [Unrelease]

## [1.6.0] - 2026-12-13

### Added

- Bump `denisa/clq` from 1.8.28 to 1.10.0 and support the `releaseWithUnreleased` option.

## [1.5.3] - 2026-12-12

### Fixed

- Bump `denisa/clq` from 1.8.28 to 1.9.1

## [1.5.2] - 2026-11-15

### Fixed

- Bumps `super-linter/super-linter` from 8 to 9

## [1.5.1] - 2026-06-23

### Fixed

- `clq-action` relies directly on the `github.event_name` to decide if it has to validate against previous version.
- Bump `actions/checkout` from 6 to 7

## [1.5.0] - 2026-05-03

### Added

- Option to validate in a pull-request that a changelog introduces a single new version.
- Fix GitHub workflow command syntax.
- Add missing permissions `statuses: write` to the lint job.
- Add initial validation of the file format, before extracting any information from it.

### Fixed

- Bump `denisa/clq` from 1.8.24 to 1.8.28
- Bump `actions/upload-artifact` from 6 to 7

## [1.4.10] - 2025-12-20

### Fixed

- Bump `actions/checkout` from 5 to 6
- Bump `actions/upload-artifact` from 4 to 6
- Bump `koalaman/shellcheck` from 0.9.0 to 0.11.0
- `Makefile` reads the super-linter version from the workflow
- New `Makefile` target `lint` runs all linters
- Disable Black, Ruff, Biome
- Configuration file renamed to default name `.markdown-lint.yml`
- Bump `denisa/clq` to 1.8.24 in the action and during the build

## [1.4.9] - 2025-09-06

### Fixed

- Bump `actions/checkout` from 4 to 5
- Bump `super-linter/super-linter` from 7 to 8
- Align Makefile target with project name `super-linter`
- Bump `denisa/clq` from 1.8.19 to 1.8.22
- Badge for the linting step removed as the workflow was merged with ci

## [1.4.8] - 2025-06-24

### Fixed

- Rely on Rulesets, not branch name, to decide when to validate the changelog.
- Skip builds on draft pull request
- Add ci and lint badges to the readme page
- Improve example code
- `.ecrc` is now unsupported, renamed to `.editorconfig-checker.json`

## [1.4.7] - 2025-04-27

### Fixed

- Bump `clq` from 1.8.17 to 1.8.19.
- Turn on trace and verbose mode when the workflow is running GitHub debug flag

## [1.4.6] - 2025-03-02

### Fixed

- Bump clq from 1.8.1 to 1.8.17.

## [1.4.5] - 2024-11-03

### Fixed

- Fixed typo in badge name.

## [1.4.4] - 2024-08-20

### Fixed

- Bump `super-linter/super-linter` from 6 to 7
- Disable `prettier`, its opinion differs too much
- Remove reference to the Docker ecosystem from Dependabot

## [1.4.3] - 2024-08-16

### Fixed

- Restore checkov
- Reduce permissions in the various workflows
- Correct a few natural language issues

## [1.4.2] - 2024-06-02

### Fixed

- Bump `super-linter/super-linter` from 5 to 6

## [1.4.1] - 2024-01-20

### Fixed

- Bump `actions/upload-artifact` from 3 to 4
- Define emoji to include in the release notes
- Capitalize all change items in this changelog

## [1.4.0] - 2023-12-05

### Added

- Update clq to 1.8.1 so that the generated changelog can now include emoji.

## [1.3.5] - 2023-09-27

### Fixed

- Introduce superlinter

## [1.3.4] - 2023-09-09

### Fixed

- Improve sample jobs in the `README.md`
- Bump `denisa/clq` from 1.7.10 to 1.7.11

## [1.3.3] - 2023-09-05

### Fixed

- Bump `actions/checkout` from 3 to 4

## [1.3.2] - 2023-04-08

### Fixed

- Bump `denisa/clq` from 1.7.3 to 1.7.10
- Handle multi-line output to `$GITHUB_OUTPUT`

## [1.3.1] - 2023-01-14

### Fixed

- Convert from `::set-output` to `>> $GITHUB_OUTPUT` as per [deprecation notice](https://github.blog/changelog/2022-10-11-github-actions-deprecating-save-state-and-set-output-commands/)
- Track actions’ major version changes only

## [1.3.0] - 2022-12-26

### Added

- The new optional argument `dockerProxy` makes it possible to fetch the clq Docker image
  through a proxy and bypass rate limiting.

### Fixed

- Use `denisa/semantic-tag-helper`

## [1.2.3] - 2022-12-26

### Fixed

- Bump `denisa/clq` from 1.7.1-alpine to 1.7.3-alpine
- Bump `koalaman/shellcheck` from v0.8.0 to v0.9.0
- Bump `ncipollo/release-action` from 1.10.0 to 1.12.0
- Bump `actions/checkout` from 3.0.2 to 3.2.0

## [1.2.2] - 2022-08-30

### Fixed

- Bump `denisa/clq` from 1.6.3-alpine to 1.7.1-alpine
- Minor documentation improvements

## [1.2.1] - 2022-05-25

### Fixed

- Properly joins all lines in the body with an escaped newline %0A

## [1.2.0] - 2022-05-13

### Added

- Use option changeMap to specify a changeMap to use instead of the default.
- A custom `changemap.json` for use by the `CHANGELOG.md`, and rewrite the category changes
  to conform.

### Fixed

- Bump `denisa/clq` from 1.6.2-alpine to 1.6.3-alpine

## [1.1.3] - 2022-05-08

### Fixed

- Rename GitHub branch to `main`

## [1.1.2] - 2022-05-07

### Fixed

- When creating all tags, creates either version or (tries to create) prerelease tags
- Bump `denisa/clq` from 1.6.1-alpine to 1.6.2-alpine

## [1.1.1] - 2022-04-30

### Fixed

- Create all tags include prerelease version
- Examples in `README.md` were not referencing the action

## [1.1.0] - 2022-04-29

### Added

- Create all tags (major/minor/patch, major/minor, major)

### Fixed

- Add `.editconfig`
- Bump `actions/checkout` from 2.3.1 to 3.0.2
- Bump `denisa/clq` from 1.3.0-alpine to 1.6.1-alpine
- Change to `ncipollo/release-action`

## [1.0.2] - 2020-07-25

### Fixed

- Examples have the proper `uses:` statement

## [1.0.1] - 2020-07-23

### Fixed

- Removed steps to publish clq binaries from workflows

## [1.0.0] - 2020-07-23

### Added

- Initial clq action
