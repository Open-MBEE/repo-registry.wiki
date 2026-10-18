# SOP: Contribution guide

> **PROVISIONAL** until the OpenMBEE maintainers approve it. Rendered by `scripts/wiki.py` from the commit named in the sidebar; never edit this wiki by hand: each publish replaces it. From [`data/policies/contributing.yaml`](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/contributing.yaml) ([propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/contributing.yaml "Opens a pull request to data/policies/contributing.yaml in the repository; this wiki is not edited")). To propose a change, open a pull request to the model file linked on each row ([how](Home#how-to-propose-a-change)).


Tools from version 1.0, media in use, and the registry itself publish a contribution guide that keeps demands on contributors small, says what kinds of contribution are welcome, says how contributions are reviewed and tested before they are merged, and asks for tests with code.

**Applies to:** tool at incubating, tool at graduated, media at incubating, media at graduated, governance at incubating (nothing yet), governance at graduated (the administration of the Open-MBEE GitHub organization and its .github repository (WP5c OD4), and repo-registry once it is accepted as the canonical source). Your repository's type and stage are in [registry.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/registry.yaml); the stages are explained in [lifecycle-stage-map.md](https://github.com/Open-MBEE/repo-registry/blob/main/docs/lifecycle-stage-map.md), and the full table is in [Policies](Policies).

## Set up

1. Add `CONTRIBUTING.md` at the root (or in `.github/`).
2. Say what kinds of contribution you welcome (for example bug reports, documentation, code).
3. Keep the demands on contributors small. If you accept code, ask for tests with each change.
4. Say how contributions are reviewed and tested before they are merged, for example who reviews them and which checks must pass.
5. Record the attestation below.

## Automated checks

The registry checks these itself. A check it can't read shows as yellow (can't tell), never as off.

- **contributing-present**: `GET /repos/{owner}/{repo}/community/profile -> files.contributing is not null` (needs Contents: read)

## Attested checks

- **contributing-content**: The contribution guide keeps requirements on contributors minimal, says which kinds of contribution are accepted, says how contributions are reviewed and tested before they are merged, and (for code) asks for tests with each change.

How to attest: add this entry to your repository's `ATTESTATIONS.yaml`, at its root, and renew it for each release
([attestations-format.md](https://github.com/Open-MBEE/repo-registry/blob/main/docs/attestations-format.md)). An entry counts only if its `release` names the release being checked (or `none` before the first release), and the last change to the file was committed by a code owner of the repository. Point to the file from the README: "Attestations: see `ATTESTATIONS.yaml`."

```yaml
attestations:
  - policy: contributing
    check: contributing-content
    attested_by: your-github-username
    date: YYYY-MM-DD
    release: vX.Y.Z           # the release this is made for, or none if there is no release yet
```

## Why

- CISA: [CISA-P-CONTRIBUTING](Source-cisa#cisa-p-contributing), [CISA-P-CONTRIB-MINIMAL](Source-cisa#cisa-p-contrib-minimal), [CISA-P-CONTRIB-TYPES](Source-cisa#cisa-p-contrib-types), [CISA-P-CONTRIB-TESTS](Source-cisa#cisa-p-contrib-tests) (see `data/sources/cisa-practices.yaml`)
- NIST SP 800-53: [SA-11](Source-nist#sa-11) (see `data/sources/nist-800-53.yaml`)
- DoD CIO, Software Development and Open Source Software (2022), Attachment 2: [3.H](Source-dodcio#3h) (see `data/sources/dod-cio-oss-memo.yaml`)
- OpenSSF requires a contributor guide to enter Incubating (project lifecycle).
