# Security Policy

## Supported Versions

Only the latest commit on the default branch (`main`) is maintained with documentation and security/safety corrections.

## Reporting a Vulnerability or Critical Safety Issue

Please **do not** open a public issue for security vulnerabilities, exposed credentials/PII in captures, or dangerous protocol errors (such as a misdocumented register or command that could damage hardware or disable BMS protections).

Report privately via GitHub: **Security → Report a vulnerability** (Private Vulnerability Reporting) on this repository. Include:

- Affected file path and commit hash
- Details of the issue (e.g., exposed secret/PII, unsafe command documentation, or workflow issue)
- Impact assessment (hardware safety, privacy, or repository security)

You can expect an initial acknowledgement within 7 days. Confirmed issues will be addressed on a priority basis.

## Scope Notes

- **Hardware safety**: Write/control commands (MOSFET switching, charge/discharge parameter changes, calibration, shutdown) can damage live battery packs or create a fire hazard. Always mark them clearly and prefer read-only polling.
- **Privacy in captures**: Redact serial numbers, MAC addresses, passwords, and Bluetooth passcodes before committing captures (replace with `X` or obviously fake values; see [`CONTRIBUTING.md`](CONTRIBUTING.md)).
- **Secrets**: Never commit `.env` files, API keys, or private keys. If a secret was committed, rotate it immediately — removing it from git history alone is not sufficient.
- **Automation**: GitHub Actions and git submodules are monitored via Dependabot; see [`.github/dependabot.yml`](.github/dependabot.yml).
