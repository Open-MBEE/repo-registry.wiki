# Source: NIST SP 800-53 Rev. 5, the controls cited

> **PROVISIONAL** until the OpenMBEE maintainers approve it. Rendered by `scripts/wiki.py` from the commit named in the sidebar; never edit this wiki by hand: each publish replaces it. From `data/sources/nist-800-53.yaml`. To propose a change, open a pull request to the model file linked on each row ([how](Home#how-to-propose-a-change)).

Core source. Version read: NIST SP 800-53 Rev. 5 (release 5.2.0), OSCAL JSON, [usnistgov/oscal-content 78650f0](https://github.com/usnistgov/oscal-content/blob/78650f02ad9321bb7b817846f8fbd4f2bcd620de/nist.gov/SP800-53/rev5/json/NIST_SP-800-53_rev5_catalog.json). Back to [Sources](Sources).

34 controls: 24 adopted by a policy, 0 departed from with a reason, 10 cited by no policy, each with its context.

| Control | Title | Adopted by, or departed |
|---|---|---|
| [AC-6](#ac-6) | Least Privilege | [Least-privilege base permission](SOP-org-base-permission), [Least-privilege automation](SOP-workflow-least-privilege) |
| [CM-3](#cm-3) | Configuration Change Control | [Reviewed changes](SOP-change-review), [Keep the history](SOP-history-protection) |
| [CM-5](#cm-5) | Access Restrictions for Change | [Named owners](SOP-codeowners) |
| [CM-5(4)](#cm-54) | Dual Authorization | [Reviewed changes](SOP-change-review) |
| [CM-8](#cm-8) | System Component Inventory | [Know and watch your dependencies](SOP-dependency-management) |
| [CM-10(1)](#cm-101) | Open-source Software | no policy (context below) |
| [CM-14](#cm-14) | Signed Components | no policy (context below) |
| [IA-2(1)](#ia-21) | Multi-factor Authentication to Privileged Accounts | [Two-factor authentication for everyone](SOP-org-two-factor) |
| [IA-5(7)](#ia-57) | No Embedded Unencrypted Static Authenticators | [Block secrets from being pushed](SOP-secret-protection) |
| [PL-8](#pl-8) | Security and Privacy Architectures | [Documented security design](SOP-security-design) |
| [RA-5](#ra-5) | Vulnerability Monitoring and Scanning | [Know and watch your dependencies](SOP-dependency-management), [Fix known vulnerabilities on time](SOP-vulnerability-remediation) |
| [RA-5(11)](#ra-511) | Public Disclosure Program | [Vulnerability reporting](SOP-security-policy) |
| [SA-8](#sa-8) | Security and Privacy Engineering Principles | [Documented security design](SOP-security-design) |
| [SA-10](#sa-10) | Developer Configuration Management | [Version numbers that mean something](SOP-semantic-versioning) |
| [SA-10(1)](#sa-101) | Software and Firmware Integrity Verification | [Trustworthy releases](SOP-release-integrity) |
| [SA-10(6)](#sa-106) | Trusted Distribution | [Trustworthy releases](SOP-release-integrity) |
| [SA-11](#sa-11) | Developer Testing and Evaluation | [Contribution guide](SOP-contributing) |
| [SA-11(1)](#sa-111) | Static Code Analysis | [Code scanning](SOP-static-analysis) |
| [SA-11(4)](#sa-114) | Manual Code Reviews | [Reviewed changes](SOP-change-review) |
| [SA-17](#sa-17) | Developer Security and Privacy Architecture and Design | [Documented security design](SOP-security-design) |
| [SA-22](#sa-22) | Unsupported System Components | [Clear end of support](SOP-archive-notice) |
| [SI-2](#si-2) | Flaw Remediation | [Fix known vulnerabilities on time](SOP-vulnerability-remediation) |
| [SI-7](#si-7) | Software, Firmware, and Information Integrity | no policy (context below) |
| [SR-4](#sr-4) | Provenance | [Trustworthy releases](SOP-release-integrity) |
| [AC-6(1)](#ac-61) | Authorize Access to Security Functions | [Named maintainers match governance power](SOP-maintainers-match) |
| [AC-6(5)](#ac-65) | Privileged Accounts | [Few owners](SOP-org-few-owners) |
| [AC-2](#ac-2) | Account Management | no policy (context below) |
| [AC-2(7)](#ac-27) | Privileged User Accounts | no policy (context below) |
| [AC-5](#ac-5) | Separation of Duties | no policy (context below) |
| [AC-6(7)](#ac-67) | Review of User Privileges | no policy (context below) |
| [PS-3](#ps-3) | Personnel Screening | [Verified code owners](SOP-verified-code-owners) |
| [PS-9](#ps-9) | Position Descriptions | no policy (context below) |
| [IR-7](#ir-7) | Incident Response Assistance | no policy (context below) |
| [AC-2(3)](#ac-23) | Disable Accounts | no policy (context below) |

### AC-6

Least Privilege

Held in: [nist-800-53.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/nist-800-53.yaml#L9) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/nist-800-53.yaml "Opens a pull request to data/sources/nist-800-53.yaml in the repository; this wiki is not edited")

**Adopted by:** [Least-privilege base permission](SOP-org-base-permission), [Least-privilege automation](SOP-workflow-least-privilege)

### CM-3

Configuration Change Control

Held in: [nist-800-53.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/nist-800-53.yaml#L11) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/nist-800-53.yaml "Opens a pull request to data/sources/nist-800-53.yaml in the repository; this wiki is not edited")

**Adopted by:** [Reviewed changes](SOP-change-review), [Keep the history](SOP-history-protection)

### CM-5

Access Restrictions for Change

Held in: [nist-800-53.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/nist-800-53.yaml#L13) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/nist-800-53.yaml "Opens a pull request to data/sources/nist-800-53.yaml in the repository; this wiki is not edited")

**Adopted by:** [Named owners](SOP-codeowners)

### CM-5(4)

Dual Authorization (an enhancement of CM-5)

Held in: [nist-800-53.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/nist-800-53.yaml#L15) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/nist-800-53.yaml "Opens a pull request to data/sources/nist-800-53.yaml in the repository; this wiki is not edited")

**Adopted by:** [Reviewed changes](SOP-change-review)

### CM-8

System Component Inventory

Held in: [nist-800-53.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/nist-800-53.yaml#L18) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/nist-800-53.yaml "Opens a pull request to data/sources/nist-800-53.yaml in the repository; this wiki is not edited")

**Adopted by:** [Know and watch your dependencies](SOP-dependency-management)

### CM-10(1)

Open-source Software (an enhancement of CM-10)

Held in: [nist-800-53.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/nist-800-53.yaml#L20) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/nist-800-53.yaml "Opens a pull request to data/sources/nist-800-53.yaml in the repository; this wiki is not edited")

**Cited by no policy:** The consumer-side counterpart of project-files: an adopter's control on using open-source software.

### CM-14

Signed Components

Held in: [nist-800-53.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/nist-800-53.yaml#L24) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/nist-800-53.yaml "Opens a pull request to data/sources/nist-800-53.yaml in the repository; this wiki is not edited")

**Cited by no policy:** The consumer-side counterpart of release-integrity: an adopter verifies signed components.

### IA-2(1)

Multi-factor Authentication to Privileged Accounts (an enhancement of IA-2)

Held in: [nist-800-53.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/nist-800-53.yaml#L27) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/nist-800-53.yaml "Opens a pull request to data/sources/nist-800-53.yaml in the repository; this wiki is not edited")

**Adopted by:** [Two-factor authentication for everyone](SOP-org-two-factor)

### IA-5(7)

No Embedded Unencrypted Static Authenticators (an enhancement of IA-5)

Held in: [nist-800-53.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/nist-800-53.yaml#L30) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/nist-800-53.yaml "Opens a pull request to data/sources/nist-800-53.yaml in the repository; this wiki is not edited")

**Adopted by:** [Block secrets from being pushed](SOP-secret-protection)

### PL-8

Security and Privacy Architectures

Held in: [nist-800-53.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/nist-800-53.yaml#L33) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/nist-800-53.yaml "Opens a pull request to data/sources/nist-800-53.yaml in the repository; this wiki is not edited")

**Adopted by:** [Documented security design](SOP-security-design)

### RA-5

Vulnerability Monitoring and Scanning

Held in: [nist-800-53.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/nist-800-53.yaml#L35) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/nist-800-53.yaml "Opens a pull request to data/sources/nist-800-53.yaml in the repository; this wiki is not edited")

**Adopted by:** [Know and watch your dependencies](SOP-dependency-management), [Fix known vulnerabilities on time](SOP-vulnerability-remediation)

### RA-5(11)

Public Disclosure Program (an enhancement of RA-5)

Held in: [nist-800-53.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/nist-800-53.yaml#L37) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/nist-800-53.yaml "Opens a pull request to data/sources/nist-800-53.yaml in the repository; this wiki is not edited")

**Adopted by:** [Vulnerability reporting](SOP-security-policy)

### SA-8

Security and Privacy Engineering Principles

Held in: [nist-800-53.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/nist-800-53.yaml#L40) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/nist-800-53.yaml "Opens a pull request to data/sources/nist-800-53.yaml in the repository; this wiki is not edited")

**Adopted by:** [Documented security design](SOP-security-design)

### SA-10

Developer Configuration Management

Held in: [nist-800-53.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/nist-800-53.yaml#L42) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/nist-800-53.yaml "Opens a pull request to data/sources/nist-800-53.yaml in the repository; this wiki is not edited")

**Adopted by:** [Version numbers that mean something](SOP-semantic-versioning)

### SA-10(1)

Software and Firmware Integrity Verification (an enhancement of SA-10)

Held in: [nist-800-53.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/nist-800-53.yaml#L44) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/nist-800-53.yaml "Opens a pull request to data/sources/nist-800-53.yaml in the repository; this wiki is not edited")

**Adopted by:** [Trustworthy releases](SOP-release-integrity)

### SA-10(6)

Trusted Distribution (an enhancement of SA-10)

Held in: [nist-800-53.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/nist-800-53.yaml#L47) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/nist-800-53.yaml "Opens a pull request to data/sources/nist-800-53.yaml in the repository; this wiki is not edited")

**Adopted by:** [Trustworthy releases](SOP-release-integrity)

### SA-11

Developer Testing and Evaluation

Held in: [nist-800-53.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/nist-800-53.yaml#L50) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/nist-800-53.yaml "Opens a pull request to data/sources/nist-800-53.yaml in the repository; this wiki is not edited")

**Adopted by:** [Contribution guide](SOP-contributing)

### SA-11(1)

Static Code Analysis (an enhancement of SA-11)

Held in: [nist-800-53.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/nist-800-53.yaml#L52) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/nist-800-53.yaml "Opens a pull request to data/sources/nist-800-53.yaml in the repository; this wiki is not edited")

**Adopted by:** [Code scanning](SOP-static-analysis)

### SA-11(4)

Manual Code Reviews (an enhancement of SA-11)

Held in: [nist-800-53.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/nist-800-53.yaml#L55) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/nist-800-53.yaml "Opens a pull request to data/sources/nist-800-53.yaml in the repository; this wiki is not edited")

**Adopted by:** [Reviewed changes](SOP-change-review)

### SA-17

Developer Security and Privacy Architecture and Design

Held in: [nist-800-53.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/nist-800-53.yaml#L58) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/nist-800-53.yaml "Opens a pull request to data/sources/nist-800-53.yaml in the repository; this wiki is not edited")

**Adopted by:** [Documented security design](SOP-security-design)

### SA-22

Unsupported System Components

Held in: [nist-800-53.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/nist-800-53.yaml#L60) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/nist-800-53.yaml "Opens a pull request to data/sources/nist-800-53.yaml in the repository; this wiki is not edited")

**Adopted by:** [Clear end of support](SOP-archive-notice)

### SI-2

Flaw Remediation

Held in: [nist-800-53.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/nist-800-53.yaml#L62) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/nist-800-53.yaml "Opens a pull request to data/sources/nist-800-53.yaml in the repository; this wiki is not edited")

**Adopted by:** [Fix known vulnerabilities on time](SOP-vulnerability-remediation)

### SI-7

Software, Firmware, and Information Integrity

Held in: [nist-800-53.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/nist-800-53.yaml#L64) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/nist-800-53.yaml "Opens a pull request to data/sources/nist-800-53.yaml in the repository; this wiki is not edited")

**Cited by no policy:** The consumer-side counterpart of release-integrity: an adopter checks software integrity.

### SR-4

Provenance

Held in: [nist-800-53.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/nist-800-53.yaml#L67) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/nist-800-53.yaml "Opens a pull request to data/sources/nist-800-53.yaml in the repository; this wiki is not edited")

**Adopted by:** [Trustworthy releases](SOP-release-integrity)

### AC-6(1)

Authorize Access to Security Functions (an enhancement of AC-6)

Held in: [nist-800-53.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/nist-800-53.yaml#L69) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/nist-800-53.yaml "Opens a pull request to data/sources/nist-800-53.yaml in the repository; this wiki is not edited")

**Adopted by:** [Named maintainers match governance power](SOP-maintainers-match)

### AC-6(5)

Privileged Accounts (an enhancement of AC-6)

Held in: [nist-800-53.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/nist-800-53.yaml#L72) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/nist-800-53.yaml "Opens a pull request to data/sources/nist-800-53.yaml in the repository; this wiki is not edited")

**Adopted by:** [Few owners](SOP-org-few-owners)

### AC-2

Account Management

Held in: [nist-800-53.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/nist-800-53.yaml#L75) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/nist-800-53.yaml "Opens a pull request to data/sources/nist-800-53.yaml in the repository; this wiki is not edited")

**Cited by no policy:** Cited by the maintainer policy (docs/maintainer-policy.md), provisions 5-6, 11 and 13: adding, stepping down, other powers, credentialed before exercised.

### AC-2(7)

Privileged User Accounts (an enhancement of AC-2)

Held in: [nist-800-53.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/nist-800-53.yaml#L78) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/nist-800-53.yaml "Opens a pull request to data/sources/nist-800-53.yaml in the repository; this wiki is not edited")

**Cited by no policy:** Cited by the maintainer policy (docs/maintainer-policy.md), provision 2: owners are 2 or 3 maintainers.

### AC-5

Separation of Duties

Held in: [nist-800-53.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/nist-800-53.yaml#L82) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/nist-800-53.yaml "Opens a pull request to data/sources/nist-800-53.yaml in the repository; this wiki is not edited")

**Cited by no policy:** Cited by the maintainer policy (docs/maintainer-policy.md), provisions 9 and 12: least privilege through teams; a named release authority.

### AC-6(7)

Review of User Privileges (an enhancement of AC-6)

Held in: [nist-800-53.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/nist-800-53.yaml#L85) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/nist-800-53.yaml "Opens a pull request to data/sources/nist-800-53.yaml in the repository; this wiki is not edited")

**Cited by no policy:** Cited by the maintainer policy (docs/maintainer-policy.md), provision 8: the annual review.

### PS-3

Personnel Screening

Held in: [nist-800-53.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/nist-800-53.yaml#L89) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/nist-800-53.yaml "Opens a pull request to data/sources/nist-800-53.yaml in the repository; this wiki is not edited")

**Adopted by:** [Verified code owners](SOP-verified-code-owners)

### PS-9

Position Descriptions

Held in: [nist-800-53.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/nist-800-53.yaml#L91) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/nist-800-53.yaml "Opens a pull request to data/sources/nist-800-53.yaml in the repository; this wiki is not edited")

**Cited by no policy:** Cited by the maintainer policy (docs/maintainer-policy.md), provision 13: credentialed before exercised.

### IR-7

Incident Response Assistance

Held in: [nist-800-53.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/nist-800-53.yaml#L94) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/nist-800-53.yaml "Opens a pull request to data/sources/nist-800-53.yaml in the repository; this wiki is not edited")

**Cited by no policy:** Cited by the maintainer policy (docs/maintainer-policy.md), provision 14: a named security response.

### AC-2(3)

Disable Accounts (an enhancement of AC-2)

Held in: [nist-800-53.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/nist-800-53.yaml#L97) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/nist-800-53.yaml "Opens a pull request to data/sources/nist-800-53.yaml in the repository; this wiki is not edited")

**Cited by no policy:** Cited by the maintainer policy (docs/maintainer-policy.md), provision 7, as not adopted: inactivity asks, never removes.
