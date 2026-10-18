# SOP: Two-factor authentication for everyone

> **PROVISIONAL** until the OpenMBEE maintainers approve it. Rendered by `scripts/wiki.py` from the commit named in the sidebar; never edit this wiki by hand: each publish replaces it. From [`data/policies/org-two-factor.yaml`](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/org-two-factor.yaml) ([propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/org-two-factor.yaml "Opens a pull request to data/policies/org-two-factor.yaml in the repository; this wiki is not edited")). To propose a change, open a pull request to the model file linked on each row ([how](Home#how-to-propose-a-change)).


The organization requires two-factor authentication for every member and outside collaborator.

**Applies to:** governance at graduated (the administration of the Open-MBEE GitHub organization and its .github repository (WP5c OD4), and repo-registry once it is accepted as the canonical source). Your repository's type and stage are in [registry.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/registry.yaml); the stages are explained in [lifecycle-stage-map.md](https://github.com/Open-MBEE/repo-registry/blob/main/docs/lifecycle-stage-map.md), and the full table is in [Policies](Policies).

## Set up

1. An organization owner opens the organization's Settings, then Authentication security.
2. Turn on Require two-factor authentication for everyone in the organization, after steps 3 and 4.
3. Before turning it on, find who hasn't set it up yet: on the organization's People page (and the Outside collaborators page), filter by "2FA" to list those without two-factor authentication. Owners can see this list.
4. Ask each of them to turn it on (on GitHub: their profile picture, then Settings, then Password and authentication), and give them a date. When the requirement starts, GitHub removes outside collaborators who still haven't, and members without it lose access until they set it up.

## Automated checks

The registry checks these itself. A check it can't read shows as yellow (can't tell), never as off.

- **two-factor-required**: `GET /orgs/{org} -> two_factor_requirement_enabled == true (returned only to owners: yellow otherwise)` (needs organization owner (Administration: read))

## Attested checks

None.

## Why

- CISA: none (see `data/sources/cisa-practices.yaml`)
- NIST SP 800-53: [IA-2(1)](Source-nist#ia-21) (see `data/sources/nist-800-53.yaml`)
- OpenSSF security baseline: [SB-2](Source-openssf#sb-2) (see `data/sources/openssf-security-baseline.yaml`)
