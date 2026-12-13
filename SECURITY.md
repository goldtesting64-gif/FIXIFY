# Security Policy

## Reporting Issues

If you discover a bug, compatibility issue, or security concern in **FIXIFY**:
- Open an Issue in this repository without attaching sensitive device logs, IMEI/serial numbers, or private keys.

## Transparency & Scope
- All shell scripts (`customize.sh`, `service.sh`, `post-fs-data.sh`, `action.sh`, `kb_sync.sh`) and WebUI source (`fixify_tricky/webroot/`) are included as readable source in this repository.
- This project runs systemlessly via Magisk, KernelSU, KernelSU Next, or APatch and does not collect or transmit personal telemetry.
- Private keybox files are intentionally excluded from this repository (`.gitignore`).
