# Source: NIST SP 800-161 Rev. 1, Cybersecurity Supply Chain Risk Management

> **PROVISIONAL** until the OpenMBEE maintainers approve it. Rendered by `scripts/wiki.py` from the commit named in the sidebar; never edit this wiki by hand: each publish replaces it. From `data/sources/nist-800-161.yaml`. To propose a change, open a pull request to the model file linked on each row ([how](Home#how-to-propose-a-change)).

Secondary source. Version read: NIST SP 800-161r1-upd1, 2022-05; Update 1 (the PDF read was last modified 2024-10-30), [NIST.SP.800-161r1-upd1](https://doi.org/10.6028/NIST.SP.800-161r1-upd1). Back to [Sources](Sources).

*About this source:* The Supplemental C-SCRM Guidance for each control, verbatim, without the page's running header. Page numbers are the printed ones.

2 controls: 2 adopted by a policy, 0 departed from with a reason.

| Control | Title | Adopted by, or departed |
|---|---|---|
| [SR-4](#sr-4) | Provenance | [Trustworthy releases](SOP-release-integrity), [Verified code owners](SOP-verified-code-owners) |
| [SR-6](#sr-6) | Supplier Assessments and Reviews | [Verified code owners](SOP-verified-code-owners) |

### SR-4

**Provenance** (page 159), verbatim:

> Provenance should be documented for systems, system components, and associated data throughout the SDLC. Enterprises should consider producing SBOMs for applicable and appropriate classes of software, including purchased software, open source software, and in-house software. SBOMs should be produced using only NTIA-supported SBOM formats that can satisfy [NTIA SBOM] EO 14028 NTIA minimum SBOM elements. Enterprises producing SBOMs should use [NTIA SBOM] minimum SBOM elements as framing for the inclusion of primary components. SBOMs should be digitally signed using a verifiable and trusted key. SBOMs can play a critical role in enabling organizations to maintain provenance. However, as SBOMs mature, organizations should ensure they do not deprioritize existing C-SCRM capabilities (e.g., vulnerability management practices, vendor risk assessments) under the mistaken assumption that SBOM replaces these activities. SBOMs and the improved transparency that they are meant to provide for organizations are a complementary, not substitutive, capability. Organizations that are unable to appropriately ingest, analyze, and act on the data that SBOMs provide likely will not improve their overall C-SCRM posture. Federal agencies should refer to Appendix F to implement this guidance in accordance with Executive Order 14028 on Improving the Nation's Cybersecurity.

Held in: [nist-800-161.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/nist-800-161.yaml#L12) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/nist-800-161.yaml "Opens a pull request to data/sources/nist-800-161.yaml in the repository; this wiki is not edited")

**Adopted by:** [Trustworthy releases](SOP-release-integrity), [Verified code owners](SOP-verified-code-owners)

### SR-6

**Supplier Assessments and Reviews** (page 159-160), verbatim:

> In general, an enterprise should consider any information pertinent to the security, integrity, resilience, quality, trustworthiness, or authenticity of the supplier or their provided services or products. Enterprises should consider applying this information against a consistent set of core baseline factors and assessment criteria to facilitate equitable comparison (between suppliers and over time). Depending on the specific context and purpose for which the assessment is being conducting, the enterprise may select additional factors. The quality of information (e.g., its relevance, completeness, accuracy, etc.) relied upon for an assessment is also an important consideration. Reference sources for assessment information should also be documented. The C-SCRM PMO can help define requirements, methods, and tools for the enterprise’s supplier assessments. Departments and agencies should refer to Appendix E for further guidance concerning baseline risk factors and the documentation of assessments and Appendix F to implement this guidance in accordance with Executive Order 14028, Improving the Nation’s Cybersecurity.

Held in: [nist-800-161.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/sources/nist-800-161.yaml#L27) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/sources/nist-800-161.yaml "Opens a pull request to data/sources/nist-800-161.yaml in the repository; this wiki is not edited")

**Adopted by:** [Verified code owners](SOP-verified-code-owners)
