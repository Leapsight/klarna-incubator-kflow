# Changelog

## [1.3.0] - 2026-12-23

### Changed
- Upgrade of the following dependencies in order to support OTP 29
    - brod
    - snabbkaffe
    - prometheus
    - cowboy
    - proper
- OTP 27 is now the minimum supported version (`cowlib` 2.20, required by `cowboy` 2.19, does not compile on OTP 26).
- `proper` is now pinned to version 1.5.0 from Hex.
- `kflow_chunks_to_file_SUITE` uses `versity/versitygw` (POSIX backend) instead of MinIO as the S3 test server, because the `minio/minio` and `minio/mc` images are no longer available on Docker Hub.

### Fixed
- Preserve `kflow_pipe_crash` exit reason on unexpected callback failures in `kflow_pipe` (fixing the variable match without reporting crashes as `normal`).
- Update Snabbkaffe calls in `kflow_trace_specs` and `kflow_pipe_SUITE` for Snabbkaffe 1.0.11 compatibility.
- Update `kflow_kafka_test_helper` for kafka_protocol 4: `create_topic/2` and `get_acked_offsets/1` used field names that kafka_protocol 4 renamed, so the Kafka, Kafka retransmit, Postgres and sysmon suites skipped all their cases.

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
