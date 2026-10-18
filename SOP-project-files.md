# SOP: README

> **PROVISIONAL** until the OpenMBEE maintainers approve it. Rendered by `scripts/wiki.py` from the commit named in the sidebar; never edit this wiki by hand: each publish replaces it. From [`data/policies/project-files.yaml`](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/project-files.yaml) ([propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/project-files.yaml "Opens a pull request to data/policies/project-files.yaml in the repository; this wiki is not edited")). To propose a change, open a pull request to the model file linked on each row ([how](Home#how-to-propose-a-change)).


Every live repository has a README that says what it is and how to use it. (Its license is covered by license-by-type.)

**Applies to:** tool at sandbox, tool at incubating, tool at graduated, media at sandbox, media at incubating, media at graduated, research at sandbox, research at incubating, research at graduated, governance at sandbox (repo-registry today), governance at incubating (nothing yet), governance at graduated (the administration of the Open-MBEE GitHub organization and its .github repository (WP5c OD4), and repo-registry once it is accepted as the canonical source). Your repository's type and stage are in [registry.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/registry.yaml); the stages are explained in [lifecycle-stage-map.md](https://github.com/Open-MBEE/repo-registry/blob/main/docs/lifecycle-stage-map.md), and the full table is in [Policies](Policies).

## Set up

1. Add a `README.md` at the root that says what the project is and how to use it.

## Automated checks

The registry checks these itself. A check it can't read shows as yellow (can't tell), never as off.

- **readme-present**: `GET /repos/{owner}/{repo}/community/profile -> files.readme is not null` (needs Contents: read)

## Attested checks

None.

## Why

- CISA: [CISA-P-README](Source-cisa#cisa-p-readme) (see `data/sources/cisa-practices.yaml`)
- NIST SP 800-53: none (see `data/sources/nist-800-53.yaml`)
