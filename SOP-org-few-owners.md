# SOP: Few owners

> **PROVISIONAL** until the OpenMBEE maintainers approve it. Rendered by `scripts/wiki.py` from the commit named in the sidebar; never edit this wiki by hand: each publish replaces it. From [`data/policies/org-few-owners.yaml`](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/org-few-owners.yaml) ([propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/org-few-owners.yaml "Opens a pull request to data/policies/org-few-owners.yaml in the repository; this wiki is not edited")). To propose a change, open a pull request to the model file linked on each row ([how](Home#how-to-propose-a-change)).


The organization has two or three owners, no more. Owners can do anything to every repository and to the organization itself, so the role is kept small.

**Applies to:** governance at graduated (the administration of the Open-MBEE GitHub organization and its .github repository (WP5c OD4), and repo-registry once it is accepted as the canonical source). Your repository's type and stage are in [registry.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/registry.yaml); the stages are explained in [lifecycle-stage-map.md](https://github.com/Open-MBEE/repo-registry/blob/main/docs/lifecycle-stage-map.md), and the full table is in [Policies](Policies).

## Set up

1. List the owners: organization People page, filtered by role Owner.
2. Decide, under the maintainer policy, which two or three people keep the owner role.
3. Give everyone else the power they actually need instead, for example admin on specific repositories through a team, or the security manager role (a GitHub organization role that can manage security settings and alerts on every repository without owning the organization; see https://docs.github.com/en/organizations/managing-peoples-access-to-your-organization-with-roles/managing-security-managers-in-your-organization).
4. An owner changes the others' role to Member.

## Automated checks

The registry checks these itself. A check it can't read shows as yellow (can't tell), never as off.

- **owner-count**: `GET /orgs/{org}/members?role=admin -> between 2 and 3 members` (needs organization member (Members: read))

## Attested checks

None.

## Why

- CISA: none (see `data/sources/cisa-practices.yaml`)
- NIST SP 800-53: [AC-6(5)](Source-nist#ac-65) (see `data/sources/nist-800-53.yaml`)
- OpenSSF security baseline: [TI-3](Source-openssf#ti-3) (see `data/sources/openssf-security-baseline.yaml`)
