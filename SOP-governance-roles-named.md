# SOP: Governance roles are held openly

> **PROVISIONAL** until the OpenMBEE maintainers approve it. Rendered by `scripts/wiki.py` from the commit named in the sidebar; never edit this wiki by hand: each publish replaces it. From [`data/policies/governance-roles-named.yaml`](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/governance-roles-named.yaml) ([propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/governance-roles-named.yaml "Opens a pull request to data/policies/governance-roles-named.yaml in the repository; this wiki is not edited")). To propose a change, open a pull request to the model file linked on each row ([how](Home#how-to-propose-a-change)).


Everyone who holds governance power over the organization, its owners and its named maintainers, makes their organization membership public, so that who governs OpenMBEE is visible. Until this policy is ratified, nobody is named against their choice, and anyone may step down instead.

**Applies to:** governance at graduated (the administration of the Open-MBEE GitHub organization and its .github repository (WP5c OD4), and repo-registry once it is accepted as the canonical source). Your repository's type and stage are in [registry.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/registry.yaml); the stages are explained in [lifecycle-stage-map.md](https://github.com/Open-MBEE/repo-registry/blob/main/docs/lifecycle-stage-map.md), and the full table is in [Policies](Policies).

## Set up

1. Each owner, and each named maintainer, opens the organization's People page, finds their own name, and sets their membership to Public.
2. Anyone who prefers not to be named publicly can step down from the governance role instead. That is a choice, not a failure.

## Automated checks

The registry checks these itself. A check it can't read shows as yellow (can't tell), never as off.

- **owners-public**: `GET /orgs/{org}/members?role=admin compared with GET /orgs/{org}/public_members -> no owner has concealed membership (reported as a count only)` (needs organization member (Members: read))
- **maintainers-public**: `GET /orgs/{org}/public_members -> every person named in data/maintainers.yaml is listed` (needs public (no credential needed))

## Attested checks

None.

## Why

- CISA: [CISA-C4-COMMUNITY](Source-cisa#cisa-c4-community) (see `data/sources/cisa-practices.yaml`)
- NIST SP 800-53: none (see `data/sources/nist-800-53.yaml`)
