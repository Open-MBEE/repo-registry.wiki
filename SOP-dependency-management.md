# SOP: Know and watch your dependencies

> **PROVISIONAL** until the OpenMBEE maintainers approve it. Rendered by `scripts/wiki.py` from the commit named in the sidebar; never edit this wiki by hand: each publish replaces it. From [`data/policies/dependency-management.yaml`](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/dependency-management.yaml) ([propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/dependency-management.yaml "Opens a pull request to data/policies/dependency-management.yaml in the repository; this wiki is not edited")). To propose a change, open a pull request to the model file linked on each row ([how](Home#how-to-propose-a-change)).


Tools from version 1.0, and the registry, turn on Dependabot alerts and publish a short dependency policy: how new dependencies are chosen and how they are kept up to date. Services the project provides pin their direct dependencies.

**Applies to:** tool at incubating, tool at graduated, governance at incubating (nothing yet), governance at graduated (the administration of the Open-MBEE GitHub organization and its .github repository (WP5c OD4), and repo-registry once it is accepted as the canonical source). Your repository's type and stage are in [registry.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/registry.yaml); the stages are explained in [lifecycle-stage-map.md](https://github.com/Open-MBEE/repo-registry/blob/main/docs/lifecycle-stage-map.md), and the full table is in [Policies](Policies).

## Set up

1. Go to Settings, then Advanced Security (or Code security), and turn on Dependabot alerts.
2. Write a short dependency policy, in `CONTRIBUTING.md` or its own file: how new dependencies are chosen and how they are kept up to date.
3. If the project provides a service, pin its direct dependencies: name an exact version for each (for example 2.4.1, not 2.x).
4. Record the attestations below.

## Automated checks

The registry checks these itself. A check it can't read shows as yellow (can't tell), never as off.

- **dependabot-alerts-on**: `GET /repos/{owner}/{repo}/vulnerability-alerts -> 204 (404 means off only when the caller has admin read; otherwise yellow)` (needs Administration: read)

## Attested checks

- **dependency-policy**: A dependency policy is published (in CONTRIBUTING or its own file) and followed.
- **service-pins**: If the project provides an internet or infrastructure service, its direct dependencies are pinned: each one names an exact version (for example 2.4.1, not 2.x).

How to attest: add these entries to your repository's `ATTESTATIONS.yaml`, at its root, and renew them for each release
([attestations-format.md](https://github.com/Open-MBEE/repo-registry/blob/main/docs/attestations-format.md)). An entry counts only if its `release` names the release being checked (or `none` before the first release), and the last change to the file was committed by a code owner of the repository. Point to the file from the README: "Attestations: see `ATTESTATIONS.yaml`."

```yaml
attestations:
  - policy: dependency-management
    check: dependency-policy
    attested_by: your-github-username
    date: YYYY-MM-DD
    release: vX.Y.Z           # the release this is made for, or none if there is no release yet
  - policy: dependency-management
    check: service-pins
    attested_by: your-github-username
    date: YYYY-MM-DD
    release: vX.Y.Z           # the release this is made for, or none if there is no release yet
```

## Why

- CISA: [CISA-P-DEP-SCAN](Source-cisa#cisa-p-dep-scan), [CISA-P-CI-PATCH-AUTO](Source-cisa#cisa-p-ci-patch-auto) (see `data/sources/cisa-practices.yaml`)
- NIST SP 800-53: [RA-5](Source-nist#ra-5), [CM-8](Source-nist#cm-8) (see `data/sources/nist-800-53.yaml`)
- OpenSSF security baseline: [TI-5](Source-openssf#ti-5), [TI-6](Source-openssf#ti-6) (see `data/sources/openssf-security-baseline.yaml`)
- DoD CIO, Software Development and Open Source Software (2022), Attachment 2: [2.C(3)](Source-dodcio#2c3) (see `data/sources/dod-cio-oss-memo.yaml`)
- ISO/IEC/IEEE 12207:2026 clause [6.4.13](Source-iso12207#6413) (cited by reference)
