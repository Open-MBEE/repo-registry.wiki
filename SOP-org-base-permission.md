# SOP: Least-privilege base permission

> **PROVISIONAL** until the OpenMBEE maintainers approve it. Rendered by `scripts/wiki.py` from the commit named in the sidebar; never edit this wiki by hand: each publish replaces it. From [`data/policies/org-base-permission.yaml`](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/org-base-permission.yaml) ([propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/org-base-permission.yaml "Opens a pull request to data/policies/org-base-permission.yaml in the repository; this wiki is not edited")). To propose a change, open a pull request to the model file linked on each row ([how](Home#how-to-propose-a-change)).


Members of the organization get only read access to its repositories by default. More access is granted per repository, through teams.

**Applies to:** governance at graduated (the administration of the Open-MBEE GitHub organization and its .github repository (WP5c OD4), and repo-registry once it is accepted as the canonical source). Your repository's type and stage are in [registry.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/registry.yaml); the stages are explained in [lifecycle-stage-map.md](https://github.com/Open-MBEE/repo-registry/blob/main/docs/lifecycle-stage-map.md), and the full table is in [Policies](Policies).

## Set up

1. First, make sure everyone who needs to write keeps that access: give each repository's contributors write (or admin) through a team on that repository. Otherwise, lowering the base permission cuts them off.
2. Then an organization owner opens Settings, then Member privileges.
3. Set Base permissions to Read (or No permission).

## Automated checks

The registry checks these itself. A check it can't read shows as yellow (can't tell), never as off.

- **base-permission-read**: `GET /orgs/{org} -> default_repository_permission in (read, none) (returned only to owners: yellow otherwise)` (needs organization owner (Administration: read))

## Attested checks

None.

## Why

- CISA: none (see `data/sources/cisa-practices.yaml`)
- NIST SP 800-53: [AC-6](Source-nist#ac-6) (see `data/sources/nist-800-53.yaml`)
- OpenSSF security baseline: [TI-3](Source-openssf#ti-3) (see `data/sources/openssf-security-baseline.yaml`)
- NIST SP 800-218 (SSDF): [PS.1](Source-ssdf#ps1) (see `data/sources/nist-800-218.yaml`)
