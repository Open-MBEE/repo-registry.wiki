# SOP: Trustworthy releases

> **PROVISIONAL** until the OpenMBEE maintainers approve it. Rendered by `scripts/wiki.py` from the commit named in the sidebar; never edit this wiki by hand: each publish replaces it. From [`data/policies/release-integrity.yaml`](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/release-integrity.yaml) ([propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/release-integrity.yaml "Opens a pull request to data/policies/release-integrity.yaml in the repository; this wiki is not edited")). To propose a change, open a pull request to the model file linked on each row ([how](Home#how-to-propose-a-change)).


Graduated tools publish each release with a software bill of materials (SBOM), sign it, publish build provenance, and keep built executables out of the source repository.

**Applies to:** tool at graduated. Your repository's type and stage are in [registry.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/registry.yaml); the stages are explained in [lifecycle-stage-map.md](https://github.com/Open-MBEE/repo-registry/blob/main/docs/lifecycle-stage-map.md), and the full table is in [Policies](Policies).

## Set up

1. Build releases in CI (continuous integration: the automated build that runs on GitHub Actions). If you don't have a release workflow yet, start from GitHub's Actions guide for your language.
2. In that workflow, generate an SBOM (a software bill of materials: a list of everything the release contains, in SPDX or CycloneDX format), and attach it to each release.
3. Turn on Immutable releases (Settings, then General), so published releases can't be changed.
4. Sign release artifacts and publish their build record (provenance) with GitHub artifact attestations, built through a reusable workflow on GitHub-hosted runners. That combination meets SLSA Build Level 3. SLSA (Supply-chain Levels for Software Artifacts) is a standard for how far a build record can be trusted. See https://docs.github.com/en/actions/security-for-github-actions/using-artifact-attestations
5. Keep built executables out of the source repository. Build them from source in CI.
6. Record the attestations below.

## Automated checks

The registry checks these itself. A check it can't read shows as yellow (can't tell), never as off.

- **sbom-attached**: `GET /repos/{owner}/{repo}/releases/latest -> assets include a file named like *.spdx.json, *.spdx, *.cdx.json or *bom*.json` (needs Contents: read)
- **release-immutable**: `GET /repos/{owner}/{repo}/releases/latest -> immutable == true` (needs Contents: read)

## Attested checks

- **signed-with-provenance**: Release artifacts are signed, and a build record (provenance) is published with them that meets SLSA Build Level 3: built by GitHub Actions on GitHub-hosted runners through a reusable workflow, with GitHub artifact attestations.
- **no-built-executables**: The source repository holds no built executables, except test fixtures that are documented as such.

How to attest: add these entries to your repository's `ATTESTATIONS.yaml`, at its root, and renew them for each release
([attestations-format.md](https://github.com/Open-MBEE/repo-registry/blob/main/docs/attestations-format.md)). An entry counts only if its `release` names the release being checked (or `none` before the first release), and the last change to the file was committed by a code owner of the repository. Point to the file from the README: "Attestations: see `ATTESTATIONS.yaml`."

```yaml
attestations:
  - policy: release-integrity
    check: signed-with-provenance
    attested_by: your-github-username
    date: YYYY-MM-DD
    release: vX.Y.Z           # the release this is made for, or none if there is no release yet
  - policy: release-integrity
    check: no-built-executables
    attested_by: your-github-username
    date: YYYY-MM-DD
    release: vX.Y.Z           # the release this is made for, or none if there is no release yet
```

## Why

- CISA: [CISA-P-SBOM-RELEASE](Source-cisa#cisa-p-sbom-release), [CISA-P-RELEASE-MARK](Source-cisa#cisa-p-release-mark) (see `data/sources/cisa-practices.yaml`)
- NIST SP 800-53: [SR-4](Source-nist#sr-4), [SA-10(1)](Source-nist#sa-101), [SA-10(6)](Source-nist#sa-106) (see `data/sources/nist-800-53.yaml`)
- OpenSSF security baseline: [TG-5](Source-openssf#tg-5), [TG-6](Source-openssf#tg-6), [TG-7](Source-openssf#tg-7), [TG-8](Source-openssf#tg-8) (see `data/sources/openssf-security-baseline.yaml`)
- DoD CIO, Software Development and Open Source Software (2022), Attachment 2: [2.C(5)](Source-dodcio#2c5) (see `data/sources/dod-cio-oss-memo.yaml`)
- NIST SP 800-218 (SSDF): [PS.2](Source-ssdf#ps2), [PS.3](Source-ssdf#ps3) (see `data/sources/nist-800-218.yaml`)
- NIST SP 800-161 Rev. 1 (C-SCRM): [SR-4](Source-c_scrm#sr-4) (see `data/sources/nist-800-161.yaml`)
