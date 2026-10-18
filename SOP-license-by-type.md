# SOP: The right license for the content

> **PROVISIONAL** until the OpenMBEE maintainers approve it. Rendered by `scripts/wiki.py` from the commit named in the sidebar; never edit this wiki by hand: each publish replaces it. From [`data/policies/license-by-type.yaml`](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/license-by-type.yaml) ([propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/license-by-type.yaml "Opens a pull request to data/policies/license-by-type.yaml in the repository; this wiki is not edited")). To propose a change, open a pull request to the model file linked on each row ([how](Home#how-to-propose-a-change)).


Every live repository has a license that OpenMBEE accepts for its type of content: Apache-2.0 or MIT for tools; CC-BY-4.0, Apache-2.0 or MIT for media; Apache-2.0, MIT, CC-BY-4.0 or a CDLA license for research; Apache-2.0 for governance. Any other license needs a recorded exception.

**Applies to:** tool at sandbox, tool at incubating, tool at graduated, media at sandbox, media at incubating, media at graduated, research at sandbox, research at incubating, research at graduated, governance at sandbox (repo-registry today), governance at incubating (nothing yet), governance at graduated (the administration of the Open-MBEE GitHub organization and its .github repository (WP5c OD4), and repo-registry once it is accepted as the canonical source). Your repository's type and stage are in [registry.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/registry.yaml); the stages are explained in [lifecycle-stage-map.md](https://github.com/Open-MBEE/repo-registry/blob/main/docs/lifecycle-stage-map.md), and the full table is in [Policies](Policies). Not archived repositories, and not forks, which keep their upstream license. If a repository has only a `reason` in the kind list, it is unclassified, and no license rule applies yet. A license from the table below is still the right choice, and the maintainers will give the repository a kind.

| Your repository's type | Use | Also accepted |
|---|---|---|
| tool | Apache-2.0 | MIT |
| media | CC-BY-4.0 for documentation and teaching material | Apache-2.0 or MIT where the media is mostly code, such as the website |
| research | Apache-2.0 or MIT for code; CC-BY-4.0 for writing | CDLA-Permissive-2.0 or CDLA-Sharing-1.0 for data |
| governance | Apache-2.0 | — |

## Set up

1. Look up your repository's `type` in [registry.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/registry.yaml), and pick the license from the table above.
2. Add it as a single `LICENSE` file at the root. On GitHub: Add file, then Create new file, name it `LICENSE`, and choose the license template GitHub offers. CC-BY-4.0 and the CDLA licenses aren't in GitHub's template list, so paste their official text instead (creativecommons.org, cdla.dev).
3. Check that GitHub detects it: the repository's main page shows the license name in the About box.
4. If the repository holds both code and writing (for example a tool with a documentation folder), put the license for its main content in the root `LICENSE` file, because that is the one GitHub detects and the registry checks. License the rest in its own folder (for example `docs/LICENSE` with CC-BY-4.0), and say so in the README. Don't put two license files at the root: GitHub then can't recognize the license, and the check shows red.
5. If you need a different license (for example because you depend on code under another license), ask the maintainers for an exception. It is recorded in `data/deviations.yaml` with the reason, by a pull request that an owner merges (WP4b OD3). The check then shows green, marked as an exception.
6. Changing a license that contributors have already used can need their agreement. If in doubt, get legal advice, as CISA recommends.

## Automated checks

The registry checks these itself. A check it can't read shows as yellow (can't tell), never as off.

- **license-allowed**: `GET /repos/{owner}/{repo} -> license.spdx_id is in allowed_licenses for the repository's type (missing or NOASSERTION is red; an accepted exception in data/deviations.yaml is green, marked as an exception)` (needs Metadata: read)

## Attested checks

None.

## Why

- CISA: [CISA-P-LICENSE-FILE](Source-cisa#cisa-p-license-file), [CISA-P-LICENSE-PERMISSIVE](Source-cisa#cisa-p-license-permissive) (see `data/sources/cisa-practices.yaml`)
- NIST SP 800-53: none (see `data/sources/nist-800-53.yaml`)
- OpenSSF's charter, via its project lifecycle (ossf/tac d019efe): code Apache-2.0 or MIT, data a Community Data License Agreement, specifications the Community Specification License 1.0, documentation CC-BY-4.0. NumFOCUS, OpenMBEE's fiscal sponsor, expects a standard open source (OSI-approved) license, and counts mixed or missing licenses against a project.
