# SOP: Block secrets from being pushed

> **PROVISIONAL** until the OpenMBEE maintainers approve it. Rendered by `scripts/wiki.py` from the commit named in the sidebar; never edit this wiki by hand: each publish replaces it. From [`data/policies/secret-protection.yaml`](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/secret-protection.yaml) ([propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/secret-protection.yaml "Opens a pull request to data/policies/secret-protection.yaml in the repository; this wiki is not edited")). To propose a change, open a pull request to the model file linked on each row ([how](Home#how-to-propose-a-change)).


Tools from version 1.0, and the registry, turn on push protection, so that GitHub blocks a push that contains a password, key or token.

**Applies to:** tool at incubating, tool at graduated, governance at incubating (nothing yet), governance at graduated (the administration of the Open-MBEE GitHub organization and its .github repository (WP5c OD4), and repo-registry once it is accepted as the canonical source). Your repository's type and stage are in [registry.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/registry.yaml); the stages are explained in [lifecycle-stage-map.md](https://github.com/Open-MBEE/repo-registry/blob/main/docs/lifecycle-stage-map.md), and the full table is in [Policies](Policies).

## Set up

1. Go to the repository's Settings, then Advanced Security (or Code security).
2. Turn on Secret Protection, if it is offered, and Push protection.
3. Push protection then blocks any push that contains a detected password, key or token.

## Automated checks

The registry checks these itself. A check it can't read shows as yellow (can't tell), never as off.

- **push-protection-on**: `GET /repos/{owner}/{repo} -> security_and_analysis.secret_scanning_push_protection.status == enabled (the block is absent without admin read: yellow, not off)` (needs Administration: read)

## Attested checks

None.

## Why

- CISA: [CISA-P-SECRET-DETECT](Source-cisa#cisa-p-secret-detect), [CISA-P-PREPUB-REVIEW](Source-cisa#cisa-p-prepub-review) (see `data/sources/cisa-practices.yaml`)
- NIST SP 800-53: [IA-5(7)](Source-nist#ia-57) (see `data/sources/nist-800-53.yaml`)
- OpenSSF security baseline: [TI-2](Source-openssf#ti-2) (see `data/sources/openssf-security-baseline.yaml`)
