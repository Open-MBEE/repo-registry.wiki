# SOP: Code scanning

> **PROVISIONAL** until the OpenMBEE maintainers approve it. Rendered by `scripts/wiki.py` from the commit named in the sidebar; never edit this wiki by hand: each publish replaces it. From [`data/policies/static-analysis.yaml`](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/static-analysis.yaml) ([propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/static-analysis.yaml "Opens a pull request to data/policies/static-analysis.yaml in the repository; this wiki is not edited")). To propose a change, open a pull request to the model file linked on each row ([how](Home#how-to-propose-a-change)).


Tools from version 1.0, and the registry, run code scanning on every change and fix critical findings promptly.

**Applies to:** tool at incubating, tool at graduated, governance at incubating (nothing yet), governance at graduated (the administration of the Open-MBEE GitHub organization and its .github repository (WP5c OD4), and repo-registry once it is accepted as the canonical source). Your repository's type and stage are in [registry.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/registry.yaml); the stages are explained in [lifecycle-stage-map.md](https://github.com/Open-MBEE/repo-registry/blob/main/docs/lifecycle-stage-map.md), and the full table is in [Policies](Policies).

## Set up

1. Go to Settings, then Advanced Security, and set up Code scanning with the CodeQL default setup (or your own workflow).
2. Make sure it runs on pull requests and on the default branch.
3. Fix critical findings within 14 days.

## Automated checks

The registry checks these itself. A check it can't read shows as yellow (can't tell), never as off.

- **code-scanning-configured**: `GET /repos/{owner}/{repo}/code-scanning/default-setup -> state == configured, or GET .../code-scanning/analyses is not empty` (needs Administration: read; Code scanning alerts: read)
- **no-open-critical**: `GET /repos/{owner}/{repo}/code-scanning/alerts?state=open -> none with security_severity_level == critical older than 14 days` (needs Code scanning alerts: read)

## Attested checks

None.

## Why

- CISA: [CISA-P-MAINT-SCANS](Source-cisa#cisa-p-maint-scans), [CISA-P-SECURITY-REVIEW](Source-cisa#cisa-p-security-review) (see `data/sources/cisa-practices.yaml`)
- NIST SP 800-53: [SA-11(1)](Source-nist#sa-111) (see `data/sources/nist-800-53.yaml`)
- OpenSSF security baseline: [OI-2](Source-openssf#oi-2) (see `data/sources/openssf-security-baseline.yaml`)
- DoD CIO, Software Development and Open Source Software (2022), Attachment 2: [2.C(4)](Source-dodcio#2c4) (see `data/sources/dod-cio-oss-memo.yaml`)
