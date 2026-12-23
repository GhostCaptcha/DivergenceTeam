# Divergence Team

Security research team.

## Team

- **Mirko Stevic** — [@GhostCaptcha](https://github.com/GhostCaptcha)
- **Antonio Tinelli**

## Advisories & CVEs

Maintained list of vulnerabilities reported by Divergence Team.

| Status | CVE | GHSA / report | Project | Vulnerability | Reported by |
|---|---|---|---|---|---|
| CVE requested — pending | — | [GHSA-frr4-4vqg-hwf3](https://github.com/GhostCaptcha/quickzip/security/advisories/GHSA-frr4-4vqg-hwf3) | `quickzip` <= 0.1.0 | Zip Slip path traversal in `extract_archive()` | Mirko Stevic, Antonio Tinelli, Divergence Team |
| Reported — issue [#4611](https://github.com/codalab/codalab-worksheets/issues/4611) | — | CodaLab Worksheets #4611 | `codalab-worksheets` <= 1.7.7 | Path traversal: `un_tar_directory()` containment check prefix bypass | Mirko Stevic, Antonio Tinelli, Divergence Team |
| Reported — issue [#239](https://github.com/alephdata/memorious/issues/239) | — | Memorious #239 | `memorious` <= 2.6.5 | Path traversal in `extract_tar()` via nested `..` segments | Mirko Stevic, Antonio Tinelli, Divergence Team |
| Private report — triage | — | [GHSA-3f4c-crwp-9x84](https://github.com/glotzerlab/signac/security/advisories/GHSA-3f4c-crwp-9x84) | `signac` <= 2.4.2 (Python < 3.12) | Tar path traversal in `import_into_project()` (`tarfile.extractall` without filter) | Mirko Stevic, Antonio Tinelli, Divergence Team |
| Private report — triage (critical 9.8) | — | [GHSA-vw73-g34q-r74c](https://github.com/Stefal/rtkbase/security/advisories/GHSA-vw73-g34q-r74c) | `rtkbase` <= 2.7.0 (unauth Socket.IO password change → login → update tar root script exec); v2.7.1 needs login (default `admin`, 8.8) | Update archive upload → root code execution / tar path traversal | Mirko Stevic, Antonio Tinelli, Divergence Team |
| Private report — triage (High 7.5) | — | [GHSA-rpwj-4r77-2q7j](https://github.com/jupyter/nbviewer/security/advisories/GHSA-rpwj-4r77-2q7j) | `nbviewer` <= 1.0.1 | GitHub/Gist provider API path traversal leaks private repos/secret gists via deployment token | Mirko Stevic, Antonio Tinelli, Divergence Team |
| Private report — triage (High 8.1) | — | [GHSA-qr42-q7q4-xg85](https://github.com/bunkerity/bunkerweb/security/advisories/GHSA-qr42-q7q4-xg85) | `bunkerweb` 1.6.0–1.6.20 (Quickstart/wizard layout) | Unauthenticated admin creation via public `/setup` wizard (first-visitor-wins bootstrap; AC:H 8.1, 9.8 conditional on AC:L) | Mirko Stevic, Antonio Tinelli, Divergence Team |
| Private report — triage (critical 9.8) | — | [GHSA-8gj7-2xfj-rg89](https://github.com/openwrt/asu/security/advisories/GHSA-8gj7-2xfj-rg89) | `openwrt/asu` main (commit de08b1d; non-empty `repository_allow_list`) | Unauthenticated allow-list bypass via dot-segments → attacker package execution in build container | Mirko Stevic, Antonio Tinelli, Divergence Team |
| Private report — triage (critical 9.9) | — | [GHSA-23wp-jcw4-m9qc](https://github.com/bentoml/BentoML/security/advisories/GHSA-23wp-jcw4-m9qc) | `bentoml/BentoML` >= 1.4.19 | Unauth SSRF bypass of CVE-2025-54381 fix (CGNAT 100.64.0.0/10 passes `make_safe_connect`) | Mirko Stevic, Antonio Tinelli, Divergence Team |

_Last updated: 2026-12-23. Update this table whenever a report status changes or a CVE ID is assigned._

## Maintainer notes

- Add one row per advisory/CVE.
- Put the CVE ID and link to the public advisory (GHSA / NVD / CVE.org) once assigned.
- Keep affected version ranges and credit names current.
