# SOP: Least-privilege automation

> **PROVISIONAL** until the OpenMBEE maintainers approve it. Rendered by `scripts/wiki.py` from the commit named in the sidebar; never edit this wiki by hand: each publish replaces it. From [`data/policies/workflow-least-privilege.yaml`](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/workflow-least-privilege.yaml) ([propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/workflow-least-privilege.yaml "Opens a pull request to data/policies/workflow-least-privilege.yaml in the repository; this wiki is not edited")). To propose a change, open a pull request to the model file linked on each row ([how](Home#how-to-propose-a-change)).


Tools from version 1.0, and the registry, give their GitHub Actions workflows read-only access by default, and set up workflows following GitHub's hardening guidance.

**Applies to:** tool at incubating, tool at graduated, governance at incubating (nothing yet), governance at graduated (the administration of the Open-MBEE GitHub organization and its .github repository (WP5c OD4), and repo-registry once it is accepted as the canonical source). Your repository's type and stage are in [registry.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/registry.yaml); the stages are explained in [lifecycle-stage-map.md](https://github.com/Open-MBEE/repo-registry/blob/main/docs/lifecycle-stage-map.md), and the full table is in [Policies](Policies).

## Set up

1. Go to Settings, then Actions, then General.
2. Under Workflow permissions, choose Read repository contents and packages permissions.
3. In each workflow, give each job only the permissions it needs, using the `permissions:` key.
4. Follow GitHub's security hardening guide for Actions (https://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions), then record the attestation below.

## Automated checks

The registry checks these itself. A check it can't read shows as yellow (can't tell), never as off.

- **default-token-read**: `GET /repos/{owner}/{repo}/actions/permissions/workflow -> default_workflow_permissions == read` (needs Administration: read)

## Attested checks

- **workflows-hardened**: Workflows follow GitHub's security hardening guide for Actions: text that outside contributors control (such as pull request titles) is never run as a command, code from outside contributors' pull requests is never run with write access or secrets, and each job asks only for the permissions it needs.

How to attest: add this entry to your repository's `ATTESTATIONS.yaml`, at its root, and renew it for each release
([attestations-format.md](https://github.com/Open-MBEE/repo-registry/blob/main/docs/attestations-format.md)). An entry counts only if its `release` names the release being checked (or `none` before the first release), and the last change to the file was committed by a code owner of the repository. Point to the file from the README: "Attestations: see `ATTESTATIONS.yaml`."

```yaml
attestations:
  - policy: workflow-least-privilege
    check: workflows-hardened
    attested_by: your-github-username
    date: YYYY-MM-DD
    release: vX.Y.Z           # the release this is made for, or none if there is no release yet
```

## Why

- CISA: [CISA-P-SSDF](Source-cisa#cisa-p-ssdf) (see `data/sources/cisa-practices.yaml`)
- NIST SP 800-53: [AC-6](Source-nist#ac-6) (see `data/sources/nist-800-53.yaml`)
- OpenSSF security baseline: [TI-3](Source-openssf#ti-3), [OI-1](Source-openssf#oi-1) (see `data/sources/openssf-security-baseline.yaml`)
- NIST SP 800-218 (SSDF): [PS.1](Source-ssdf#ps1) (see `data/sources/nist-800-218.yaml`)
