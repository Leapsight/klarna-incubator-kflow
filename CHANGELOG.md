# Changelog

## [1.3.0] - 2026-10-06

### Changed
- Upgrade of the following dependencies in order to support OTP 29
    - brod
    - snabbkaffe
    - prometheus
    - cowboy
    - proper

### Fixed
- Preserve `kflow_pipe_crash` exit reason on unexpected callback failures in `kflow_pipe` (fixing the variable match without reporting crashes as `normal`).
- Update Snabbkaffe calls in `kflow_trace_specs` and `kflow_pipe_SUITE` for Snabbkaffe 1.0.11 compatibility.

## [1.2.0] - 2025-07-04

### Changed
- Upgrade of the following dependencies:
    - brod
    - hut
    - jsone
    - epgsql
    - bbmustache

## [1.1.0] - 2020-09-02

### Added
- kflow_postgres supports automated table partitioning

## [1.0.0] - 2020-07-24

- Initial release
