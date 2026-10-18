# Source: OpenSSF security baseline, by stage

> **PROVISIONAL** until the OpenMBEE maintainers approve it. Rendered by `scripts/wiki.py` from the commit named in the sidebar; never edit this wiki by hand: each publish replaces it. From `data/sources/openssf-security-baseline.yaml`. To propose a change, open a pull request to the model file linked on each row ([how](Home#how-to-propose-a-change)).

Core, backbone source. Version read: [ossf/tac 098faba](https://github.com/ossf/tac/blob/098faba/process/security_baseline.md). Back to [Sources](Sources).

25 items: 17 adopted by a policy, 8 departed from with a reason.

| Item | Title | Adopted by, or departed |
|---|---|---|
| [SB-1](#sb-1) | New projects or components use a memory-safe language (or C/C++ compiler hardening) | departed from, with a reason |
| [SB-2](#sb-2) | Two-factor authentication for interactive repository access | [Two-factor authentication for everyone](SOP-org-two-factor) |
| [TI-1](#ti-1) | Onboard to OpenSSF Scorecard (Scorecard GitHub Action) | departed from, with a reason |
| [TI-2](#ti-2) | No hard-coded active secrets in the repository | [Block secrets from being pushed](SOP-secret-protection) |
| [TI-3](#ti-3) | Credentials have minimal permissions (least privilege, workflow tokens, few owners and admins) | [Least-privilege base permission](SOP-org-base-permission), [Few owners](SOP-org-few-owners), [Least-privilege automation](SOP-workflow-least-privilege) |
| [TI-4](#ti-4) | Security insights metadata file (SECURITY_INSIGHTS.yml) | departed from, with a reason |
| [TI-5](#ti-5) | A dependencies policy is published, maintained and followed | [Know and watch your dependencies](SOP-dependency-management) |
| [TI-6](#ti-6) | Direct dependencies are pinned in services the project provides | [Know and watch your dependencies](SOP-dependency-management) |
| [OI-1](#oi-1) | GitHub Actions workflows are set up securely | [Least-privilege automation](SOP-workflow-least-privilege) |
| [OI-2](#oi-2) | Static code analysis runs in CI and critical exploitable findings are fixed promptly | [Code scanning](SOP-static-analysis) |
| [OI-3](#oi-3) | A security policy for vulnerability disclosure and response is published and followed; private vulnerability reporting enabled | [Vulnerability reporting](SOP-security-policy) |
| [OI-4](#oi-4) | Data in transit is protected cryptographically | departed from, with a reason |
| [TG-1](#tg-1) | An architecture design with up-to-date security controls is maintained | [Documented security design](SOP-security-design) |
| [TG-2](#tg-2) | No medium or higher severity findings from static analysis | [Fix known vulnerabilities on time](SOP-vulnerability-remediation) |
| [TG-3](#tg-3) | Known vulnerabilities fixed: critical promptly, medium or high within 60 days | [Fix known vulnerabilities on time](SOP-vulnerability-remediation) |
| [TG-4](#tg-4) | Merging to the main branch needs at least one maintainer approval and passing status checks | [Reviewed changes](SOP-change-review) |
| [TG-5](#tg-5) | No generated executable artifacts in the source repository | [Trustworthy releases](SOP-release-integrity) |
| [TG-6](#tg-6) | An SBOM is generated and published with each release | [Trustworthy releases](SOP-release-integrity) |
| [TG-7](#tg-7) | Release artifacts are cryptographically signed | [Trustworthy releases](SOP-release-integrity) |
| [TG-8](#tg-8) | SLSA v1.0 Build Level 3 provenance is published with releases | [Trustworthy releases](SOP-release-integrity) |
| [TG-9](#tg-9) | Security events are logged (for internet or infrastructure services run for the foundation) | departed from, with a reason |
| [TG-10](#tg-10) | Security events are monitored (for internet or infrastructure services run for the foundation) | departed from, with a reason |
| [TG-11](#tg-11) | An initial third-party security audit, with findings addressed (for services run for the foundation) | departed from, with a reason |
| [OG-1](#og-1) | Known vulnerabilities are fixed and released in coordination with consumers, within the same deadlines | [Fix known vulnerabilities on time](SOP-vulnerability-remediation) |
| [OG-2](#og-2) | Security audits as needed after the initial one (for services run for the foundation) | departed from, with a reason |

### SB-1

**New projects or components use a memory-safe language (or C/C++ compiler hardening)** (stage sandbox, once), verbatim:

> A memory-safe language is adopted for new projects or new components.

Held in: [openssf-security-baseline.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/openssf-security-baseline.yaml#L14) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/openssf-security-baseline.yaml "Opens a pull request to data/sources/openssf-security-baseline.yaml in the repository; this wiki is not edited")

**Departed from:** A language is a design choice for each tool, not a repository setting that GitHub can carry. Most OpenMBEE code is already in memory-safe languages (Java, Kotlin, Python, TypeScript, Go, Rust). Revisit if new C or C++ components appear. ([_departures.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/_departures.yaml#L6) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/_departures.yaml "Opens a pull request to data/policies/_departures.yaml in the repository; this wiki is not edited"))

### SB-2

**Two-factor authentication for interactive repository access** (stage sandbox, once), verbatim:

> Two-factor authentication (2FA) is enabled for repository interactive access.

Held in: [openssf-security-baseline.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/openssf-security-baseline.yaml#L15) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/openssf-security-baseline.yaml "Opens a pull request to data/sources/openssf-security-baseline.yaml in the repository; this wiki is not edited")

**Adopted by:** [Two-factor authentication for everyone](SOP-org-two-factor)

### TI-1

**Onboard to OpenSSF Scorecard (Scorecard GitHub Action)** (stage incubating, to-become), verbatim:

> At this stage, projects MUST onboard to OpenSSF Scorecard by following the installation instructions of Scorecard GitHub Action.

Held in: [openssf-security-baseline.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/openssf-security-baseline.yaml#L16) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/openssf-security-baseline.yaml "Opens a pull request to data/sources/openssf-security-baseline.yaml in the repository; this wiki is not edited")

**Departed from:** Scorecard is OpenSSF's measuring tool. The registry measures the controls we adopted directly, and anyone can run Scorecard against a public repository without the repository adding a workflow. Requiring the Scorecard Action on every repository would add a workflow with extra write permissions and duplicate this registry's job. ([_departures.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/_departures.yaml#L10) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/_departures.yaml "Opens a pull request to data/policies/_departures.yaml in the repository; this wiki is not edited"))

### TI-2

**No hard-coded active secrets in the repository** (stage incubating, to-become), verbatim:

> There are no hard-coded active secrets in the project source repository.

Held in: [openssf-security-baseline.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/openssf-security-baseline.yaml#L17) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/openssf-security-baseline.yaml "Opens a pull request to data/sources/openssf-security-baseline.yaml in the repository; this wiki is not edited")

**Adopted by:** [Block secrets from being pushed](SOP-secret-protection)

### TI-3

**Credentials have minimal permissions (least privilege, workflow tokens, few owners and admins)** (stage incubating, to-become), verbatim:

> Credentials are provisioned with minimal permissions.

Held in: [openssf-security-baseline.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/openssf-security-baseline.yaml#L18) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/openssf-security-baseline.yaml "Opens a pull request to data/sources/openssf-security-baseline.yaml in the repository; this wiki is not edited")

**Adopted by:** [Least-privilege base permission](SOP-org-base-permission), [Few owners](SOP-org-few-owners), [Least-privilege automation](SOP-workflow-least-privilege)

### TI-4

**Security insights metadata file (SECURITY_INSIGHTS.yml)** (stage incubating, to-become), verbatim:

> An initial set of metadata is established for gaining security insights into the project.

Held in: [openssf-security-baseline.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/openssf-security-baseline.yaml#L19) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/openssf-security-baseline.yaml "Opens a pull request to data/sources/openssf-security-baseline.yaml in the repository; this wiki is not edited")

**Departed from:** A SECURITY_INSIGHTS.yml file in each repository would duplicate the record this registry already keeps, and add overhead to every repository. Revisit if adopters ask for it in that format. ([_departures.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/_departures.yaml#L14) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/_departures.yaml "Opens a pull request to data/policies/_departures.yaml in the repository; this wiki is not edited"))

### TI-5

**A dependencies policy is published, maintained and followed** (stage incubating, to-become), verbatim:

> A dependencies policy is published, maintained and followed.

Held in: [openssf-security-baseline.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/openssf-security-baseline.yaml#L20) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/openssf-security-baseline.yaml "Opens a pull request to data/sources/openssf-security-baseline.yaml in the repository; this wiki is not edited")

**Adopted by:** [Know and watch your dependencies](SOP-dependency-management)

### TI-6

**Direct dependencies are pinned in services the project provides** (stage incubating, to-become), verbatim:

> Direct dependencies are pinned in internet or infrastructure services and applications your project provides.

Held in: [openssf-security-baseline.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/openssf-security-baseline.yaml#L21) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/openssf-security-baseline.yaml "Opens a pull request to data/sources/openssf-security-baseline.yaml in the repository; this wiki is not edited")

**Adopted by:** [Know and watch your dependencies](SOP-dependency-management)

### OI-1

**GitHub Actions workflows are set up securely** (stage incubating, once), verbatim:

> GitHub actions and workflows, if any, are set up securely and remain secure.

Held in: [openssf-security-baseline.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/openssf-security-baseline.yaml#L22) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/openssf-security-baseline.yaml "Opens a pull request to data/sources/openssf-security-baseline.yaml in the repository; this wiki is not edited")

**Adopted by:** [Least-privilege automation](SOP-workflow-least-privilege)

### OI-2

**Static code analysis runs in CI and critical exploitable findings are fixed promptly** (stage incubating, once), verbatim:

> Static code analysis is run in CI/CD pipeline, if code exists, and critical severity exploitable vulnerabilities MUST be fixed promptly.

Held in: [openssf-security-baseline.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/openssf-security-baseline.yaml#L23) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/openssf-security-baseline.yaml "Opens a pull request to data/sources/openssf-security-baseline.yaml in the repository; this wiki is not edited")

**Adopted by:** [Code scanning](SOP-static-analysis)

### OI-3

**A security policy for vulnerability disclosure and response is published and followed; private vulnerability reporting enabled** (stage incubating, once), verbatim:

> A security policy is published and followed for vulnerability disclosure and response.

Held in: [openssf-security-baseline.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/openssf-security-baseline.yaml#L24) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/openssf-security-baseline.yaml "Opens a pull request to data/sources/openssf-security-baseline.yaml in the repository; this wiki is not edited")

**Adopted by:** [Vulnerability reporting](SOP-security-policy)

### OI-4

**Data in transit is protected cryptographically** (stage incubating, once), verbatim:

> Data in transit must be protected by cryptographic means.

Held in: [openssf-security-baseline.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/openssf-security-baseline.yaml#L25) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/openssf-security-baseline.yaml "Opens a pull request to data/sources/openssf-security-baseline.yaml in the repository; this wiki is not edited")

**Departed from:** It is about services the foundation runs. OpenMBEE repositories hold software that others deploy, and encryption in transit is a property of a deployment, not of a repository setting. ([_departures.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/_departures.yaml#L17) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/_departures.yaml "Opens a pull request to data/policies/_departures.yaml in the repository; this wiki is not edited"))

### TG-1

**An architecture design with up-to-date security controls is maintained** (stage graduated, to-become), verbatim:

> Architecture design is created with up-to-date security controls for software-based projects.

Held in: [openssf-security-baseline.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/openssf-security-baseline.yaml#L26) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/openssf-security-baseline.yaml "Opens a pull request to data/sources/openssf-security-baseline.yaml in the repository; this wiki is not edited")

**Adopted by:** [Documented security design](SOP-security-design)

### TG-2

**No medium or higher severity findings from static analysis** (stage graduated, to-become), verbatim:

> Project has no medium or higher severity vulnerabilities from SAST scan.

Held in: [openssf-security-baseline.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/openssf-security-baseline.yaml#L27) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/openssf-security-baseline.yaml "Opens a pull request to data/sources/openssf-security-baseline.yaml in the repository; this wiki is not edited")

**Adopted by:** [Fix known vulnerabilities on time](SOP-vulnerability-remediation)

### TG-3

**Known vulnerabilities fixed: critical promptly, medium or high within 60 days** (stage graduated, to-become), verbatim:

> Publicly known vulnerabilities of critical severity are fixed promptly. Fixes are released promptly. Publicly known vulnerabilities of medium or high severity are fixed. Fixes are released within 60 days.

Held in: [openssf-security-baseline.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/openssf-security-baseline.yaml#L28) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/openssf-security-baseline.yaml "Opens a pull request to data/sources/openssf-security-baseline.yaml in the repository; this wiki is not edited")

**Adopted by:** [Fix known vulnerabilities on time](SOP-vulnerability-remediation)

### TG-4

**Merging to the main branch needs at least one maintainer approval and passing status checks** (stage graduated, to-become), verbatim:

> Merging into the main branch requires a minimum of one maintainer approval (not including the PR submitter) and all CI/CD status checks passing.

Held in: [openssf-security-baseline.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/openssf-security-baseline.yaml#L29) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/openssf-security-baseline.yaml "Opens a pull request to data/sources/openssf-security-baseline.yaml in the repository; this wiki is not edited")

**Adopted by:** [Reviewed changes](SOP-change-review)

### TG-5

**No generated executable artifacts in the source repository** (stage graduated, to-become), verbatim:

> Source repository is free of generated executable artifacts.

Held in: [openssf-security-baseline.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/openssf-security-baseline.yaml#L30) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/openssf-security-baseline.yaml "Opens a pull request to data/sources/openssf-security-baseline.yaml in the repository; this wiki is not edited")

**Adopted by:** [Trustworthy releases](SOP-release-integrity)

### TG-6

**An SBOM is generated and published with each release** (stage graduated, to-become), verbatim:

> If release artifacts are created, SBOM is generated and distributed as a release artifact.

Held in: [openssf-security-baseline.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/openssf-security-baseline.yaml#L31) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/openssf-security-baseline.yaml "Opens a pull request to data/sources/openssf-security-baseline.yaml in the repository; this wiki is not edited")

**Adopted by:** [Trustworthy releases](SOP-release-integrity)

### TG-7

**Release artifacts are cryptographically signed** (stage graduated, to-become), verbatim:

> If release artifacts are created, release artifacts are cryptographically signed.

Held in: [openssf-security-baseline.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/openssf-security-baseline.yaml#L32) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/openssf-security-baseline.yaml "Opens a pull request to data/sources/openssf-security-baseline.yaml in the repository; this wiki is not edited")

**Adopted by:** [Trustworthy releases](SOP-release-integrity)

### TG-8

**SLSA v1.0 Build Level 3 provenance is published with releases** (stage graduated, to-become), verbatim:

> If release artifacts are created, SLSA v1.0 Build Level 3 artifact attestation is generated and distributed as a release artifact.

Held in: [openssf-security-baseline.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/openssf-security-baseline.yaml#L33) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/openssf-security-baseline.yaml "Opens a pull request to data/sources/openssf-security-baseline.yaml in the repository; this wiki is not edited")

**Adopted by:** [Trustworthy releases](SOP-release-integrity)

### TG-9

**Security events are logged (for internet or infrastructure services run for the foundation)** (stage graduated, to-become), verbatim:

> Logging of security events is implemented if your project provides internet or infrastructure service on behalf of the foundation.

Held in: [openssf-security-baseline.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/openssf-security-baseline.yaml#L34) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/openssf-security-baseline.yaml "Opens a pull request to data/sources/openssf-security-baseline.yaml in the repository; this wiki is not edited")

**Departed from:** It is for internet or infrastructure services run on behalf of the foundation. OpenMBEE repositories don't run such services, so there is nothing in a repository to log. ([_departures.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/_departures.yaml#L20) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/_departures.yaml "Opens a pull request to data/policies/_departures.yaml in the repository; this wiki is not edited"))

### TG-10

**Security events are monitored (for internet or infrastructure services run for the foundation)** (stage graduated, to-become), verbatim:

> Monitoring of security events is implemented if your project provides internet or infrastructure service on behalf of the foundation.

Held in: [openssf-security-baseline.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/openssf-security-baseline.yaml#L35) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/openssf-security-baseline.yaml "Opens a pull request to data/sources/openssf-security-baseline.yaml in the repository; this wiki is not edited")

**Departed from:** It is for internet or infrastructure services run on behalf of the foundation. OpenMBEE repositories don't run such services, so there is nothing in a repository to monitor. ([_departures.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/_departures.yaml#L23) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/_departures.yaml "Opens a pull request to data/policies/_departures.yaml in the repository; this wiki is not edited"))

### TG-11

**An initial third-party security audit, with findings addressed (for services run for the foundation)** (stage graduated, to-become), verbatim:

> If your project provides internet or infrastructure service on behalf of the foundation, an initial security audit is conducted. Audit findings are addressed.

Held in: [openssf-security-baseline.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/openssf-security-baseline.yaml#L36) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/openssf-security-baseline.yaml "Opens a pull request to data/sources/openssf-security-baseline.yaml in the repository; this wiki is not edited")

**Departed from:** It is a foundation-funded audit of services the foundation runs. OpenMBEE has no such services or funding process. A tool's security design is covered by the security-design policy. ([_departures.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/_departures.yaml#L26) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/_departures.yaml "Opens a pull request to data/policies/_departures.yaml in the repository; this wiki is not edited"))

### OG-1

**Known vulnerabilities are fixed and released in coordination with consumers, within the same deadlines** (stage graduated, once), verbatim:

> Publicly known vulnerabilities of critical severity are fixed and released in coordination with project consumers promptly. Publicly known vulnerabilities of medium or high severity are fixed and released in coordination with project consumers within 60 days.

Held in: [openssf-security-baseline.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/openssf-security-baseline.yaml#L37) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/openssf-security-baseline.yaml "Opens a pull request to data/sources/openssf-security-baseline.yaml in the repository; this wiki is not edited")

**Adopted by:** [Fix known vulnerabilities on time](SOP-vulnerability-remediation)

### OG-2

**Security audits as needed after the initial one (for services run for the foundation)** (stage graduated, once), verbatim:

> If your project provides internet or infrastructure service on behalf of the foundation, a security audit is conducted on as-needed basis following the initial audit. Audit findings are addressed.

Held in: [openssf-security-baseline.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/openssf-security-baseline.yaml#L38) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/openssf-security-baseline.yaml "Opens a pull request to data/sources/openssf-security-baseline.yaml in the repository; this wiki is not edited")

**Departed from:** It follows from TG-11, which is left out for the same reason. ([_departures.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/_departures.yaml#L29) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/_departures.yaml "Opens a pull request to data/policies/_departures.yaml in the repository; this wiki is not edited"))
