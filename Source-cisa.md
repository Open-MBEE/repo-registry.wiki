# Source: CISA, Open Source Software: Security Principles and Practices

> **PROVISIONAL** until the OpenMBEE maintainers approve it. Rendered by `scripts/wiki.py` from the commit named in the sidebar; never edit this wiki by hand: each publish replaces it. From `data/sources/cisa-practices.yaml`. To propose a change, open a pull request to the model file linked on each row ([how](Home#how-to-propose-a-change)).

Core source. Version read: [2026-07-30](https://www.cisa.gov/sites/default/files/2026-08/open-source-software-security-principles-and-practices.pdf). Back to [Sources](Sources).

*About this source:* Quoted verbatim (WP5e OD6): each practice is the guide's own sentences, list items or table cells, from the PDF's text, with the printed page ('Page N of 31'); a quote across a page break gives both pages. List bullet glyphs are dropped; footnote numbers inside a sentence are kept as extracted. Written for federal agencies; its federal 'must's read as 'should' for OpenMBEE. A U.S. government work (TLP:CLEAR).

56 practices: 30 adopted by a policy, 26 departed from with a reason.

| Practice | Section | Adopted by, or departed |
|---|---|---|
| [CISA-P-DEFAULT-OPEN](#cisa-p-default-open) | Producing OSS &gt; Use the "Default Open Source" Approach | departed from, with a reason |
| [CISA-P-OPEN-PRACTICES](#cisa-p-open-practices) | Producing OSS (intro); Default Open Source | departed from, with a reason |
| [CISA-P-HISTORY-ASSET](#cisa-p-history-asset) | Producing OSS (benefits list) | [Keep the history](SOP-history-protection) |
| [CISA-P-INVENTORY](#cisa-p-inventory) | Maintain Source Code Inventory | departed from, with a reason |
| [CISA-P-USAGE-TYPE](#cisa-p-usage-type) | Identify the Usage Type | departed from, with a reason |
| [CISA-P-USAGE-REVIEWS](#cisa-p-usage-reviews) | Identify the Usage Type, Table 1 | departed from, with a reason |
| [CISA-P-METADATA](#cisa-p-metadata) | Gather Project Metadata | departed from, with a reason |
| [CISA-P-METADATA-FILE](#cisa-p-metadata-file) | Create, Verify, and Submit the File; App. C | departed from, with a reason |
| [CISA-P-METADATA-FIELDS](#cisa-p-metadata-fields) | Appendix B; Appendix C | departed from, with a reason |
| [CISA-P-PREPUB-REVIEW](#cisa-p-prepub-review) | Publish OSS Projects | [Block secrets from being pushed](SOP-secret-protection) |
| [CISA-P-LIFECYCLE-RESOURCES](#cisa-p-lifecycle-resources) | Publish OSS Projects | departed from, with a reason |
| [CISA-P-SECRET-DETECT](#cisa-p-secret-detect) | Follow Appropriate Security Practices for OSS | [Block secrets from being pushed](SOP-secret-protection) |
| [CISA-P-DEP-SCAN](#cisa-p-dep-scan) | Follow Appropriate Security Practices for OSS | [Know and watch your dependencies](SOP-dependency-management) |
| [CISA-P-SECURITY-REVIEW](#cisa-p-security-review) | Follow Appropriate Security Practices for OSS | [Code scanning](SOP-static-analysis) |
| [CISA-P-NO-SQUASH](#cisa-p-no-squash) | Follow Appropriate Security Practices for OSS | [Keep the history](SOP-history-protection) |
| [CISA-P-LICENSE-PERMISSIVE](#cisa-p-license-permissive) | Determine Appropriate Licensing | [The right license for the content](SOP-license-by-type) |
| [CISA-P-PUBLIC-HOST](#cisa-p-public-host) | Release OSS Projects on Public Repository | departed from, with a reason |
| [CISA-P-STAFF-ACCOUNTS](#cisa-p-staff-accounts) | Release OSS Projects on Public Repository | departed from, with a reason |
| [CISA-P-README](#cisa-p-readme) | Release OSS Projects on Public Repository | [README](SOP-project-files) |
| [CISA-P-LICENSE-FILE](#cisa-p-license-file) | Release OSS Projects on Public Repository | [The right license for the content](SOP-license-by-type) |
| [CISA-P-CONTRIBUTING](#cisa-p-contributing) | Release OSS Projects on Public Repository | [Contribution guide](SOP-contributing) |
| [CISA-P-SECURITY-MD](#cisa-p-security-md) | Release OSS Projects on Public Repository | [Vulnerability reporting](SOP-security-policy) |
| [CISA-P-SBOM-RELEASE](#cisa-p-sbom-release) | Release OSS Projects on Public Repository | [Trustworthy releases](SOP-release-integrity) |
| [CISA-P-VDP-BOD](#cisa-p-vdp-bod) | Release OSS Projects on Public Repository | [Vulnerability reporting](SOP-security-policy) |
| [CISA-P-VDP-AI-REPORTS](#cisa-p-vdp-ai-reports) | Patch Management at Scale | [Vulnerability reporting](SOP-security-policy) |
| [CISA-P-SECURITY-CONTACT](#cisa-p-security-contact) | When There Is New Vulnerability Information but No Available Patch | [Vulnerability reporting](SOP-security-policy) |
| [CISA-P-CONTRIB-MINIMAL](#cisa-p-contrib-minimal) | Release OSS Projects on Public Repository | [Contribution guide](SOP-contributing) |
| [CISA-P-CONTRIB-TYPES](#cisa-p-contrib-types) | Release OSS Projects on Public Repository | [Contribution guide](SOP-contributing) |
| [CISA-P-CONTRIB-TESTS](#cisa-p-contrib-tests) | Release OSS Projects on Public Repository | [Contribution guide](SOP-contributing) |
| [CISA-P-CODE-REVIEW](#cisa-p-code-review) | Release OSS Projects on Public Repository | [Reviewed changes](SOP-change-review) |
| [CISA-P-RELEASE-MARK](#cisa-p-release-mark) | Maintain OSS Projects | [Trustworthy releases](SOP-release-integrity), [Version numbers that mean something](SOP-semantic-versioning) |
| [CISA-P-MAINT-SCANS](#cisa-p-maint-scans) | Maintain OSS Projects | [Code scanning](SOP-static-analysis), [Fix known vulnerabilities on time](SOP-vulnerability-remediation) |
| [CISA-P-ACTIVE-DEF](#cisa-p-active-def) | Archive End-of-Support OSS Projects | [Fix known vulnerabilities on time](SOP-vulnerability-remediation) |
| [CISA-P-EOS-MARK](#cisa-p-eos-mark) | Archive End-of-Support OSS Projects | [Clear end of support](SOP-archive-notice) |
| [CISA-P-EOS-PUBLISH](#cisa-p-eos-publish) | Archive End-of-Support OSS Projects | [Clear end of support](SOP-archive-notice) |
| [CISA-P-EOS-FORKS](#cisa-p-eos-forks) | Archive End-of-Support OSS Projects | [Clear end of support](SOP-archive-notice) |
| [CISA-P-CONTRACT-RIGHTS](#cisa-p-contract-rights) | Secure Rights for Government Reuse for Contractor-Developed Software | departed from, with a reason |
| [CISA-P-SSDF](#cisa-p-ssdf) | Follow Secure Development Lifecycle Best Practices | [Least-privilege automation](SOP-workflow-least-privilege) |
| [CISA-P-CI-PATCH-AUTO](#cisa-p-ci-patch-auto) | Patch Management at Scale | [Know and watch your dependencies](SOP-dependency-management) |
| [CISA-P-DEV-GUIDES](#cisa-p-dev-guides) | What Is OSS? (fn 5); Default Open Source (fn 16) | departed from, with a reason |
| [CISA-C-UPSTREAM](#cisa-c-upstream) | Follow Established Patching Principles; Contributing to OSS Projects | departed from, with a reason |
| [CISA-C-INTERNAL-REVIEW](#cisa-c-internal-review) | Contributing to OSS Projects | departed from, with a reason |
| [CISA-C-LEGAL](#cisa-c-legal) | Perform Legal Review | departed from, with a reason |
| [CISA-C-PRIVACY](#cisa-c-privacy) | Perform Privacy Review | departed from, with a reason |
| [CISA-C-INCENTIVES](#cisa-c-incentives) | Contributing to OSS Projects | departed from, with a reason |
| [CISA-C4-CODEBASE](#cisa-c4-codebase) | Appendix A, the C4 Framework: Codebase | departed from, with a reason |
| [CISA-C4-COMMUNITY](#cisa-c4-community) | Appendix A, the C4 Framework: Community | [Named owners](SOP-codeowners), [Governance roles are held openly](SOP-governance-roles-named), [Named maintainers match governance power](SOP-maintainers-match), [Verified code owners](SOP-verified-code-owners) |
| [CISA-C4-CONDUCT](#cisa-c4-conduct) | Appendix A, the C4 Framework: Conduct | [Reviewed changes](SOP-change-review) |
| [CISA-C4-CONFIG](#cisa-c4-config) | Appendix A, the C4 Framework: Configuration | [Documented security design](SOP-security-design) |
| [CISA-C4-HOLISTIC](#cisa-c4-holistic) | Appendix A, the C4 Framework: Use of categories | departed from, with a reason |
| [CISA-C4-S1-CRITERIA](#cisa-c4-s1-criteria) | Appendix A, the C4 Framework: Step 1: Identify Criteria | departed from, with a reason |
| [CISA-C4-S2-TOLERANCE](#cisa-c4-s2-tolerance) | Appendix A, the C4 Framework: Step 2: Determine Risk Tolerance | departed from, with a reason |
| [CISA-C4-S3-OBSERVE](#cisa-c4-s3-observe) | Appendix A, the C4 Framework: Step 3: Collect Observations | departed from, with a reason |
| [CISA-C4-S4-EVALUATE](#cisa-c4-s4-evaluate) | Appendix A, the C4 Framework: Step 4: Evaluate Against Criteria | departed from, with a reason |
| [CISA-C4-S5-COMPARE](#cisa-c4-s5-compare) | Appendix A, the C4 Framework: Step 5: Compare Observed Risk to Risk Tolerance | departed from, with a reason |
| [CISA-C4-REEVAL](#cisa-c4-reeval) | Appendix A, the C4 Framework: Ongoing re-evaluation (body text) | departed from, with a reason |

### CISA-P-DEFAULT-OPEN

**Producing OSS &gt; Use the "Default Open Source" Approach** (page 13), verbatim:

> Agencies should adopt a “default open source” approach to custom-developed software. This approach (1) shifts the decision of whether the code should be made open source to the project design phase; and (2) requires justification for why the code should not be open source rather than why it should. *(p. 13)*
>
> Instead of requiring staff to justify publishing code as OSS, agencies should require them to identify and document any applicable exemption from OSS publication. *(p. 13)*

Held in: [cisa-practices.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/cisa-practices.yaml#L13) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/cisa-practices.yaml "Opens a pull request to data/sources/cisa-practices.yaml in the repository; this wiki is not edited")

**Departed from:** Federal agency policy on deciding to publish code. OpenMBEE repositories are open by default. ([_departures.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/_departures.yaml#L33) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/_departures.yaml "Opens a pull request to data/policies/_departures.yaml in the repository; this wiki is not edited"))

### CISA-P-OPEN-PRACTICES

**Producing OSS (intro); Default Open Source** (page 12-13), verbatim:

> Although software developed through closed development practices can be published as open source, starting with open source development avoids expensive project review to remove sensitive data such as keys. *(p. 13)*
>
> Knowing that the work will be public can reduce credential leaks, sensitive comments, architecture details, and other problems embedded throughout the commit history. *(p. 13)*

Held in: [cisa-practices.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/cisa-practices.yaml#L24) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/cisa-practices.yaml "Opens a pull request to data/sources/cisa-practices.yaml in the repository; this wiki is not edited")

**Departed from:** A development habit (work in the open from the start), not a repository control. ([_departures.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/_departures.yaml#L34) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/_departures.yaml "Opens a pull request to data/policies/_departures.yaml in the repository; this wiki is not edited"))

### CISA-P-HISTORY-ASSET

**Producing OSS (benefits list)** (page 12), verbatim:

> Commit history as a security and audit asset: Full provenance of how the software evolved strengthens security reviews, supports incident response, and clarifies design decisions. *(p. 12)*

Held in: [cisa-practices.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/cisa-practices.yaml#L34) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/cisa-practices.yaml "Opens a pull request to data/sources/cisa-practices.yaml in the repository; this wiki is not edited")

**Adopted by:** [Keep the history](SOP-history-protection)

### CISA-P-INVENTORY

**Maintain Source Code Inventory** (page 13), verbatim:

> An up-to-date source code inventory facilitates government-wide reuse of custom-developed code; additionally, Office of Management and Budget (OMB) Memorandum (M) 16-21 requires agencies to maintain such inventories. *(p. 13)*
>
> Agencies should have a process for inventorying source code for custom-developed software that integrates with their existing software asset management processes. These processes should include: Identify custom-developed source code projects. Identify usage type for each project. Gather project metadata. Create, verify, and submit the file. *(p. 13)*

Held in: [cisa-practices.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/cisa-practices.yaml#L41) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/cisa-practices.yaml "Opens a pull request to data/sources/cisa-practices.yaml in the repository; this wiki is not edited")

**Departed from:** A federal source-code inventory. This registry plays that role for OpenMBEE (a code.json export is an R5 candidate). ([_departures.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/_departures.yaml#L35) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/_departures.yaml "Opens a pull request to data/policies/_departures.yaml in the repository; this wiki is not edited"))

### CISA-P-USAGE-TYPE

**Identify the Usage Type** (page 14), verbatim:

> Agencies should determine the usage type of each custom-developed source code project before the project begins. The metadata schema specification has three general usage types for software: open source, government reuse, and exempt. The usage type determines who can access and use the code and the types of reviews the code must undergo. *(p. 14)*
>
> Projects intended to be open source or released for government-wide reuse should be tagged as follows: openSource: Project is intended for public release. governmentWideReuse: Project is intended for use only within the federal government. *(p. 14)*
>
> Projects that are not intended for public release should have an approved exemption as outlined in OMB M-16-21. *(p. 14)*

Held in: [cisa-practices.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/cisa-practices.yaml#L52) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/cisa-practices.yaml "Opens a pull request to data/sources/cisa-practices.yaml in the repository; this wiki is not edited")

**Departed from:** Federal usage types (open source, reuse, exemptions). Every OpenMBEE repository is open source. ([_departures.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/_departures.yaml#L36) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/_departures.yaml "Opens a pull request to data/policies/_departures.yaml in the repository; this wiki is not edited"))

### CISA-P-USAGE-REVIEWS

**Identify the Usage Type, Table 1** (page 15), verbatim:

> A project’s usage type will determine the process it must undergo (see Table 1). For example, if a project is intended to be open source, it should proactively undergo all necessary reviews and compliance checks prior to release. Each agency’s OCIO, Office of the General Counsel (OGC), security, and other relevant offices should play an active role in establishing and overseeing the processes by which developers assign usage types to their projects. *(p. 15)*

Not quoted (a table): Table 1 (p. 15) extracts as single Y/N cells and cannot be quoted as sentences. Its rows: Open Source Y,N,Y,Y,Y; Govt Reuse Y,Y,Y,N,N; Exempt Y,Y,N,N,N (columns: Inventory, Exemption From Open Source Release, License, Public Availability, Security Approval). The YAML omits that Govt Reuse also requires inventory.

Held in: [cisa-practices.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/cisa-practices.yaml#L66) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/cisa-practices.yaml "Opens a pull request to data/sources/cisa-practices.yaml in the repository; this wiki is not edited")

**Departed from:** Federal reviews per usage type. They don't apply to an open source foundation. ([_departures.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/_departures.yaml#L37) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/_departures.yaml "Opens a pull request to data/policies/_departures.yaml in the repository; this wiki is not edited"))

### CISA-P-METADATA

**Gather Project Metadata** (page 15), verbatim:

> Agencies should document custom-developed source code project metadata in a machine-processable data format, such as JavaScript Object Notation (JSON). The metadata schema specification defines both mandatory and optional metadata fields for source code projects. Source code project metadata must contain the mandatory metadata fields as defined by the metadata schema specification. *(p. 15)*
>
> Source code projects should also aim to include any additional optional metadata schema specification metadata fields. *(p. 15)*
>
> Agencies may use automated software tools to glean metadata from source code projects. If using an automated tool, agencies should ensure that the tool’s output includes the required mandatory metadata fields and supplement the tool’s output with manual input where necessary to complete the mandatory fields. *(p. 15)*

Held in: [cisa-practices.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/cisa-practices.yaml#L78) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/cisa-practices.yaml "Opens a pull request to data/sources/cisa-practices.yaml in the repository; this wiki is not edited")

**Departed from:** Federal inventory metadata. The registry's own data serves this purpose. ([_departures.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/_departures.yaml#L38) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/_departures.yaml "Opens a pull request to data/policies/_departures.yaml in the repository; this wiki is not edited"))

### CISA-P-METADATA-FILE

**Create, Verify, and Submit the File; App. C** (page 15, 30), verbatim:

> Agencies should develop, document, and implement consistent guidelines for submission of JSON files for custom-developed code written or maintained by that agency. One approach is to require the creation of a single JSON metadata file documenting all custom-developed source code written or maintained by an agency. *(p. 15)*
>
> For reference, the Cybersecurity and Infrastructure Security Agency (CISA) metadata is available at https://dhs.gov/code.json. *(p. 30)*

Held in: [cisa-practices.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/cisa-practices.yaml#L94) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/cisa-practices.yaml "Opens a pull request to data/sources/cisa-practices.yaml in the repository; this wiki is not edited")

**Departed from:** The federal code.json file. An export in that shape is an R5 candidate, not a repository control. ([_departures.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/_departures.yaml#L39) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/_departures.yaml "Opens a pull request to data/policies/_departures.yaml in the repository; this wiki is not edited"))

### CISA-P-METADATA-FIELDS

**Appendix B; Appendix C** (page 27-31), verbatim:

> Source code inventory metadata requirements from the Department of Homeland Security (DHS) Source Code Inventory Process (SCIP) are available as an example of required fields. Agencies may establish their own requirements for their source code inventory metadata schema fields. *(p. 27)*
>
> This field is an array of multiple collections of fields. However, DHS programs only need to list the latest release as of the time of submission. For IT programs that have separate releasable components, each component should be listed. Note that at least one entry is required. *(p. 27)*
>
> This field should have a one-line description of the custom-developed code, even if the code is exempted. *(p. 28)*
>
> If the source code project has a usage type of “opensource,” this field must be set to the URL of the LICENSE file in your repository. If the license is not yet known, or if this is not an open source project, the field “licenses” can be set to null. *(p. 28)*
>
> This field must contain at least one tag describing the source code project. *(p. 28)*
>
> If the source code project has a usage type of “opensource” or “governmentWideReuse,” then this field must be set to the corresponding repository URL, even if that URL is internal to DHS or a component. *(p. 29)*
>
> This should be the original creation date of the most recent release of this project in YYYY-MM-DD format. *(p. 29)*

About the quotes: quotes 2-7 are table cells for releases, releases.description, releases.permissions.licenses.URL, releases.tags (first sentence), releases.repositoryURL, releases.date.created. Other fields (version, measurementType.method, agency, name, contractNumber, organization, usageType, licenses.name, contact.email, laborHours, lastModified) are further rows of the same table, pp. 27-29. Appendix B has no per-release 'version' field; that appears only in the Appendix C JSON example (p. 30).

Held in: [cisa-practices.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/cisa-practices.yaml#L104) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/cisa-practices.yaml "Opens a pull request to data/sources/cisa-practices.yaml in the repository; this wiki is not edited")

**Departed from:** Fields of the federal metadata schema. As for CISA-P-METADATA-FILE. ([_departures.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/_departures.yaml#L40) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/_departures.yaml "Opens a pull request to data/policies/_departures.yaml in the repository; this wiki is not edited"))

### CISA-P-PREPUB-REVIEW

**Publish OSS Projects** (page 15-16), verbatim:

> A shift to default open source does not absolve or reduce an agency’s obligation to safeguard sensitive information and preserve critical functions. Agencies must carefully review code before publishing it so sensitive data, like API keys or database credentials, does not get shared by mistake. *(p. 15-16)*

Held in: [cisa-practices.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/cisa-practices.yaml#L134) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/cisa-practices.yaml "Opens a pull request to data/sources/cisa-practices.yaml in the repository; this wiki is not edited")

**Adopted by:** [Block secrets from being pushed](SOP-secret-protection)

### CISA-P-LIFECYCLE-RESOURCES

**Publish OSS Projects** (page 16), verbatim:

> Agencies should also establish processes and allocate resources as appropriate to maintain the OSS project for the duration of its lifecycle. *(p. 16)*

Held in: [cisa-practices.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/cisa-practices.yaml#L142) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/cisa-practices.yaml "Opens a pull request to data/sources/cisa-practices.yaml in the repository; this wiki is not edited")

**Departed from:** Planning resources for a project's life is a governance matter for the maintainers, not a repository control. The lifecycle stages make it visible. ([_departures.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/_departures.yaml#L43) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/_departures.yaml "Opens a pull request to data/policies/_departures.yaml in the repository; this wiki is not edited"))

### CISA-P-SECRET-DETECT

**Follow Appropriate Security Practices for OSS** (page 16), verbatim:

> Agencies should integrate automated processes—typically implemented using continuous integration tools—to detect and help prevent sensitive data or vulnerabilities in all software, including OSS. For example, secret detection in a continuous integration pipeline can prevent publication of sensitive data, and a dependency scan can identify vulnerabilities. *(p. 16)*

Held in: [cisa-practices.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/cisa-practices.yaml#L149) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/cisa-practices.yaml "Opens a pull request to data/sources/cisa-practices.yaml in the repository; this wiki is not edited")

**Adopted by:** [Block secrets from being pushed](SOP-secret-protection)

### CISA-P-DEP-SCAN

**Follow Appropriate Security Practices for OSS** (page 16), verbatim:

> Agencies should integrate automated processes—typically implemented using continuous integration tools—to detect and help prevent sensitive data or vulnerabilities in all software, including OSS. For example, secret detection in a continuous integration pipeline can prevent publication of sensitive data, and a dependency scan can identify vulnerabilities. *(p. 16)*

Held in: [cisa-practices.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/cisa-practices.yaml#L158) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/cisa-practices.yaml "Opens a pull request to data/sources/cisa-practices.yaml in the repository; this wiki is not edited")

**Adopted by:** [Know and watch your dependencies](SOP-dependency-management)

### CISA-P-SECURITY-REVIEW

**Follow Appropriate Security Practices for OSS** (page 16), verbatim:

> When agencies follow secure software development practices, they minimize the danger of spilling sensitive information when publishing a project, but agencies must also complete security reviews as an added layer of protection. *(p. 16)*

Held in: [cisa-practices.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/cisa-practices.yaml#L167) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/cisa-practices.yaml "Opens a pull request to data/sources/cisa-practices.yaml in the repository; this wiki is not edited")

**Adopted by:** [Code scanning](SOP-static-analysis)

### CISA-P-NO-SQUASH

**Follow Appropriate Security Practices for OSS** (page 16), verbatim:

> Although removing the commit history from a project (“squashing”) may appear appealing from a security perspective, agencies should avoid this practice for the following reasons: Squashing does not remove the commit history of derivative project repositories forked from the original project and so may not be effective in containing sensitive information. A lack of commitment to preserving history may discourage OSS stakeholders from engaging with the project after it is published. If an agency must squash commit history for security reasons to publish the project, the agency should preserve the full history in the original source location for audit purposes. *(p. 16)*

Held in: [cisa-practices.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/cisa-practices.yaml#L174) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/cisa-practices.yaml "Opens a pull request to data/sources/cisa-practices.yaml in the repository; this wiki is not edited")

**Adopted by:** [Keep the history](SOP-history-protection)

### CISA-P-LICENSE-PERMISSIVE

**Determine Appropriate Licensing** (page 16), verbatim:

> Agencies should use a permissive license such as Creative Commons Zero (CC0), Massachusetts Institute of Technology (MIT), Internet Systems Consortium (ISC), or Berkeley Software Distribution (BSD)-3, though circumstances may necessitate a different license. Identifying a license for a project is an established best practice for all OSS projects. Agencies should consult with legal counsel to determine the appropriate licensing for each custom-developed source code project. Relevant legal considerations may include applicable export controls, privacy concerns, and contract terms. *(p. 16)*

Held in: [cisa-practices.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/cisa-practices.yaml#L185) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/cisa-practices.yaml "Opens a pull request to data/sources/cisa-practices.yaml in the repository; this wiki is not edited")

**Adopted by:** [The right license for the content](SOP-license-by-type)

### CISA-P-PUBLIC-HOST

**Release OSS Projects on Public Repository** (page 16), verbatim:

> Agencies should publish source code identified for public release as an OSS project on a widely used online code repository. *(p. 16)*

Held in: [cisa-practices.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/cisa-practices.yaml#L195) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/cisa-practices.yaml "Opens a pull request to data/sources/cisa-practices.yaml in the repository; this wiki is not edited")

**Departed from:** OpenMBEE already publishes on GitHub. ([_departures.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/_departures.yaml#L41) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/_departures.yaml "Opens a pull request to data/policies/_departures.yaml in the repository; this wiki is not edited"))

### CISA-P-STAFF-ACCOUNTS

**Release OSS Projects on Public Repository** (page 16), verbatim:

> When conducting official business, agency staff should use accounts affiliated with their .gov email and include their name and agency affiliation in their user biography. *(p. 16)*

Held in: [cisa-practices.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/cisa-practices.yaml#L202) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/cisa-practices.yaml "Opens a pull request to data/sources/cisa-practices.yaml in the repository; this wiki is not edited")

**Departed from:** Federal staff account naming. It doesn't apply to an open community. ([_departures.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/_departures.yaml#L42) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/_departures.yaml "Opens a pull request to data/policies/_departures.yaml in the repository; this wiki is not edited"))

### CISA-P-README

**Release OSS Projects on Public Repository** (page 16), verbatim:

> To promote productive engagement, agency projects should include: *(p. 16)*
>
> A README.md file that contains an overview of the project and states that the project was developed by or with funding from a U.S. federal agency. *(p. 16)*

Held in: [cisa-practices.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/cisa-practices.yaml#L209) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/cisa-practices.yaml "Opens a pull request to data/sources/cisa-practices.yaml in the repository; this wiki is not edited")

**Adopted by:** [README](SOP-project-files)

### CISA-P-LICENSE-FILE

**Release OSS Projects on Public Repository** (page 16), verbatim:

> To promote productive engagement, agency projects should include: *(p. 16)*
>
> A LICENSE file that identifies the project’s associated license(s). *(p. 16)*

Held in: [cisa-practices.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/cisa-practices.yaml#L218) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/cisa-practices.yaml "Opens a pull request to data/sources/cisa-practices.yaml in the repository; this wiki is not edited")

**Adopted by:** [The right license for the content](SOP-license-by-type)

### CISA-P-CONTRIBUTING

**Release OSS Projects on Public Repository** (page 16), verbatim:

> To promote productive engagement, agency projects should include: *(p. 16)*
>
> A CONTRIBUTING.md file that outlines guidelines for contributing to the project. *(p. 16)*

Held in: [cisa-practices.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/cisa-practices.yaml#L226) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/cisa-practices.yaml "Opens a pull request to data/sources/cisa-practices.yaml in the repository; this wiki is not edited")

**Adopted by:** [Contribution guide](SOP-contributing)

### CISA-P-SECURITY-MD

**Release OSS Projects on Public Repository** (page 16), verbatim:

> To promote productive engagement, agency projects should include: *(p. 16)*
>
> A SECURITY.md file that includes the project’s vulnerability disclosure policy and lists contact information for a security point of contact. *(p. 16)*

Held in: [cisa-practices.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/cisa-practices.yaml#L234) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/cisa-practices.yaml "Opens a pull request to data/sources/cisa-practices.yaml in the repository; this wiki is not edited")

**Adopted by:** [Vulnerability reporting](SOP-security-policy)

### CISA-P-SBOM-RELEASE

**Release OSS Projects on Public Repository** (page 17), verbatim:

> To promote productive engagement, agency projects should include: *(p. 16)*
>
> An SBOM published as a release artifact with each software release. *(p. 17)*
>
> See the Frequency Element in CISA’s Minimum Elements for a Software Bill of Materials for guidance on how often to update an SBOM. *(p. 17)*

Held in: [cisa-practices.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/cisa-practices.yaml#L243) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/cisa-practices.yaml "Opens a pull request to data/sources/cisa-practices.yaml in the repository; this wiki is not edited")

**Adopted by:** [Trustworthy releases](SOP-release-integrity)

### CISA-P-VDP-BOD

**Release OSS Projects on Public Repository** (page 17), verbatim:

> Agency-published OSS projects must adhere to applicable binding operational directives (BODs) and emergency directives published by CISA. For example, agencies should include a VDP in their OSS project repositories, as required by BOD-20-01: Develop and Publish a Vulnerability Disclosure Policy. *(p. 17)*

Held in: [cisa-practices.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/cisa-practices.yaml#L254) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/cisa-practices.yaml "Opens a pull request to data/sources/cisa-practices.yaml in the repository; this wiki is not edited")

**Adopted by:** [Vulnerability reporting](SOP-security-policy)

### CISA-P-VDP-AI-REPORTS

**Patch Management at Scale** (page 10-11), verbatim:

> For agency-maintained OSS projects, agencies should review each project’s VDP or security policy and update it to address expectations for researchers submitting AI-supported and semi-automated vulnerability reports. Explicitly outlining expectations for vulnerability reports can make triaging the increased volume of vulnerability reports more manageable. *(p. 10-11)*

Held in: [cisa-practices.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/cisa-practices.yaml#L262) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/cisa-practices.yaml "Opens a pull request to data/sources/cisa-practices.yaml in the repository; this wiki is not edited")

**Adopted by:** [Vulnerability reporting](SOP-security-policy)

### CISA-P-SECURITY-CONTACT

**When There Is New Vulnerability Information but No Available Patch** (page 10), verbatim:

> If an agency discovers a vulnerability in OSS with an associated CVE ID, the agency should follow the project’s vulnerability disclosure policy (VDP) or security policy, if available. *(p. 10)*
>
> If a project does not have a published VDP, agencies should contact the maintainer(s) to report the vulnerability and propose a fix, if possible. Security contact information may be in a SECURITY.md file. *(p. 10)*
>
> Lack of response to new vulnerability information from project maintainers should trigger a re-evaluation of OSS component use. Unresponsive maintainers may indicate that the OSS project is end-of-support. *(p. 10)*

Held in: [cisa-practices.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/cisa-practices.yaml#L271) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/cisa-practices.yaml "Opens a pull request to data/sources/cisa-practices.yaml in the repository; this wiki is not edited")

**Adopted by:** [Vulnerability reporting](SOP-security-policy)

### CISA-P-CONTRIB-MINIMAL

**Release OSS Projects on Public Repository** (page 17), verbatim:

> Contribution guidelines should aim to meet agency requirements while minimizing additional work imposed on potential contributors. *(p. 17)*
>
> Agencies should also identify any requirements for external contributors, though these should be minimal. For example, the code.mil site requires contributors to sign a Developer Certificate of Origin (DCO) indicating that they attest that their contribution is wholly their own. *(p. 17)*

Held in: [cisa-practices.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/cisa-practices.yaml#L284) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/cisa-practices.yaml "Opens a pull request to data/sources/cisa-practices.yaml in the repository; this wiki is not edited")

**Adopted by:** [Contribution guide](SOP-contributing)

### CISA-P-CONTRIB-TYPES

**Release OSS Projects on Public Repository** (page 17), verbatim:

> Agencies should specify the type of acceptable contributions. For example, some projects accept bug reports but do not accept code changes. *(p. 17)*

Held in: [cisa-practices.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/cisa-practices.yaml#L295) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/cisa-practices.yaml "Opens a pull request to data/sources/cisa-practices.yaml in the repository; this wiki is not edited")

**Adopted by:** [Contribution guide](SOP-contributing)

### CISA-P-CONTRIB-TESTS

**Release OSS Projects on Public Repository** (page 17), verbatim:

> If accepting code contributions, the project should require that contributors submit corresponding tests along with their code contribution and specify any required documentation or process. *(p. 17)*

Held in: [cisa-practices.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/cisa-practices.yaml#L302) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/cisa-practices.yaml "Opens a pull request to data/sources/cisa-practices.yaml in the repository; this wiki is not edited")

**Adopted by:** [Contribution guide](SOP-contributing)

### CISA-P-CODE-REVIEW

**Release OSS Projects on Public Repository** (page 17), verbatim:

> Code from external contributors should undergo review for suitability and go through the continuous integration pipeline (as with any change, internal or external). *(p. 17)*

Held in: [cisa-practices.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/cisa-practices.yaml#L309) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/cisa-practices.yaml "Opens a pull request to data/sources/cisa-practices.yaml in the repository; this wiki is not edited")

**Adopted by:** [Reviewed changes](SOP-change-review)

### CISA-P-RELEASE-MARK

**Maintain OSS Projects** (page 17), verbatim:

> Agencies should clearly identify updates or new version releases and follow the agency’s source code inventory process for each update or new version. *(p. 17)*

Held in: [cisa-practices.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/cisa-practices.yaml#L316) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/cisa-practices.yaml "Opens a pull request to data/sources/cisa-practices.yaml in the repository; this wiki is not edited")

**Adopted by:** [Trustworthy releases](SOP-release-integrity), [Version numbers that mean something](SOP-semantic-versioning)

### CISA-P-MAINT-SCANS

**Maintain OSS Projects** (page 17), verbatim:

> Software maintenance best practices—such as regular security scans and remediation—also apply to OSS projects. See the National Institute of Standards and Technology (NIST) Secure Software Development Framework (SSDF) for more information. *(p. 17)*

Held in: [cisa-practices.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/cisa-practices.yaml#L323) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/cisa-practices.yaml "Opens a pull request to data/sources/cisa-practices.yaml in the repository; this wiki is not edited")

**Adopted by:** [Code scanning](SOP-static-analysis), [Fix known vulnerabilities on time](SOP-vulnerability-remediation)

### CISA-P-ACTIVE-DEF

**Archive End-of-Support OSS Projects** (page 17), verbatim:

> An agency-maintained OSS project is considered actively maintained if none of the project’s dependencies are EOS and if security patches are applied by the BOD 26-04: Prioritizing Security Updates Based on Risk remediation timeline 20. *(p. 17)*
>
> In this case, agencies may assume “No” for the “Publicly Exposed” column of BOD 26-04 Table 1: Remediation Timelines. *(p. 17)*

Held in: [cisa-practices.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/cisa-practices.yaml#L331) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/cisa-practices.yaml "Opens a pull request to data/sources/cisa-practices.yaml in the repository; this wiki is not edited")

**Adopted by:** [Fix known vulnerabilities on time](SOP-vulnerability-remediation)

### CISA-P-EOS-MARK

**Archive End-of-Support OSS Projects** (page 17), verbatim:

> When an agency determines it will no longer maintain an OSS project, the agency should clearly indicate in the project’s repository that the OSS project is no longer maintained and will be unsupported going forward. In GitHub, for example, the agency would “archive” the project. *(p. 17)*

Held in: [cisa-practices.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/cisa-practices.yaml#L342) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/cisa-practices.yaml "Opens a pull request to data/sources/cisa-practices.yaml in the repository; this wiki is not edited")

**Adopted by:** [Clear end of support](SOP-archive-notice)

### CISA-P-EOS-PUBLISH

**Archive End-of-Support OSS Projects** (page 17), verbatim:

> Agencies may also consider submitting their project’s support information to the endoflife.date project and using the OpenEOX 21 schema to share support status information with downstream users. *(p. 17)*

Held in: [cisa-practices.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/cisa-practices.yaml#L350) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/cisa-practices.yaml "Opens a pull request to data/sources/cisa-practices.yaml in the repository; this wiki is not edited")

**Adopted by:** [Clear end of support](SOP-archive-notice)

### CISA-P-EOS-FORKS

**Archive End-of-Support OSS Projects** (page 18), verbatim:

> Agencies should also identify any active forks of the project of which they are aware. *(p. 18)*

Held in: [cisa-practices.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/cisa-practices.yaml#L357) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/cisa-practices.yaml "Opens a pull request to data/sources/cisa-practices.yaml in the repository; this wiki is not edited")

**Adopted by:** [Clear end of support](SOP-archive-notice)

### CISA-P-CONTRACT-RIGHTS

**Secure Rights for Government Reuse for Contractor-Developed Software** (page 18), verbatim:

> When contracting for custom software development, agencies should secure and enforce the rights needed to allow government-wide reuse of the code, as required by OMB M-16-21. Agencies should also consider requiring that contracts for custom software development make the software open source unless specifically exempted by the agency. In executing contracts for custom software development, agencies should aim to ensure that: The U.S. government has unlimited data rights to use, distribute, and modify all deliverables, products, designs, data, documentation, tests, source code, configuration, files, and other materials developed throughout the contract. Any software written will be stored using a modern version control system owned and controlled by the government. Any code repositories have a modern, permissive open source license attached; for example, MIT, ISC, or BSD-3 are suitable for public release pending review and approval by the government. The contractor is required to submit any functional, security, or quality corrections to OSS libraries used in the developed system back upstream to their origin source code repositories, following that repository’s process for contributions and agency official guidance. Any exceptions must be approved by the agency. *(p. 18)*

Held in: [cisa-practices.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/cisa-practices.yaml#L363) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/cisa-practices.yaml "Opens a pull request to data/sources/cisa-practices.yaml in the repository; this wiki is not edited")

**Departed from:** Federal contracting terms. ([_departures.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/_departures.yaml#L44) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/_departures.yaml "Opens a pull request to data/policies/_departures.yaml in the repository; this wiki is not edited"))

### CISA-P-SSDF

**Follow Secure Development Lifecycle Best Practices** (page 18), verbatim:

> As with all software, agencies should follow secure software development practices when developing and publishing OSS. The National Institute of Standards and Technology (NIST) SP 800-218: Secure Software Development Framework (SSDF) Version 1.1: Recommendations for Mitigating the Risk of Software Vulnerabilities outlines secure software development practices. OSS foundations publish guidance on secure software development for OSS. *(p. 18)*

Held in: [cisa-practices.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/cisa-practices.yaml#L380) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/cisa-practices.yaml "Opens a pull request to data/sources/cisa-practices.yaml in the repository; this wiki is not edited")

**Adopted by:** [Least-privilege automation](SOP-workflow-least-privilege)

### CISA-P-CI-PATCH-AUTO

**Patch Management at Scale** (page 10), verbatim:

> To benefit from the faster patch development and mitigate the impact of the newly discovered vulnerabilities, agencies should automate dependency management and patch management workflows. Automated workflows for applying and testing patches can be a part of a continuous integration/continuous delivery (CI/CD) pipeline. *(p. 10)*
>
> Such workflows can also automatically generate artifacts, such as SBOMs, that can further support software risk management. *(p. 10)*

Held in: [cisa-practices.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/cisa-practices.yaml#L389) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/cisa-practices.yaml "Opens a pull request to data/sources/cisa-practices.yaml in the repository; this wiki is not edited")

**Adopted by:** [Know and watch your dependencies](SOP-dependency-management)

### CISA-P-DEV-GUIDES

**What Is OSS? (fn 5); Default Open Source (fn 16)** (page 5, 13), verbatim:

> This document does not cover specific open source development practices in depth. Resources on open source development best practices include the CISA GitHub repository Development Guide and OpenSSF’s Best Practices for Open Source Developers. *(p. 5)*
>
> For examples of open source development best practices, see OpenSSF’s Best Practices for Open Source Developers and the CISA GitHub repository Development Guide. *(p. 13)*

Held in: [cisa-practices.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/cisa-practices.yaml#L400) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/cisa-practices.yaml "Opens a pull request to data/sources/cisa-practices.yaml in the repository; this wiki is not edited")

**Departed from:** A pointer to other guides. Their content enters through the OpenSSF baseline (the backbone). ([_departures.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/_departures.yaml#L45) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/_departures.yaml "Opens a pull request to data/policies/_departures.yaml in the repository; this wiki is not edited"))

### CISA-C-UPSTREAM

**Follow Established Patching Principles; Contributing to OSS Projects** (page 9, 11), verbatim:

> In general, agencies should apply the following two principles in approaching fixes or patches for OSS: (1) collaborate, don’t demand; (2) push fixes upstream. *(p. 9)*
>
> Agencies should contribute to the OSS projects they use. *(p. 11)*

Held in: [cisa-practices.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/cisa-practices.yaml#L411) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/cisa-practices.yaml "Opens a pull request to data/sources/cisa-practices.yaml in the repository; this wiki is not edited")

**Departed from:** About contributing to other projects. It isn't a control on OpenMBEE's own repositories. ([_departures.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/_departures.yaml#L46) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/_departures.yaml "Opens a pull request to data/policies/_departures.yaml in the repository; this wiki is not edited"))

### CISA-C-INTERNAL-REVIEW

**Contributing to OSS Projects** (page 11), verbatim:

> Contributions to OSS projects are public and thus require internal agency review before publication. Agencies should establish review processes that adhere to agency standards for public content review and that are sensitive to an OSS-specific context. Contributions may be high volume with quick turnarounds, such as when participating in asynchronous discussions or responding to questions. Many organizations have found that an Open Source Program Office (OSPO) is an effective organizational tool for integrating these unique considerations into agency processes. *(p. 11)*

Held in: [cisa-practices.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/cisa-practices.yaml#L420) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/cisa-practices.yaml "Opens a pull request to data/sources/cisa-practices.yaml in the repository; this wiki is not edited")

**Departed from:** An agency's review of its staff's outside contributions. Not a repository control. ([_departures.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/_departures.yaml#L47) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/_departures.yaml "Opens a pull request to data/policies/_departures.yaml in the repository; this wiki is not edited"))

### CISA-C-LEGAL

**Perform Legal Review** (page 11-12), verbatim:

> Agency legal counsel should review a project for suitability for agency contribution. Legal review helps determine whether the agency can contribute to the project in compliance with applicable legal requirements. The review may include, but is not necessarily limited to, evaluation of: *(p. 11)*
>
> The open source license(s) in use. Non-technical contribution guidelines and requirements. Compatibility with scope of the contract (if contribution comes from a contractor). Legal review need only happen once for a given OSS project unless there are changes to the project’s license or contribution criteria. *(p. 12)*

Held in: [cisa-practices.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/cisa-practices.yaml#L430) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/cisa-practices.yaml "Opens a pull request to data/sources/cisa-practices.yaml in the repository; this wiki is not edited")

**Departed from:** An agency's legal review before contributing elsewhere. Not a repository control. ([_departures.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/_departures.yaml#L48) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/_departures.yaml "Opens a pull request to data/policies/_departures.yaml in the repository; this wiki is not edited"))

### CISA-C-PRIVACY

**Perform Privacy Review** (page 12), verbatim:

> Agencies should review contributions to OSS projects for privacy concerns and train staff on what information is appropriate to contribute. Security, development, and operations (SecDevOps) tools can conduct automated privacy checks on contributions. *(p. 12)*
>
> For example, a test case written for a code change, which uses a piece of sensitive data as the basis for the test, should not be committed upstream. *(p. 12)*
>
> Sensitive information that may be mistakenly included in a contribution includes: Security keys Passwords Configuration information Hostnames and Internet Protocol addresses Authentication credentials *(p. 12)*

Held in: [cisa-practices.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/cisa-practices.yaml#L442) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/cisa-practices.yaml "Opens a pull request to data/sources/cisa-practices.yaml in the repository; this wiki is not edited")

**Departed from:** An agency's privacy review before contributing elsewhere. Secrets in OpenMBEE repositories are covered by secret-protection. ([_departures.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/_departures.yaml#L49) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/_departures.yaml "Opens a pull request to data/policies/_departures.yaml in the repository; this wiki is not edited"))

### CISA-C-INCENTIVES

**Contributing to OSS Projects** (page 11), verbatim:

> Agencies can use the following practices to incentivize OSS contributions: Note contributions to OSS projects in Contractor Performance Assessment Reports (CPAR) for software development activities. Recognize outstanding engineering by agency developers’ efforts through excellence awards. Include upstream deliverables as part of documented goals, plans, and performance measures for programs and for individuals, where appropriate. *(p. 11)*

Held in: [cisa-practices.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/cisa-practices.yaml#L456) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/cisa-practices.yaml "Opens a pull request to data/sources/cisa-practices.yaml in the repository; this wiki is not edited")

**Departed from:** An agency's incentives for staff contributions. Not a repository control. ([_departures.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/_departures.yaml#L50) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/_departures.yaml "Opens a pull request to data/policies/_departures.yaml in the repository; this wiki is not edited"))

### CISA-C4-CODEBASE

**Appendix A, the C4 Framework: Codebase** (page 24), verbatim:

> Codebase: The source code and dependencies that make up the software component of interest; *(p. 24)*
>
> Examples: Date of most recent commit, presence of Common Vulnerabilities and Exposures (CVE), out-of-date dependencies. *(p. 24)*

Held in: [cisa-practices.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/cisa-practices.yaml#L465) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/cisa-practices.yaml "Opens a pull request to data/sources/cisa-practices.yaml in the repository; this wiki is not edited")

**Departed from:** How consumers judge a codebase. It is served indirectly, by dependency-management and vulnerability-remediation, rather than being a control itself. ([_departures.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/_departures.yaml#L51) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/_departures.yaml "Opens a pull request to data/policies/_departures.yaml in the repository; this wiki is not edited"))

### CISA-C4-COMMUNITY

**Appendix A, the C4 Framework: Community** (page 24), verbatim:

> Community: The organization or group of individuals that maintains and contributes to the project; *(p. 24)*
>
> Examples: The number of maintainers, whether the project is part of a foundation, maintainers’ affiliation with organizations of concern. *(p. 24)*

Held in: [cisa-practices.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/cisa-practices.yaml#L473) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/cisa-practices.yaml "Opens a pull request to data/sources/cisa-practices.yaml in the repository; this wiki is not edited")

**Adopted by:** [Named owners](SOP-codeowners), [Governance roles are held openly](SOP-governance-roles-named), [Named maintainers match governance power](SOP-maintainers-match), [Verified code owners](SOP-verified-code-owners)

### CISA-C4-CONDUCT

**Appendix A, the C4 Framework: Conduct** (page 24), verbatim:

> Conduct: Expected behavior from maintainers and contributors as outlined in the project’s guidelines and observed behavior from project metadata; *(p. 24)*
>
> Examples: Whether there is a vulnerability disclosure policy (VDP), whether the project requires code review, whether maintainers accept their own commits, the associated license, code of conduct. *(p. 24)*

Held in: [cisa-practices.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/cisa-practices.yaml#L482) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/cisa-practices.yaml "Opens a pull request to data/sources/cisa-practices.yaml in the repository; this wiki is not edited")

**Adopted by:** [Reviewed changes](SOP-change-review)

### CISA-C4-CONFIG

**Appendix A, the C4 Framework: Configuration** (page 24), verbatim:

> Configuration: The implementation(s) of the software component. *(p. 24)*
>
> Examples: Whether the default configuration is secure, the level of configuration supported. *(p. 24)*

Held in: [cisa-practices.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/cisa-practices.yaml#L492) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/cisa-practices.yaml "Opens a pull request to data/sources/cisa-practices.yaml in the repository; this wiki is not edited")

**Adopted by:** [Documented security design](SOP-security-design)

### CISA-C4-HOLISTIC

**Appendix A, the C4 Framework: Use of categories** (page 24-25), verbatim:

> The four categories are a starting point for identifying what information about an OSS component would qualify it as trustworthy or untrustworthy. Rather than use one single data point to determine whether a project is trustworthy or not, this approach encourages software consumers to look holistically at the project before deciding. *(p. 24-25)*

Held in: [cisa-practices.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/cisa-practices.yaml#L500) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/cisa-practices.yaml "Opens a pull request to data/sources/cisa-practices.yaml in the repository; this wiki is not edited")

**Departed from:** Guidance on how consumers weigh criteria. Not a control. ([_departures.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/_departures.yaml#L52) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/_departures.yaml "Opens a pull request to data/policies/_departures.yaml in the repository; this wiki is not edited"))

### CISA-C4-S1-CRITERIA

**Appendix A, the C4 Framework: Step 1: Identify Criteria** (page 25), verbatim:

> 1. Identify Criteria: Select risk criteria from the C4 categories (codebase, community, conduct, configuration) that will be the basis for evaluating software trustworthiness. The National Institute of Standards and Technology (NIST) SP 800-218: Secure Software Development Framework (SSDF) Version 1.1: Recommendations for Mitigating the Risk of Software Vulnerabilities can help organizations identify relevant criteria. The risk manager or project manager should identify criteria in collaboration with their stakeholders through facilitation and elicitation of requirements. Criteria must be measurable. An example of an unmeasurable criterion is “the project follows software component transparency practices.” A measurable alternative is “the project includes a software bill of materials (SBOM) for each version.” *(p. 25)*

Held in: [cisa-practices.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/cisa-practices.yaml#L508) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/cisa-practices.yaml "Opens a pull request to data/sources/cisa-practices.yaml in the repository; this wiki is not edited")

**Departed from:** A consumer's evaluation step. The registry is meant to make our repositories easy to evaluate, and its checks are measurable, as this step asks. ([_departures.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/_departures.yaml#L54) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/_departures.yaml "Opens a pull request to data/policies/_departures.yaml in the repository; this wiki is not edited"))

### CISA-C4-S2-TOLERANCE

**Appendix A, the C4 Framework: Step 2: Determine Risk Tolerance** (page 25), verbatim:

> 2. Determine Risk Tolerance: Decide how much overall risk is acceptable given the intended use and deployed environment of the component and assign weights to each individual criterion. *(p. 25)*
>
> For example, risk tolerance for a component that will interact with personally identifiable information (PII) may be relatively low, whereas risk tolerance for a component that will support graphic design development may have a relatively high risk tolerance. *(p. 25)*
>
> Software choosers should assign each identified criterion a weight proportional to its impact on overall risk. *(p. 25)*
>
> This process can include selecting some criteria as red flags, meaning that failure of any one red flag criterion renders the component not trustworthy, even if all other criteria are met. *(p. 25)*

Held in: [cisa-practices.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/cisa-practices.yaml#L521) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/cisa-practices.yaml "Opens a pull request to data/sources/cisa-practices.yaml in the repository; this wiki is not edited")

**Departed from:** A consumer's evaluation step. Not a producer control. ([_departures.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/_departures.yaml#L55) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/_departures.yaml "Opens a pull request to data/policies/_departures.yaml in the repository; this wiki is not edited"))

### CISA-C4-S3-OBSERVE

**Appendix A, the C4 Framework: Step 3: Collect Observations** (page 25), verbatim:

> 3. Collect Observations: Derive the metrics needed for each criterion. Information collection should be repeatable and consistent across individual risk managers within the agency. The agency can collect information manually or with automated tools. *(p. 25)*
>
> Tools such as Hipcheck, CHAOSS, and Scorecard are freely available to gather information about some likely criteria of interest. *(p. 25)*
>
> Software choosers should carefully consider the details of the information tools provide. Scorecard, for example, can verify whether the project has an SBOM, but it will not look at the content of the SBOM. *(p. 25)*

Held in: [cisa-practices.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/cisa-practices.yaml#L537) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/cisa-practices.yaml "Opens a pull request to data/sources/cisa-practices.yaml in the repository; this wiki is not edited")

**Departed from:** A consumer's evaluation step. Not a producer control. ([_departures.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/_departures.yaml#L56) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/_departures.yaml "Opens a pull request to data/policies/_departures.yaml in the repository; this wiki is not edited"))

### CISA-C4-S4-EVALUATE

**Appendix A, the C4 Framework: Step 4: Evaluate Against Criteria** (page 25-26), verbatim:

> 4. Evaluate Against Criteria: Compare observations to each individual criterion and determine whether the component satisfies or fails each one. Each individual criterion should be assessed and the results documented for later review. For example, if one of the criteria is that there must be at least two active maintainers but there is only one, the component failed that criteria. *(p. 25-26)*

Held in: [cisa-practices.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/cisa-practices.yaml#L551) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/cisa-practices.yaml "Opens a pull request to data/sources/cisa-practices.yaml in the repository; this wiki is not edited")

**Departed from:** A consumer's evaluation step. Not a producer control. ([_departures.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/_departures.yaml#L57) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/_departures.yaml "Opens a pull request to data/policies/_departures.yaml in the repository; this wiki is not edited"))

### CISA-C4-S5-COMPARE

**Appendix A, the C4 Framework: Step 5: Compare Observed Risk to Risk Tolerance** (page 26), verbatim:

> 5. Compare Observed Risk to Risk Tolerance: Looking at how the component fared against the criteria, determine whether the component’s risk meets or exceeds the identified risk tolerance. *(p. 26)*
>
> In some cases, the results are clear, and it is obvious whether the component meets or exceeds the risk tolerance. This can happen when the component fails a red flag criterion or when it either meets all criteria or fails all of them. Using the criterion weights can help show whether the component’s overall risk is above or below the acceptable level. Based on these results, agencies decide whether to use the component, avoid it, gather more information, or move forward only with added safeguards. *(p. 26)*

Held in: [cisa-practices.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/cisa-practices.yaml#L560) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/cisa-practices.yaml "Opens a pull request to data/sources/cisa-practices.yaml in the repository; this wiki is not edited")

**Departed from:** A consumer's evaluation step. Not a producer control. ([_departures.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/_departures.yaml#L58) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/_departures.yaml "Opens a pull request to data/policies/_departures.yaml in the repository; this wiki is not edited"))

### CISA-C4-REEVAL

**Appendix A, the C4 Framework: Ongoing re-evaluation (body text)** (page 7-8, 10), verbatim:

> Agencies should rigorously evaluate the trustworthiness of OSS components both before adoption and throughout the time the component is in use. Ongoing re-evaluations are essential to maintaining strong software security practices and ensuring vigilance against emerging risks. Agencies should determine a schedule for regular re-evaluation of OSS already in use and identify events that trigger an immediate re-evaluation, such as new version releases. *(p. 7-8)*
>
> Lack of response to new vulnerability information from project maintainers should trigger a re-evaluation of OSS component use. *(p. 10)*
>
> As a last resort, agencies may take on maintenance of a fork of the component until a suitable alternative is identified. *(p. 10)*

Held in: [cisa-practices.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/cisa-practices.yaml#L573) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/cisa-practices.yaml "Opens a pull request to data/sources/cisa-practices.yaml in the repository; this wiki is not edited")

**Departed from:** How often consumers re-evaluate. The registry's scheduled runs serve this, from R2. ([_departures.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/policies/_departures.yaml#L53) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/policies/_departures.yaml "Opens a pull request to data/policies/_departures.yaml in the repository; this wiki is not edited"))
