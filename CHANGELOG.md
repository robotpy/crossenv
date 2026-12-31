# Changelog

## [1.6.3] - 2026-12-31

### Added
- CPython 3.15 stable ABI support, namely abi3t (free-threaded Python). (#165)

## [1.6.2] - 2026-10-19

### Fixed
- Restored macOS support. This was a regression in 1.6.0. (#166)

## [1.6.1] - 2025-10-24

### Fixed
- Using subinterpreters no longer results in "crossenv leaked into interpreter"
  warnings (#160)

## [1.6.0] - 2025-09-26

crossenv is now being maintained by the RobotPy development team. Thanks to
Ben Fogle for creating this useful tool!

### Added
- Package is now built using hatchling (#156)
- Support for Python 3.14 (#130)

### Fixed
- cross-expose now installs a fake wheel instead of monkey patching (#154)
- Apply packaging.tags patch to pip's vendored version (#129)
- Use --platform-tags when overriding packaging.tags
- Don't fail if arch triple isn't a triple
- Fixed compatibility with newer pip scripts
- Updated documentation

## [1.5.0] - 2024-10-05

### Added
- Support for arbitrary platform tags via --platform-tag
- Correctly handle importlib.metadata
- Correctly map powerpc architecture variants
- Support Python freethreading build

## [1.4.0] - 2022-12-11

### Added
- Support for Python 3.11

## [1.3.0] - 2022-06-14

### Added
- Support for setuptools >= 61 (#94)
- Support for Pypy (#95)

### Fixed
- Fixed typo in `mac_ver` (#91)
- `sysconfig.get_platform()` for ppc64le (#92)

## [1.2.0] - 2022-01-04

### Added
- Some support for pypy (#82, #85)
- Crossenv will optimistically continue if it cannot query the compiler. (QNX,
  etc.)

## [1.1.4] - 2021-08-27

### Added
- `--machine` argument to fine-tune apparent value of `os.uname().machine`

### Fixed
- Fixed build failure when pip runs from a zip file.
- Fixed CI build due to master -> main branch switch in CPython.

## [1.1.3]- 2021-08-21

### Fixed
- Correctly set up crossenv environment with Python 3.10

## [1.1.2]- 2021-04-03

### Fixed
- Correctly handle the case where host-python was natively built on another
  architecture.
- Get uname machine info from `HOST_GNU_TYPE` instead of the platform name. The
  latter usually uses a generic name that can cause trouble when naming wheels.

## [1.1.1] - 2021-03-28

### Added
- `--manylinux` option to opt-in to manylinux wheels, for those that actually
  wanted them.

### Fixed
- Pip shebang line was broken due to incorrectly importing site module.
- `LIBRARY_PATH` and `CPATH` environment variable can be overriden.

## [1.1.0] - 2021-03-14

### Added
- A changelog :)
- Documented the crossenv environment.
- Tests can be run in parallel using pytest-xdist.
- Test improvments: run tests where build-python == host-python, as a null
  test/corner case.
- Test improvments: Code coverage is collected as part of testing.
- Weekly tests against CPython master branch.

### Changed
- Reworked site.py and patching. Makes the code more maintainable, and fixes a
  couple of long outstanding issues.

### Fixed
- Fix machine for ppc64le.
- Many test fixes.
- Fixed an issue where shebang lines in generated scripts could exceed the
  maximum allowed in Linux.
- Disable manylinux tagging, now that it has started to appear for arm
  architectures.

[1.1.0]: https://github.com/benfogle/crossenv/compare/v1.0...v1.1.0
