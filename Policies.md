# Policies

> **PROVISIONAL** until the OpenMBEE maintainers approve it. Rendered by `scripts/wiki.py` from the commit named in the sidebar; never edit this wiki by hand: each publish replaces it. From `data/policies/`, and which kinds each is in effect for. To propose a change, open a pull request to the model file linked on each row ([how](Home#how-to-propose-a-change)).

The 22 policies. Each is in effect for the kinds its rule selects, over type, stage and tier only; its tiers are the tiers of those kinds. Below the summary, each policy has its kinds, its citations (linked to the [Sources](Sources)), its SOP (how to set it up and how it is checked) and the file that holds it.

| Policy | What it asks | In effect when | Tiers |
|---|---|---|---|
| [Block secrets from being pushed](#block-secrets-from-being-pushed) | Tools from version 1.0, and the registry, turn on push protection, so that GitHub blocks a push that contains a password, key or token. | its type is tool or governance and its stage is incubating or graduated | high, medium |
| [Clear end of support](#clear-end-of-support) | Before a repository is archived, its README says that support has ended and points to any known active forks. Repositories archived before this policy existed count as compliant as they are. | its stage is archived | none |
| [Code scanning](#code-scanning) | Tools from version 1.0, and the registry, run code scanning on every change and fix critical findings promptly. | its type is tool or governance and its stage is incubating or graduated | high, medium |
| [Contribution guide](#contribution-guide) | Tools from version 1.0, media in use, and the registry itself publish a contribution guide that keeps demands on contributors small, says what kinds of contribution are welcome, says how contributions are reviewed and tested before they are merged, and asks for tests with code. | its type is tool or media or governance and its stage is incubating or graduated | high, medium |
| [Documented security design](#documented-security-design) | High-tier repositories keep a short design document that describes the security controls of what they build, and keep it current. | its tier is high | high |
| [Few owners](#few-owners) | The organization has two or three owners, no more. Owners can do anything to every repository and to the organization itself, so the role is kept small. | its type is governance and its stage is graduated | high |
| [Fix known vulnerabilities on time](#fix-known-vulnerabilities-on-time) | High-tier repositories fix known vulnerabilities on a deadline: critical ones within 14 days, medium and high ones within 60 days, and release the fixes in step with the people who use them. | its tier is high | high |
| [Governance roles are held openly](#governance-roles-are-held-openly) | Everyone who holds governance power over the organization, its owners and its named maintainers, makes their organization membership public, so that who governs OpenMBEE is visible. Until this policy is ratified, nobody is named against their choice, and anyone may step down instead. | its type is governance and its stage is graduated | high |
| [Keep the history](#keep-the-history) | Tools from version 1.0, and the registry, protect the default branch from force pushes and deletion, so that its history stays complete for review and audit. | its type is tool or governance and its stage is incubating or graduated | high, medium |
| [Know and watch your dependencies](#know-and-watch-your-dependencies) | Tools from version 1.0, and the registry, turn on Dependabot alerts and publish a short dependency policy: how new dependencies are chosen and how they are kept up to date. Services the project provides pin their direct dependencies. | its type is tool or governance and its stage is incubating or graduated | high, medium |
| [Least-privilege automation](#least-privilege-automation) | Tools from version 1.0, and the registry, give their GitHub Actions workflows read-only access by default, and set up workflows following GitHub's hardening guidance. | its type is tool or governance and its stage is incubating or graduated | high, medium |
| [Least-privilege base permission](#least-privilege-base-permission) | Members of the organization get only read access to its repositories by default. More access is granted per repository, through teams. | its type is governance and its stage is graduated | high |
| [Named maintainers match governance power](#named-maintainers-match-governance-power) | The named maintainers (data/maintainers.yaml) are exactly this repository's code owners, and every owner of the organization is a named maintainer. Owners are a small subset of the maintainers. | its type is governance and its stage is graduated | high |
| [Named owners](#named-owners) | Every live repository names the people who look after it, in a CODEOWNERS file. That file is the authoritative list of the repository's operators. | its stage is not archived | high, medium, low |
| [README](#readme) | Every live repository has a README that says what it is and how to use it. (Its license is covered by license-by-type.) | its stage is not archived | high, medium, low |
| [Reviewed changes](#reviewed-changes) | High-tier repositories (graduated tools, and the registry) need at least one approving review from a code owner, and passing checks, before a change is merged to the default branch. | its tier is high | high |
| [The right license for the content](#the-right-license-for-the-content) | Every live repository has a license that OpenMBEE accepts for its type of content: Apache-2.0 or MIT for tools; CC-BY-4.0, Apache-2.0 or MIT for media; Apache-2.0, MIT, CC-BY-4.0 or a CDLA license for research; Apache-2.0 for governance. Any other license needs a recorded exception. | its stage is not archived | high, medium, low |
| [Trustworthy releases](#trustworthy-releases) | Graduated tools publish each release with a software bill of materials (SBOM), sign it, publish build provenance, and keep built executables out of the source repository. | its type is tool and its stage is graduated | high |
| [Two-factor authentication for everyone](#two-factor-authentication-for-everyone) | The organization requires two-factor authentication for every member and outside collaborator. | its type is governance and its stage is graduated | high |
| [Verified code owners](#verified-code-owners) | The code owners of a high-tier repository (graduated tools, and the organization's governance) are named maintainers whom an organization owner has verified, out of band, in the last 12 months. The owner verifies their identity; that they are not a sanctioned party, nor located or ordinarily resident in a comprehensively sanctioned jurisdiction; and that they have no affiliation with an organization of concern. Each verification is recorded in data/maintainers.yaml, with the facts the maintainer consents to publish (legal name, country of residence, affiliation). No verification, or one more than 12 months old, means the person may not be a code owner here. The policy is for code owners, not contributors. It restricts who may approve and merge changes, not who may contribute them, and every contribution passes through a verified code owner's review. | its tier is high | high |
| [Version numbers that mean something](#version-numbers-that-mean-something) | Tools from version 1.0 number their releases with semantic versioning, so that the version says whether an update is a fix, a feature or a breaking change. Graduated tools also say which releases get fixes, and for how long. | its type is tool and its stage is incubating or graduated | high, medium |
| [Vulnerability reporting](#vulnerability-reporting) | Tools from version 1.0, and the registry, publish a security policy that says how to report a vulnerability and who responds, and turn on GitHub's private vulnerability reporting. | its type is tool or governance and its stage is incubating or graduated | high, medium |

## By kind

| Kind | Tier | Policies in effect |
|---|---|---|
| [tool/sandbox](Taxonomy#toolsandbox) | low | [Named owners](SOP-codeowners), [The right license for the content](SOP-license-by-type), [README](SOP-project-files) |
| [tool/incubating](Taxonomy#toolincubating) | medium | [Named owners](SOP-codeowners), [Contribution guide](SOP-contributing), [Know and watch your dependencies](SOP-dependency-management), [Keep the history](SOP-history-protection), [The right license for the content](SOP-license-by-type), [README](SOP-project-files), [Block secrets from being pushed](SOP-secret-protection), [Vulnerability reporting](SOP-security-policy), [Version numbers that mean something](SOP-semantic-versioning), [Code scanning](SOP-static-analysis), [Least-privilege automation](SOP-workflow-least-privilege) |
| [tool/graduated](Taxonomy#toolgraduated) | high | [Reviewed changes](SOP-change-review), [Named owners](SOP-codeowners), [Contribution guide](SOP-contributing), [Know and watch your dependencies](SOP-dependency-management), [Keep the history](SOP-history-protection), [The right license for the content](SOP-license-by-type), [README](SOP-project-files), [Trustworthy releases](SOP-release-integrity), [Block secrets from being pushed](SOP-secret-protection), [Documented security design](SOP-security-design), [Vulnerability reporting](SOP-security-policy), [Version numbers that mean something](SOP-semantic-versioning), [Code scanning](SOP-static-analysis), [Verified code owners](SOP-verified-code-owners), [Fix known vulnerabilities on time](SOP-vulnerability-remediation), [Least-privilege automation](SOP-workflow-least-privilege) |
| [tool/archived](Taxonomy#toolarchived) | none | [Clear end of support](SOP-archive-notice) |
| [media/sandbox](Taxonomy#mediasandbox) | low | [Named owners](SOP-codeowners), [The right license for the content](SOP-license-by-type), [README](SOP-project-files) |
| [media/incubating](Taxonomy#mediaincubating) | medium | [Named owners](SOP-codeowners), [Contribution guide](SOP-contributing), [The right license for the content](SOP-license-by-type), [README](SOP-project-files) |
| [media/graduated](Taxonomy#mediagraduated) | medium | [Named owners](SOP-codeowners), [Contribution guide](SOP-contributing), [The right license for the content](SOP-license-by-type), [README](SOP-project-files) |
| [media/archived](Taxonomy#mediaarchived) | none | [Clear end of support](SOP-archive-notice) |
| [research/sandbox](Taxonomy#researchsandbox) | low | [Named owners](SOP-codeowners), [The right license for the content](SOP-license-by-type), [README](SOP-project-files) |
| [research/incubating](Taxonomy#researchincubating) | low | [Named owners](SOP-codeowners), [The right license for the content](SOP-license-by-type), [README](SOP-project-files) |
| [research/graduated](Taxonomy#researchgraduated) | low | [Named owners](SOP-codeowners), [The right license for the content](SOP-license-by-type), [README](SOP-project-files) |
| [research/archived](Taxonomy#researcharchived) | none | [Clear end of support](SOP-archive-notice) |
| [governance/sandbox](Taxonomy#governancesandbox) | low | [Named owners](SOP-codeowners), [The right license for the content](SOP-license-by-type), [README](SOP-project-files) |
| [governance/incubating](Taxonomy#governanceincubating) | medium | [Named owners](SOP-codeowners), [Contribution guide](SOP-contributing), [Know and watch your dependencies](SOP-dependency-management), [Keep the history](SOP-history-protection), [The right license for the content](SOP-license-by-type), [README](SOP-project-files), [Block secrets from being pushed](SOP-secret-protection), [Vulnerability reporting](SOP-security-policy), [Code scanning](SOP-static-analysis), [Least-privilege automation](SOP-workflow-least-privilege) |
| [governance/graduated](Taxonomy#governancegraduated) | high | [Reviewed changes](SOP-change-review), [Named owners](SOP-codeowners), [Contribution guide](SOP-contributing), [Know and watch your dependencies](SOP-dependency-management), [Governance roles are held openly](SOP-governance-roles-named), [Keep the history](SOP-history-protection), [The right license for the content](SOP-license-by-type), [Named maintainers match governance power](SOP-maintainers-match), [Least-privilege base permission](SOP-org-base-permission), [Few owners](SOP-org-few-owners), [Two-factor authentication for everyone](SOP-org-two-factor), [README](SOP-project-files), [Block secrets from being pushed](SOP-secret-protection), [Documented security design](SOP-security-design), [Vulnerability reporting](SOP-security-policy), [Code scanning](SOP-static-analysis), [Verified code owners](SOP-verified-code-owners), [Fix known vulnerabilities on time](SOP-vulnerability-remediation), [Least-privilege automation](SOP-workflow-least-privilege) |

## Block secrets from being pushed

Tools from version 1.0, and the registry, turn on push protection, so that GitHub blocks a push that contains a password, key or token.

- **Governs:** a repository
- **In effect when:** its type is tool or governance and its stage is incubating or graduated
- **Kinds:** [tool/incubating](Taxonomy#toolincubating), [tool/graduated](Taxonomy#toolgraduated), [governance/incubating](Taxonomy#governanceincubating), [governance/graduated](Taxonomy#governancegraduated)
- **Tiers:** high, medium
- **SOP:** [Block secrets from being pushed](SOP-secret-protection)
- **Held in:** [secret-protection.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/secret-protection.yaml) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/secret-protection.yaml "Opens a pull request to data/policies/secret-protection.yaml in the repository; this wiki is not edited")
- **Citations:**
  - CISA practices: [CISA-P-SECRET-DETECT](Source-cisa#cisa-p-secret-detect), [CISA-P-PREPUB-REVIEW](Source-cisa#cisa-p-prepub-review)
  - NIST SP 800-53: [IA-5(7)](Source-nist#ia-57)
  - OpenSSF baseline: [TI-2](Source-openssf#ti-2)

## Clear end of support

Before a repository is archived, its README says that support has ended and points to any known active forks. Repositories archived before this policy existed count as compliant as they are.

- **Governs:** a repository
- **In effect when:** its stage is archived
- **Kinds:** [tool/archived](Taxonomy#toolarchived), [media/archived](Taxonomy#mediaarchived), [research/archived](Taxonomy#researcharchived)
- **Tiers:** none
- **SOP:** [Clear end of support](SOP-archive-notice)
- **Held in:** [archive-notice.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/archive-notice.yaml) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/archive-notice.yaml "Opens a pull request to data/policies/archive-notice.yaml in the repository; this wiki is not edited")
- **Citations:**
  - CISA practices: [CISA-P-EOS-MARK](Source-cisa#cisa-p-eos-mark), [CISA-P-EOS-FORKS](Source-cisa#cisa-p-eos-forks), [CISA-P-EOS-PUBLISH](Source-cisa#cisa-p-eos-publish)
  - NIST SP 800-53: [SA-22](Source-nist#sa-22)
  - ISO/IEC/IEEE 12207: [6.4.14](Source-iso12207#6414)

## Code scanning

Tools from version 1.0, and the registry, run code scanning on every change and fix critical findings promptly.

- **Governs:** a repository
- **In effect when:** its type is tool or governance and its stage is incubating or graduated
- **Kinds:** [tool/incubating](Taxonomy#toolincubating), [tool/graduated](Taxonomy#toolgraduated), [governance/incubating](Taxonomy#governanceincubating), [governance/graduated](Taxonomy#governancegraduated)
- **Tiers:** high, medium
- **SOP:** [Code scanning](SOP-static-analysis)
- **Held in:** [static-analysis.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/static-analysis.yaml) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/static-analysis.yaml "Opens a pull request to data/policies/static-analysis.yaml in the repository; this wiki is not edited")
- **Citations:**
  - CISA practices: [CISA-P-MAINT-SCANS](Source-cisa#cisa-p-maint-scans), [CISA-P-SECURITY-REVIEW](Source-cisa#cisa-p-security-review)
  - NIST SP 800-53: [SA-11(1)](Source-nist#sa-111)
  - OpenSSF baseline: [OI-2](Source-openssf#oi-2)
  - DoD CIO OSS memo: [2.C(4)](Source-dodcio#2c4)

## Contribution guide

Tools from version 1.0, media in use, and the registry itself publish a contribution guide that keeps demands on contributors small, says what kinds of contribution are welcome, says how contributions are reviewed and tested before they are merged, and asks for tests with code.

- **Governs:** a repository
- **In effect when:** its type is tool or media or governance and its stage is incubating or graduated
- **Kinds:** [tool/incubating](Taxonomy#toolincubating), [tool/graduated](Taxonomy#toolgraduated), [media/incubating](Taxonomy#mediaincubating), [media/graduated](Taxonomy#mediagraduated), [governance/incubating](Taxonomy#governanceincubating), [governance/graduated](Taxonomy#governancegraduated)
- **Tiers:** high, medium
- **SOP:** [Contribution guide](SOP-contributing)
- **Held in:** [contributing.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/contributing.yaml) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/contributing.yaml "Opens a pull request to data/policies/contributing.yaml in the repository; this wiki is not edited")
- **Citations:**
  - CISA practices: [CISA-P-CONTRIBUTING](Source-cisa#cisa-p-contributing), [CISA-P-CONTRIB-MINIMAL](Source-cisa#cisa-p-contrib-minimal), [CISA-P-CONTRIB-TYPES](Source-cisa#cisa-p-contrib-types), [CISA-P-CONTRIB-TESTS](Source-cisa#cisa-p-contrib-tests)
  - NIST SP 800-53: [SA-11](Source-nist#sa-11)
  - DoD CIO OSS memo: [3.H](Source-dodcio#3h)

## Documented security design

High-tier repositories keep a short design document that describes the security controls of what they build, and keep it current.

- **Governs:** a repository
- **In effect when:** its tier is high
- **Kinds:** [tool/graduated](Taxonomy#toolgraduated), [governance/graduated](Taxonomy#governancegraduated)
- **Tiers:** high
- **SOP:** [Documented security design](SOP-security-design)
- **Held in:** [security-design.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/security-design.yaml) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/security-design.yaml "Opens a pull request to data/policies/security-design.yaml in the repository; this wiki is not edited")
- **Citations:**
  - CISA practices: [CISA-C4-CONFIG](Source-cisa#cisa-c4-config)
  - NIST SP 800-53: [SA-8](Source-nist#sa-8), [SA-17](Source-nist#sa-17), [PL-8](Source-nist#pl-8)
  - OpenSSF baseline: [TG-1](Source-openssf#tg-1)
  - ISO/IEC/IEEE 12207: [6.4.4](Source-iso12207#644)

## Few owners

The organization has two or three owners, no more. Owners can do anything to every repository and to the organization itself, so the role is kept small.

- **Governs:** the organization
- **In effect when:** its type is governance and its stage is graduated
- **Kinds:** [governance/graduated](Taxonomy#governancegraduated)
- **Tiers:** high
- **SOP:** [Few owners](SOP-org-few-owners)
- **Held in:** [org-few-owners.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/org-few-owners.yaml) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/org-few-owners.yaml "Opens a pull request to data/policies/org-few-owners.yaml in the repository; this wiki is not edited")
- **Citations:**
  - NIST SP 800-53: [AC-6(5)](Source-nist#ac-65)
  - OpenSSF baseline: [TI-3](Source-openssf#ti-3)

## Fix known vulnerabilities on time

High-tier repositories fix known vulnerabilities on a deadline: critical ones within 14 days, medium and high ones within 60 days, and release the fixes in step with the people who use them.

- **Governs:** a repository
- **In effect when:** its tier is high
- **Kinds:** [tool/graduated](Taxonomy#toolgraduated), [governance/graduated](Taxonomy#governancegraduated)
- **Tiers:** high
- **SOP:** [Fix known vulnerabilities on time](SOP-vulnerability-remediation)
- **Held in:** [vulnerability-remediation.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/vulnerability-remediation.yaml) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/vulnerability-remediation.yaml "Opens a pull request to data/policies/vulnerability-remediation.yaml in the repository; this wiki is not edited")
- **Citations:**
  - CISA practices: [CISA-P-ACTIVE-DEF](Source-cisa#cisa-p-active-def), [CISA-P-MAINT-SCANS](Source-cisa#cisa-p-maint-scans)
  - NIST SP 800-53: [SI-2](Source-nist#si-2), [RA-5](Source-nist#ra-5)
  - OpenSSF baseline: [TG-2](Source-openssf#tg-2), [TG-3](Source-openssf#tg-3), [OG-1](Source-openssf#og-1)
  - ISO/IEC/IEEE 12207: [6.4.13](Source-iso12207#6413)
  - DoD CIO OSS memo: [2.C(4)](Source-dodcio#2c4)

## Governance roles are held openly

Everyone who holds governance power over the organization, its owners and its named maintainers, makes their organization membership public, so that who governs OpenMBEE is visible. Until this policy is ratified, nobody is named against their choice, and anyone may step down instead.

- **Governs:** the organization
- **In effect when:** its type is governance and its stage is graduated
- **Kinds:** [governance/graduated](Taxonomy#governancegraduated)
- **Tiers:** high
- **SOP:** [Governance roles are held openly](SOP-governance-roles-named)
- **Held in:** [governance-roles-named.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/governance-roles-named.yaml) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/governance-roles-named.yaml "Opens a pull request to data/policies/governance-roles-named.yaml in the repository; this wiki is not edited")
- **Citations:**
  - CISA practices: [CISA-C4-COMMUNITY](Source-cisa#cisa-c4-community)

## Keep the history

Tools from version 1.0, and the registry, protect the default branch from force pushes and deletion, so that its history stays complete for review and audit.

- **Governs:** a repository
- **In effect when:** its type is tool or governance and its stage is incubating or graduated
- **Kinds:** [tool/incubating](Taxonomy#toolincubating), [tool/graduated](Taxonomy#toolgraduated), [governance/incubating](Taxonomy#governanceincubating), [governance/graduated](Taxonomy#governancegraduated)
- **Tiers:** high, medium
- **SOP:** [Keep the history](SOP-history-protection)
- **Held in:** [history-protection.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/history-protection.yaml) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/history-protection.yaml "Opens a pull request to data/policies/history-protection.yaml in the repository; this wiki is not edited")
- **Citations:**
  - CISA practices: [CISA-P-NO-SQUASH](Source-cisa#cisa-p-no-squash), [CISA-P-HISTORY-ASSET](Source-cisa#cisa-p-history-asset)
  - NIST SP 800-53: [CM-3](Source-nist#cm-3)
  - NIST SP 800-218 (SSDF): [PS.1](Source-ssdf#ps1)

## Know and watch your dependencies

Tools from version 1.0, and the registry, turn on Dependabot alerts and publish a short dependency policy: how new dependencies are chosen and how they are kept up to date. Services the project provides pin their direct dependencies.

- **Governs:** a repository
- **In effect when:** its type is tool or governance and its stage is incubating or graduated
- **Kinds:** [tool/incubating](Taxonomy#toolincubating), [tool/graduated](Taxonomy#toolgraduated), [governance/incubating](Taxonomy#governanceincubating), [governance/graduated](Taxonomy#governancegraduated)
- **Tiers:** high, medium
- **SOP:** [Know and watch your dependencies](SOP-dependency-management)
- **Held in:** [dependency-management.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/dependency-management.yaml) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/dependency-management.yaml "Opens a pull request to data/policies/dependency-management.yaml in the repository; this wiki is not edited")
- **Citations:**
  - CISA practices: [CISA-P-DEP-SCAN](Source-cisa#cisa-p-dep-scan), [CISA-P-CI-PATCH-AUTO](Source-cisa#cisa-p-ci-patch-auto)
  - NIST SP 800-53: [RA-5](Source-nist#ra-5), [CM-8](Source-nist#cm-8)
  - OpenSSF baseline: [TI-5](Source-openssf#ti-5), [TI-6](Source-openssf#ti-6)
  - ISO/IEC/IEEE 12207: [6.4.13](Source-iso12207#6413)
  - DoD CIO OSS memo: [2.C(3)](Source-dodcio#2c3)

## Least-privilege automation

Tools from version 1.0, and the registry, give their GitHub Actions workflows read-only access by default, and set up workflows following GitHub's hardening guidance.

- **Governs:** a repository
- **In effect when:** its type is tool or governance and its stage is incubating or graduated
- **Kinds:** [tool/incubating](Taxonomy#toolincubating), [tool/graduated](Taxonomy#toolgraduated), [governance/incubating](Taxonomy#governanceincubating), [governance/graduated](Taxonomy#governancegraduated)
- **Tiers:** high, medium
- **SOP:** [Least-privilege automation](SOP-workflow-least-privilege)
- **Held in:** [workflow-least-privilege.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/workflow-least-privilege.yaml) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/workflow-least-privilege.yaml "Opens a pull request to data/policies/workflow-least-privilege.yaml in the repository; this wiki is not edited")
- **Citations:**
  - CISA practices: [CISA-P-SSDF](Source-cisa#cisa-p-ssdf)
  - NIST SP 800-53: [AC-6](Source-nist#ac-6)
  - OpenSSF baseline: [TI-3](Source-openssf#ti-3), [OI-1](Source-openssf#oi-1)
  - NIST SP 800-218 (SSDF): [PS.1](Source-ssdf#ps1)

## Least-privilege base permission

Members of the organization get only read access to its repositories by default. More access is granted per repository, through teams.

- **Governs:** the organization
- **In effect when:** its type is governance and its stage is graduated
- **Kinds:** [governance/graduated](Taxonomy#governancegraduated)
- **Tiers:** high
- **SOP:** [Least-privilege base permission](SOP-org-base-permission)
- **Held in:** [org-base-permission.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/org-base-permission.yaml) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/org-base-permission.yaml "Opens a pull request to data/policies/org-base-permission.yaml in the repository; this wiki is not edited")
- **Citations:**
  - NIST SP 800-53: [AC-6](Source-nist#ac-6)
  - OpenSSF baseline: [TI-3](Source-openssf#ti-3)
  - NIST SP 800-218 (SSDF): [PS.1](Source-ssdf#ps1)

## Named maintainers match governance power

The named maintainers (data/maintainers.yaml) are exactly this repository's code owners, and every owner of the organization is a named maintainer. Owners are a small subset of the maintainers.

- **Governs:** the organization
- **In effect when:** its type is governance and its stage is graduated
- **Kinds:** [governance/graduated](Taxonomy#governancegraduated)
- **Tiers:** high
- **SOP:** [Named maintainers match governance power](SOP-maintainers-match)
- **Held in:** [maintainers-match.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/maintainers-match.yaml) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/maintainers-match.yaml "Opens a pull request to data/policies/maintainers-match.yaml in the repository; this wiki is not edited")
- **Citations:**
  - CISA practices: [CISA-C4-COMMUNITY](Source-cisa#cisa-c4-community)
  - NIST SP 800-53: [AC-6(1)](Source-nist#ac-61)

## Named owners

Every live repository names the people who look after it, in a CODEOWNERS file. That file is the authoritative list of the repository's operators.

- **Governs:** a repository
- **In effect when:** its stage is not archived
- **Kinds:** [tool/sandbox](Taxonomy#toolsandbox), [tool/incubating](Taxonomy#toolincubating), [tool/graduated](Taxonomy#toolgraduated), [media/sandbox](Taxonomy#mediasandbox), [media/incubating](Taxonomy#mediaincubating), [media/graduated](Taxonomy#mediagraduated), [research/sandbox](Taxonomy#researchsandbox), [research/incubating](Taxonomy#researchincubating), [research/graduated](Taxonomy#researchgraduated), [governance/sandbox](Taxonomy#governancesandbox), [governance/incubating](Taxonomy#governanceincubating), [governance/graduated](Taxonomy#governancegraduated)
- **Tiers:** high, medium, low
- **SOP:** [Named owners](SOP-codeowners)
- **Held in:** [codeowners.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/codeowners.yaml) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/codeowners.yaml "Opens a pull request to data/policies/codeowners.yaml in the repository; this wiki is not edited")
- **Citations:**
  - CISA practices: [CISA-C4-COMMUNITY](Source-cisa#cisa-c4-community)
  - NIST SP 800-53: [CM-5](Source-nist#cm-5)
  - DoD CIO OSS memo: [2.C(1)](Source-dodcio#2c1)

## README

Every live repository has a README that says what it is and how to use it. (Its license is covered by license-by-type.)

- **Governs:** a repository
- **In effect when:** its stage is not archived
- **Kinds:** [tool/sandbox](Taxonomy#toolsandbox), [tool/incubating](Taxonomy#toolincubating), [tool/graduated](Taxonomy#toolgraduated), [media/sandbox](Taxonomy#mediasandbox), [media/incubating](Taxonomy#mediaincubating), [media/graduated](Taxonomy#mediagraduated), [research/sandbox](Taxonomy#researchsandbox), [research/incubating](Taxonomy#researchincubating), [research/graduated](Taxonomy#researchgraduated), [governance/sandbox](Taxonomy#governancesandbox), [governance/incubating](Taxonomy#governanceincubating), [governance/graduated](Taxonomy#governancegraduated)
- **Tiers:** high, medium, low
- **SOP:** [README](SOP-project-files)
- **Held in:** [project-files.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/project-files.yaml) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/project-files.yaml "Opens a pull request to data/policies/project-files.yaml in the repository; this wiki is not edited")
- **Citations:**
  - CISA practices: [CISA-P-README](Source-cisa#cisa-p-readme)

## Reviewed changes

High-tier repositories (graduated tools, and the registry) need at least one approving review from a code owner, and passing checks, before a change is merged to the default branch.

- **Governs:** a repository
- **In effect when:** its tier is high
- **Kinds:** [tool/graduated](Taxonomy#toolgraduated), [governance/graduated](Taxonomy#governancegraduated)
- **Tiers:** high
- **SOP:** [Reviewed changes](SOP-change-review)
- **Held in:** [change-review.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/change-review.yaml) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/change-review.yaml "Opens a pull request to data/policies/change-review.yaml in the repository; this wiki is not edited")
- **Citations:**
  - CISA practices: [CISA-P-CODE-REVIEW](Source-cisa#cisa-p-code-review), [CISA-C4-CONDUCT](Source-cisa#cisa-c4-conduct)
  - NIST SP 800-53: [CM-5(4)](Source-nist#cm-54), [SA-11(4)](Source-nist#sa-114), [CM-3](Source-nist#cm-3)
  - OpenSSF baseline: [TG-4](Source-openssf#tg-4)
  - DoD CIO OSS memo: [2.C(6)](Source-dodcio#2c6)
  - NIST SP 800-218 (SSDF): [PS.1](Source-ssdf#ps1)

## The right license for the content

Every live repository has a license that OpenMBEE accepts for its type of content: Apache-2.0 or MIT for tools; CC-BY-4.0, Apache-2.0 or MIT for media; Apache-2.0, MIT, CC-BY-4.0 or a CDLA license for research; Apache-2.0 for governance. Any other license needs a recorded exception.

- **Governs:** a repository
- **In effect when:** its stage is not archived
- **Kinds:** [tool/sandbox](Taxonomy#toolsandbox), [tool/incubating](Taxonomy#toolincubating), [tool/graduated](Taxonomy#toolgraduated), [media/sandbox](Taxonomy#mediasandbox), [media/incubating](Taxonomy#mediaincubating), [media/graduated](Taxonomy#mediagraduated), [research/sandbox](Taxonomy#researchsandbox), [research/incubating](Taxonomy#researchincubating), [research/graduated](Taxonomy#researchgraduated), [governance/sandbox](Taxonomy#governancesandbox), [governance/incubating](Taxonomy#governanceincubating), [governance/graduated](Taxonomy#governancegraduated)
- **Tiers:** high, medium, low
- **SOP:** [The right license for the content](SOP-license-by-type)
- **Held in:** [license-by-type.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/license-by-type.yaml) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/license-by-type.yaml "Opens a pull request to data/policies/license-by-type.yaml in the repository; this wiki is not edited")
- **Citations:**
  - CISA practices: [CISA-P-LICENSE-FILE](Source-cisa#cisa-p-license-file), [CISA-P-LICENSE-PERMISSIVE](Source-cisa#cisa-p-license-permissive)

## Trustworthy releases

Graduated tools publish each release with a software bill of materials (SBOM), sign it, publish build provenance, and keep built executables out of the source repository.

- **Governs:** a repository
- **In effect when:** its type is tool and its stage is graduated
- **Kinds:** [tool/graduated](Taxonomy#toolgraduated)
- **Tiers:** high
- **SOP:** [Trustworthy releases](SOP-release-integrity)
- **Held in:** [release-integrity.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/release-integrity.yaml) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/release-integrity.yaml "Opens a pull request to data/policies/release-integrity.yaml in the repository; this wiki is not edited")
- **Citations:**
  - CISA practices: [CISA-P-SBOM-RELEASE](Source-cisa#cisa-p-sbom-release), [CISA-P-RELEASE-MARK](Source-cisa#cisa-p-release-mark)
  - NIST SP 800-53: [SR-4](Source-nist#sr-4), [SA-10(1)](Source-nist#sa-101), [SA-10(6)](Source-nist#sa-106)
  - OpenSSF baseline: [TG-5](Source-openssf#tg-5), [TG-6](Source-openssf#tg-6), [TG-7](Source-openssf#tg-7), [TG-8](Source-openssf#tg-8)
  - DoD CIO OSS memo: [2.C(5)](Source-dodcio#2c5)
  - NIST SP 800-218 (SSDF): [PS.2](Source-ssdf#ps2), [PS.3](Source-ssdf#ps3)
  - NIST SP 800-161r1: [SR-4](Source-c_scrm#sr-4)

## Two-factor authentication for everyone

The organization requires two-factor authentication for every member and outside collaborator.

- **Governs:** the organization
- **In effect when:** its type is governance and its stage is graduated
- **Kinds:** [governance/graduated](Taxonomy#governancegraduated)
- **Tiers:** high
- **SOP:** [Two-factor authentication for everyone](SOP-org-two-factor)
- **Held in:** [org-two-factor.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/org-two-factor.yaml) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/org-two-factor.yaml "Opens a pull request to data/policies/org-two-factor.yaml in the repository; this wiki is not edited")
- **Citations:**
  - NIST SP 800-53: [IA-2(1)](Source-nist#ia-21)
  - OpenSSF baseline: [SB-2](Source-openssf#sb-2)

## Verified code owners

The code owners of a high-tier repository (graduated tools, and the organization's governance) are named maintainers whom an organization owner has verified, out of band, in the last 12 months. The owner verifies their identity; that they are not a sanctioned party, nor located or ordinarily resident in a comprehensively sanctioned jurisdiction; and that they have no affiliation with an organization of concern. Each verification is recorded in data/maintainers.yaml, with the facts the maintainer consents to publish (legal name, country of residence, affiliation). No verification, or one more than 12 months old, means the person may not be a code owner here. The policy is for code owners, not contributors. It restricts who may approve and merge changes, not who may contribute them, and every contribution passes through a verified code owner's review.

- **Governs:** a repository
- **In effect when:** its tier is high
- **Kinds:** [tool/graduated](Taxonomy#toolgraduated), [governance/graduated](Taxonomy#governancegraduated)
- **Tiers:** high
- **SOP:** [Verified code owners](SOP-verified-code-owners)
- **Held in:** [verified-code-owners.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/verified-code-owners.yaml) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/verified-code-owners.yaml "Opens a pull request to data/policies/verified-code-owners.yaml in the repository; this wiki is not edited")
- **Citations:**
  - CISA practices: [CISA-C4-COMMUNITY](Source-cisa#cisa-c4-community)
  - NIST SP 800-53: [PS-3](Source-nist#ps-3)
  - DoD CIO OSS memo: [2.C](Source-dodcio#2c), [2.C(2)](Source-dodcio#2c2), [2.C(6)](Source-dodcio#2c6)
  - OFAC sanctions: [SDN](Source-ofac#sdn), [560.204](Source-ofac#560204)
  - NIST SP 800-218 (SSDF): [PS.1](Source-ssdf#ps1)
  - NIST SP 800-161r1: [SR-4](Source-c_scrm#sr-4), [SR-6](Source-c_scrm#sr-6)

## Version numbers that mean something

Tools from version 1.0 number their releases with semantic versioning, so that the version says whether an update is a fix, a feature or a breaking change. Graduated tools also say which releases get fixes, and for how long.

- **Governs:** a repository
- **In effect when:** its type is tool and its stage is incubating or graduated
- **Kinds:** [tool/incubating](Taxonomy#toolincubating), [tool/graduated](Taxonomy#toolgraduated)
- **Tiers:** high, medium
- **SOP:** [Version numbers that mean something](SOP-semantic-versioning)
- **Held in:** [semantic-versioning.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/semantic-versioning.yaml) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/semantic-versioning.yaml "Opens a pull request to data/policies/semantic-versioning.yaml in the repository; this wiki is not edited")
- **Citations:**
  - CISA practices: [CISA-P-RELEASE-MARK](Source-cisa#cisa-p-release-mark)
  - NIST SP 800-53: [SA-10](Source-nist#sa-10)
  - ISO/IEC/IEEE 12207: [6.3.5](Source-iso12207#635)

## Vulnerability reporting

Tools from version 1.0, and the registry, publish a security policy that says how to report a vulnerability and who responds, and turn on GitHub's private vulnerability reporting.

- **Governs:** a repository
- **In effect when:** its type is tool or governance and its stage is incubating or graduated
- **Kinds:** [tool/incubating](Taxonomy#toolincubating), [tool/graduated](Taxonomy#toolgraduated), [governance/incubating](Taxonomy#governanceincubating), [governance/graduated](Taxonomy#governancegraduated)
- **Tiers:** high, medium
- **SOP:** [Vulnerability reporting](SOP-security-policy)
- **Held in:** [security-policy.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/security-policy.yaml) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/security-policy.yaml "Opens a pull request to data/policies/security-policy.yaml in the repository; this wiki is not edited")
- **Citations:**
  - CISA practices: [CISA-P-SECURITY-MD](Source-cisa#cisa-p-security-md), [CISA-P-VDP-BOD](Source-cisa#cisa-p-vdp-bod), [CISA-P-VDP-AI-REPORTS](Source-cisa#cisa-p-vdp-ai-reports), [CISA-P-SECURITY-CONTACT](Source-cisa#cisa-p-security-contact)
  - NIST SP 800-53: [RA-5(11)](Source-nist#ra-511)
  - OpenSSF baseline: [OI-3](Source-openssf#oi-3)
  - DoD CIO OSS memo: [2.C(4)](Source-dodcio#2c4)
