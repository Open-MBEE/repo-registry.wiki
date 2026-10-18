# Source: NIST SP 800-218, the Secure Software Development Framework (SSDF) v1.1

> **PROVISIONAL** until the OpenMBEE maintainers approve it. Rendered by `scripts/wiki.py` from the commit named in the sidebar; never edit this wiki by hand: each publish replaces it. From `data/sources/nist-800-218.yaml`. To propose a change, open a pull request to the model file linked on each row ([how](Home#how-to-propose-a-change)).

Secondary source. Version read: NIST SP 800-218, 2022-02, [NIST.SP.800-218.pdf](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-218.pdf). Back to [Sources](Sources).

*About this source:* Each practice's definition and its tasks, verbatim; the notional implementation examples are not quoted. Page numbers are the printed ones.

3 practices: 3 adopted by a policy, 0 departed from with a reason.

| Practice | Title | Adopted by, or departed |
|---|---|---|
| [PS.1](#ps1) | Protect All Forms of Code from Unauthorized Access and Tampering | [Reviewed changes](SOP-change-review), [Keep the history](SOP-history-protection), [Least-privilege base permission](SOP-org-base-permission), [Verified code owners](SOP-verified-code-owners), [Least-privilege automation](SOP-workflow-least-privilege) |
| [PS.2](#ps2) | Provide a Mechanism for Verifying Software Release Integrity | [Trustworthy releases](SOP-release-integrity) |
| [PS.3](#ps3) | Archive and Protect Each Software Release | [Trustworthy releases](SOP-release-integrity) |

### PS.1

**Protect All Forms of Code from Unauthorized Access and Tampering** (page 9), verbatim:

> Help prevent unauthorized changes to code, both inadvertent and intentional, which could circumvent or negate the intended security characteristics of the software. For code that is not intended to be publicly accessible, this helps prevent theft of the software and may make it more difficult or time-consuming for attackers to find vulnerabilities in the software.
>
> **PS.1.1:** Store all forms of code – including source code, executable code, and configuration-as-code – based on the principle of least privilege so that only authorized personnel, tools, services, etc. have access.

Held in: [nist-800-218.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/nist-800-218.yaml#L13) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/nist-800-218.yaml "Opens a pull request to data/sources/nist-800-218.yaml in the repository; this wiki is not edited")

**Adopted by:** [Reviewed changes](SOP-change-review), [Keep the history](SOP-history-protection), [Least-privilege base permission](SOP-org-base-permission), [Verified code owners](SOP-verified-code-owners), [Least-privilege automation](SOP-workflow-least-privilege)

### PS.2

**Provide a Mechanism for Verifying Software Release Integrity** (page 10), verbatim:

> Help software acquirers ensure that the software they acquire is legitimate and has not been tampered with.
>
> **PS.2.1:** Make software integrity verification information available to software acquirers.

Held in: [nist-800-218.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/nist-800-218.yaml#L23) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/nist-800-218.yaml "Opens a pull request to data/sources/nist-800-218.yaml in the repository; this wiki is not edited")

**Adopted by:** [Trustworthy releases](SOP-release-integrity)

### PS.3

**Archive and Protect Each Software Release** (page 10), verbatim:

> Preserve software releases in order to help identify, analyze, and eliminate vulnerabilities discovered in the software after release.
>
> **PS.3.1:** Securely archive the necessary files and supporting data (e.g., integrity verification information, provenance data) to be retained for each software release.
>
> **PS.3.2:** Collect, safeguard, maintain, and share provenance data for all components of each software release (e.g., in a software bill of materials [SBOM]).

Held in: [nist-800-218.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/nist-800-218.yaml#L29) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/nist-800-218.yaml "Opens a pull request to data/sources/nist-800-218.yaml in the repository; this wiki is not edited")

**Adopted by:** [Trustworthy releases](SOP-release-integrity)
