# Security Policy

## Supported Versions

| Version | Supported |
| :--- | :--- |
| `0.1.x` | Yes |

## Reporting a Vulnerability

Please **do not** report security vulnerabilities through public GitHub issues.

Report security concerns privately via GitHub Security Advisories:

- https://github.com/Max97k/AAR/security/advisories/new

Include the affected component, reproduction steps, and potential impact. You should receive an acknowledgment within 7 days.

## Security Scope

- Android Accessibility Auto-Reader (`com.aar.reader`), on-device AccessibilityService node inspection/scrolling, and local DataStore settings.
- Third-party dependency supply chain (`CycloneDX` SBOM and `Licensee` license inventory).

## Supply-Chain & License Transparency

Releases starting with `0.1.0` attach machine-verifiable supply-chain and license compliance artifacts to GitHub Releases:

- `aar-<tag>-sbom.cdx.json` — CycloneDX 1.6 SBOM covering `releaseRuntimeClasspath` with component hashes and dependency graph.
- `aar-<tag>-licenses.json` — Complete Licensee third-party artifact and SPDX license inventory (also bundled inside the Android AAB at `assets/app/cash/licensee/artifacts.json`).
- `aar-<tag>-SHA256SUMS.txt` — SHA-256 digests for the attached compliance artifacts.
