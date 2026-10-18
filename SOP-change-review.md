# SOP: Reviewed changes

> **PROVISIONAL** until the OpenMBEE maintainers approve it. Rendered by `scripts/wiki.py` from the commit named in the sidebar; never edit this wiki by hand: each publish replaces it. From [`data/policies/change-review.yaml`](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/change-review.yaml) ([propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/change-review.yaml "Opens a pull request to data/policies/change-review.yaml in the repository; this wiki is not edited")). To propose a change, open a pull request to the model file linked on each row ([how](Home#how-to-propose-a-change)).


High-tier repositories (graduated tools, and the registry) need at least one approving review from a code owner, and passing checks, before a change is merged to the default branch.

**Applies to:** tool at graduated, governance at graduated (the administration of the Open-MBEE GitHub organization and its .github repository (WP5c OD4), and repo-registry once it is accepted as the canonical source). Your repository's type and stage are in [registry.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/registry.yaml); the stages are explained in [lifecycle-stage-map.md](https://github.com/Open-MBEE/repo-registry/blob/main/docs/lifecycle-stage-map.md), and the full table is in [Policies](Policies).

## Set up

1. In the default branch's ruleset or protection rule (see history-protection), turn on Require a pull request before merging.
2. Set Required approvals to at least 1, and turn on Require review from Code Owners.
3. Turn on Require status checks to pass, and pick the checks that must pass.

## Automated checks

The registry checks these itself. A check it can't read shows as yellow (can't tell), never as off.

- **review-required**: `GET /repos/{owner}/{repo}/branches/{default_branch}/protection -> required_pull_request_reviews.required_approving_review_count >= 1 and .require_code_owner_reviews, or the same in a pull_request rule of GET .../rules/branches/{default_branch}` (needs Administration: read (classic protection); Metadata: read (rulesets))
- **checks-required**: `GET /repos/{owner}/{repo}/branches/{default_branch}/protection -> required_status_checks is set, or GET .../rules/branches/{default_branch} has a required_status_checks rule` (needs Administration: read (classic protection); Metadata: read (rulesets))

## Attested checks

None.

## Why

- CISA: [CISA-P-CODE-REVIEW](Source-cisa#cisa-p-code-review), [CISA-C4-CONDUCT](Source-cisa#cisa-c4-conduct) (see `data/sources/cisa-practices.yaml`)
- NIST SP 800-53: [CM-5(4)](Source-nist#cm-54), [SA-11(4)](Source-nist#sa-114), [CM-3](Source-nist#cm-3) (see `data/sources/nist-800-53.yaml`)
- OpenSSF security baseline: [TG-4](Source-openssf#tg-4) (see `data/sources/openssf-security-baseline.yaml`)
- DoD CIO, Software Development and Open Source Software (2022), Attachment 2: [2.C(6)](Source-dodcio#2c6) (see `data/sources/dod-cio-oss-memo.yaml`)
- NIST SP 800-218 (SSDF): [PS.1](Source-ssdf#ps1) (see `data/sources/nist-800-218.yaml`)
