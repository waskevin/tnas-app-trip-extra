# trip-extra for TerraMaster TOS

Offline-prepared dual-architecture materials for `linux/amd64` and `linux/arm64`.

- Upstream: https://github.com/itskovacs/TRIP
- Image: `ghcr.io/itskovacs/trip@sha256:a554617e98f6431a1e1855ad4a7d7e61ccdf22e97c62285057d635ad52063afa`
- Container port: 8000
- Prepared package: `1.0.1` (security-hardened Compose, dual architecture)
- Post-hardening ARM evidence: `publish/extra100-security-regression-arm64-20261207.json` (HTTP 200 after startup wait)
- Post-hardening x86_64 regression is pending because the test host currently has no Docker-compatible runtime.
- Submission status: offline_only_not_submitted
- App IDs: `trip-extra-tnas`, `trip-extra-tnas-arm64`
- Package version: `1.0.2`
