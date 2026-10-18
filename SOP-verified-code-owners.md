# SOP: Verified code owners

> **PROVISIONAL** until the OpenMBEE maintainers approve it. Rendered by `scripts/wiki.py` from the commit named in the sidebar; never edit this wiki by hand: each publish replaces it. From [`data/policies/verified-code-owners.yaml`](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/verified-code-owners.yaml) ([propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/verified-code-owners.yaml "Opens a pull request to data/policies/verified-code-owners.yaml in the repository; this wiki is not edited")). To propose a change, open a pull request to the model file linked on each row ([how](Home#how-to-propose-a-change)).


The code owners of a high-tier repository (graduated tools, and the organization's governance) are named maintainers whom an organization owner has verified, out of band, in the last 12 months. The owner verifies their identity; that they are not a sanctioned party, nor located or ordinarily resident in a comprehensively sanctioned jurisdiction; and that they have no affiliation with an organization of concern. Each verification is recorded in data/maintainers.yaml, with the facts the maintainer consents to publish (legal name, country of residence, affiliation). No verification, or one more than 12 months old, means the person may not be a code owner here. The policy is for code owners, not contributors. It restricts who may approve and merge changes, not who may contribute them, and every contribution passes through a verified code owner's review.

**Applies to:** tool at graduated, governance at graduated (the administration of the Open-MBEE GitHub organization and its .github repository (WP5c OD4), and repo-registry once it is accepted as the canonical source). Your repository's type and stage are in [registry.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/registry.yaml); the stages are explained in [lifecycle-stage-map.md](https://github.com/Open-MBEE/repo-registry/blob/main/docs/lifecycle-stage-map.md), and the full table is in [Policies](Policies).

## Set up

1. A maintainer who will be a code owner of a high-tier repository adds their legal name, country of residence and affiliation under `verification` in their entry in data/maintainers.yaml, in a commit they author. That commit is their consent to publish these facts; no other personal detail is recorded.
2. An organization owner who is not that maintainer verifies their identity out of band (no identity document is recorded), checks them against OFAC's SDN list and comprehensively sanctioned jurisdictions on that date, and confirms they have no affiliation with an organization of concern.
3. The owner adds `verified_by` (their own GitHub user ID), `date` and `policy_version` (the commit that last changed this policy's file) to the entry, and merges the pull request.
4. List only verified maintainers in the CODEOWNERS of each high-tier repository, and renew every verification every 12 months, at the maintainers' annual review.

## Automated checks

The registry checks these itself. A check it can't read shows as yellow (can't tell), never as off.

- **verified-owners**: `GET /repos/{owner}/{repo}/contents/{.github/CODEOWNERS|CODEOWNERS|docs/CODEOWNERS} -> every person named is a maintainer in data/maintainers.yaml whose verification is dated within the last 12 months` (needs Contents: read)

## Attested checks

None.

## Why

- CISA: [CISA-C4-COMMUNITY](Source-cisa#cisa-c4-community) (see `data/sources/cisa-practices.yaml`)
- NIST SP 800-53: [PS-3](Source-nist#ps-3) (see `data/sources/nist-800-53.yaml`)
- DoD CIO, Software Development and Open Source Software (2022), Attachment 2: [2.C](Source-dodcio#2c), [2.C(2)](Source-dodcio#2c2), [2.C(6)](Source-dodcio#2c6) (see `data/sources/dod-cio-oss-memo.yaml`)
- OFAC sanctions: [SDN](Source-ofac#sdn), [560.204](Source-ofac#560204) (see `data/sources/ofac.yaml`)
- NIST SP 800-218 (SSDF): [PS.1](Source-ssdf#ps1) (see `data/sources/nist-800-218.yaml`)
- NIST SP 800-161 Rev. 1 (C-SCRM): [SR-4](Source-c_scrm#sr-4), [SR-6](Source-c_scrm#sr-6) (see `data/sources/nist-800-161.yaml`)
- Nationality is not a criterion (WP5e OD1). OFAC's sanctions attach to designated parties and to persons in sanctioned jurisdictions; GitHub applies them by location, not nationality (its trade-controls page, above). No sanctions floor is set for contributors at this time. A floor (for example, no contributions from SDN-listed parties) was considered and declined, because screening contributors is unrealistic without a means of screening OpenMBEE is prepared to opt into, and because control at code review, by verified code owners, is adequate.
