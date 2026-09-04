# Security Policy

## Supported versions

SkyComet is distributed on an **alpha** channel. Only the latest published release receives
fixes; there is no back-porting to earlier alpha builds.

| Version | Supported |
|---|---|
| Latest release on the alpha channel | Yes |
| Any earlier release | No — update first |

Installed applications check the GitHub Releases feed for signed self-updates, so the fastest
remediation for any reported issue is to take the next release.

## Reporting a vulnerability

Report privately through GitHub: open the repository's **Security** tab and choose
**Report a vulnerability**. This creates a private advisory that only the maintainer can see.

Please do not open a public issue for a suspected vulnerability.

A useful report includes:

- what an attacker can do, and what access they need to do it;
- the affected version (Help → About, or the installer file name);
- reproduction steps, ideally with the smallest input that triggers the behavior;
- relevant log output.

Redact your station's exact coordinates, callsign and serial-device identifiers from anything
you attach — none of them are needed to reproduce a defect.

### What to expect

This is a single-maintainer hobby project, so response is best-effort rather than
contractual. Expect an acknowledgement within a week. If a report is confirmed, the fix ships
in the next release and the advisory is published with credit, unless you ask otherwise.

## Scope

In scope:

- the desktop application and its update path;
- the Rust core, the Tauri command and event surface, and the SQLite persistence layer;
- how the application handles responses fetched from CelesTrak, SatNOGS and NOAA/SWPC —
  including malformed, oversized or hostile responses;
- the serial rotor protocol layer (currently gated off in alpha builds).

Out of scope:

- vulnerabilities in the upstream data providers themselves;
- issues that require an attacker to already have administrative access to the machine;
- missing hardening that has no demonstrated impact on this application.

## Design notes relevant to security

- The application ships as a single executable; there is no local web server, sidecar process
  or REST/WebSocket surface. The frontend reaches the backend only through Tauri `invoke`
  and `emit`.
- A Content-Security-Policy is enforced in the WebView.
- Every network fetcher has an explicit timeout and a named response-size limit.
- Data refreshes are non-destructive: a dataset is fully fetched and validated before it is
  applied in one transaction, so a rejected response leaves stored data untouched. The
  `src-tauri/tests/db_safety.rs` suite gates this behavior.
- Updater artifacts are signed; the signing key is held only as a repository secret and is
  never committed.
- `cargo audit` and `npm audit` run in CI on every lockfile change and on a weekly schedule.
