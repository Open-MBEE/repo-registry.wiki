# SOP: Named owners

> **PROVISIONAL** until the OpenMBEE maintainers approve it. Rendered by `scripts/wiki.py` from the commit named in the sidebar; never edit this wiki by hand: each publish replaces it. From [`data/policies/codeowners.yaml`](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/codeowners.yaml) ([propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/codeowners.yaml "Opens a pull request to data/policies/codeowners.yaml in the repository; this wiki is not edited")). To propose a change, open a pull request to the model file linked on each row ([how](Home#how-to-propose-a-change)).


Every live repository names the people who look after it, in a CODEOWNERS file. That file is the authoritative list of the repository's operators.

**Applies to:** tool at sandbox, tool at incubating, tool at graduated, media at sandbox, media at incubating, media at graduated, research at sandbox, research at incubating, research at graduated, governance at sandbox (repo-registry today), governance at incubating (nothing yet), governance at graduated (the administration of the Open-MBEE GitHub organization and its .github repository (WP5c OD4), and repo-registry once it is accepted as the canonical source). Your repository's type and stage are in [registry.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/registry.yaml); the stages are explained in [lifecycle-stage-map.md](https://github.com/Open-MBEE/repo-registry/blob/main/docs/lifecycle-stage-map.md), and the full table is in [Policies](Policies).

## Set up

1. Create `.github/CODEOWNERS` (or `CODEOWNERS` at the root, or `docs/CODEOWNERS`).
2. Name at least one person who looks after the repository, for example a line `* @your-github-username`. The people named here are the repository's operators.
3. Open the file on GitHub. If GitHub shows an error banner, fix the lines it points to.

## Automated checks

The registry checks these itself. A check it can't read shows as yellow (can't tell), never as off.

- **codeowners-present**: `GET /repos/{owner}/{repo}/contents/{.github/CODEOWNERS|CODEOWNERS|docs/CODEOWNERS} -> first of these returns 200` (needs Contents: read)
- **codeowners-valid**: `GET /repos/{owner}/{repo}/codeowners/errors -> errors is empty` (needs Contents: read)

## Attested checks

None.

## Why

- CISA: [CISA-C4-COMMUNITY](Source-cisa#cisa-c4-community) (see `data/sources/cisa-practices.yaml`)
- NIST SP 800-53: [CM-5](Source-nist#cm-5) (see `data/sources/nist-800-53.yaml`)
- DoD CIO, Software Development and Open Source Software (2022), Attachment 2: [2.C(1)](Source-dodcio#2c1) (see `data/sources/dod-cio-oss-memo.yaml`)
- OpenSSF requires at least one maintainer at Sandbox (project lifecycle).
