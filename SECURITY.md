# Security Policy

## Scope
This policy covers the reference Rego v1 runtime gate, canonical JCS/SHA-256 compiler logic, and conformance test vectors in the Business Impact Governance Framework (BIGF) v3.0 repository.

## Supported Versions
| Version | Status | Zenodo DOI |
| :--- | :--- | :--- |
| **v3.0** | Active / Current | `10.5281/zenodo.25234440` |
| **v2.8.1** | Superseded Baseline | `10.5281/zenodo.25012738` |
| **<= v2.4** | Legacy / Archived | — |

## Reporting a Vulnerability or Policy Bypass
If you discover a policy bypass, canonicalization flaw, sub-quota arithmetic edge case, or deterministic gate vulnerability:
1. **Do not** open a public GitHub issue with exploit details.
2. Report findings privately via GitHub Security Advisories (**Security and quality → Advisories → Report a vulnerability**) or directly via LinkedIn DM to [Erkki Laine](https://www.linkedin.com/in/erkki-laine/).
3. Include the input vector, policy configuration, expected gate state (`403 HALT` / `UNCERTAIN_QUARANTINED`), and observed output.
