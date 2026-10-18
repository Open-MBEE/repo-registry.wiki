# SOP: Keep the history

> **PROVISIONAL** until the OpenMBEE maintainers approve it. Rendered by `scripts/wiki.py` from the commit named in the sidebar; never edit this wiki by hand: each publish replaces it. From [`data/policies/history-protection.yaml`](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/history-protection.yaml) ([propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/history-protection.yaml "Opens a pull request to data/policies/history-protection.yaml in the repository; this wiki is not edited")). To propose a change, open a pull request to the model file linked on each row ([how](Home#how-to-propose-a-change)).


Tools from version 1.0, and the registry, protect the default branch from force pushes and deletion, so that its history stays complete for review and audit.

**Applies to:** tool at incubating, tool at graduated, governance at incubating (nothing yet), governance at graduated (the administration of the Open-MBEE GitHub organization and its .github repository (WP5c OD4), and repo-registry once it is accepted as the canonical source). Your repository's type and stage are in [registry.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/registry.yaml); the stages are explained in [lifecycle-stage-map.md](https://github.com/Open-MBEE/repo-registry/blob/main/docs/lifecycle-stage-map.md), and the full table is in [Policies](Policies).

## Set up

1. Go to Settings, then Rules, then Rulesets, and create a branch ruleset for the default branch, with enforcement Active. (An existing branch protection rule under Settings, then Branches, that does the same job also passes.)
2. Turn on Block force pushes and Restrict deletions (in a branch protection rule: leave Allow force pushes and Allow deletions off), and save.
3. That is all this policy asks. Squash-merging pull requests is fine: what it prevents is rewriting or deleting the default branch's published history.

## Automated checks

The registry checks these itself. A check it can't read shows as yellow (can't tell), never as off.

- **no-force-push**: `GET /repos/{owner}/{repo}/branches/{default_branch}/protection -> allow_force_pushes.enabled == false, or GET .../rules/branches/{default_branch} includes non_fast_forward` (needs Administration: read (classic protection); Metadata: read (rulesets))
- **no-deletion**: `GET /repos/{owner}/{repo}/branches/{default_branch}/protection -> allow_deletions.enabled == false, or GET .../rules/branches/{default_branch} includes deletion` (needs Administration: read (classic protection); Metadata: read (rulesets))

## Attested checks

None.

## Why

- CISA: [CISA-P-NO-SQUASH](Source-cisa#cisa-p-no-squash), [CISA-P-HISTORY-ASSET](Source-cisa#cisa-p-history-asset) (see `data/sources/cisa-practices.yaml`)
- NIST SP 800-53: [CM-3](Source-nist#cm-3) (see `data/sources/nist-800-53.yaml`)
- NIST SP 800-218 (SSDF): [PS.1](Source-ssdf#ps1) (see `data/sources/nist-800-218.yaml`)
