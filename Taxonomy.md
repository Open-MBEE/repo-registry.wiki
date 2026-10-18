# Taxonomy

> **PROVISIONAL** until the OpenMBEE maintainers approve it. Rendered by `scripts/wiki.py` from the commit named in the sidebar; never edit this wiki by hand: each publish replaces it. From `data/taxonomy/kinds.yaml` and `data/taxonomy/tiers.yaml`. To propose a change, open a pull request to the model file linked on each row ([how](Home#how-to-propose-a-change)).

## Types

| Type | Meaning | Held in |
|---|---|---|
| tool | Software that people install, run, or build on. | [kinds.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/kinds.yaml#L23) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/kinds.yaml "Opens a pull request to data/taxonomy/kinds.yaml in the repository; this wiki is not edited") |
| media | The website, documentation, teaching material, example models, and the organization's shared pages and images. | [kinds.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/kinds.yaml#L24) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/kinds.yaml "Opens a pull request to data/taxonomy/kinds.yaml in the repository; this wiki is not edited") |
| research | Ideas explored in public, often by one person working alone. Often archived once work on it stops. | [kinds.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/kinds.yaml#L25) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/kinds.yaml "Opens a pull request to data/taxonomy/kinds.yaml in the repository; this wiki is not edited") |
| governance | How the organization itself is governed. Only two things are this type: the repo-registry repository, which holds the organization's rules for its repositories, and the administration of the GitHub organization. The administration isn't a repository, but it gets a kind in the same way, so that its controls can be checked too. | [kinds.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/kinds.yaml#L26) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/kinds.yaml "Opens a pull request to data/taxonomy/kinds.yaml in the repository; this wiki is not edited") |

## Stages

Adopted from the CNCF and OpenSSF project lifecycles ([Sources](Sources)).

| Stage | Meaning | Held in |
|---|---|---|
| sandbox | The first stage, for early and experimental work. Big changes, including ones that break things for users, are expected. One person working alone is fine. For a tool, it has no numbered release yet, or its releases are still numbered below 1.0 (for example 0.4.2). This stage, like the other three, is taken from two large open-source foundations, the Cloud Native Computing Foundation (CNCF) and the Open Source Security Foundation (OpenSSF), which call it "Sandbox". | [kinds.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/kinds.yaml#L34) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/kinds.yaml "Opens a pull request to data/taxonomy/kinds.yaml in the repository; this wiki is not edited") |
| incubating | The middle stage. The work is past the experimental phase and becoming stable, with fewer breaking changes, and people are starting to use it. For a tool, it has released version 1.0 or later. The open-source foundations CNCF and OpenSSF call this stage "Incubating". | [kinds.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/kinds.yaml#L40) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/kinds.yaml "Opens a pull request to data/taxonomy/kinds.yaml in the repository; this wiki is not edited") |
| graduated | The most mature stage. For software or media, it is widely used in real work, with several maintainers, settled governance and steady, careful releases. For the administration of the organization, it means governance that is settled and in everyday use. The automatic recommendations never suggest this stage. The maintainers who run the OpenMBEE organization on GitHub give it, based on evidence. The open-source foundations CNCF and OpenSSF call this stage "Graduated". | [kinds.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/kinds.yaml#L44) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/kinds.yaml "Opens a pull request to data/taxonomy/kinds.yaml in the repository; this wiki is not edited") |
| archived | Finished. The repository is archived on GitHub, so nobody can change it any more. This is the last stage. Same stage as the open-source foundations CNCF and OpenSSF call "Archived". | [kinds.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/kinds.yaml#L50) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/kinds.yaml "Opens a pull request to data/taxonomy/kinds.yaml in the repository; this wiki is not edited") |

## Tiers

A tier says how strict the controls are. A kind gives the tier.

| Tier | Meaning | Kinds | Held in |
|---|---|---|---|
| high | The strictest controls. For mature, graduated tools that many people depend on in real work, where every release must be carefully controlled, and for anything that governs the organization itself. | [tool/graduated](Taxonomy#toolgraduated), [governance/graduated](Taxonomy#governancegraduated) | [tiers.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/tiers.yaml#L8) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/tiers.yaml "Opens a pull request to data/taxonomy/tiers.yaml in the repository; this wiki is not edited") |
| medium | Moderate controls. For media that many people rely on, such as the website, and for tools that have released version 1.0 or later but are not yet graduated. | [tool/incubating](Taxonomy#toolincubating), [media/incubating](Taxonomy#mediaincubating), [media/graduated](Taxonomy#mediagraduated), [governance/incubating](Taxonomy#governanceincubating) | [tiers.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/tiers.yaml#L13) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/tiers.yaml "Opens a pull request to data/taxonomy/tiers.yaml in the repository; this wiki is not edited") |
| low | Light controls. The repository needs a named person who looks after it, and nothing more. This includes tools that are still experimenting, with no release yet or releases numbered below 1.0. | [tool/sandbox](Taxonomy#toolsandbox), [media/sandbox](Taxonomy#mediasandbox), [research/sandbox](Taxonomy#researchsandbox), [research/incubating](Taxonomy#researchincubating), [research/graduated](Taxonomy#researchgraduated), [governance/sandbox](Taxonomy#governancesandbox) | [tiers.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/tiers.yaml#L18) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/tiers.yaml "Opens a pull request to data/taxonomy/tiers.yaml in the repository; this wiki is not edited") |
| none | No controls. For archived repositories: once a repository is archived, nobody can change it, so there is nothing left to control. | [tool/archived](Taxonomy#toolarchived), [media/archived](Taxonomy#mediaarchived), [research/archived](Taxonomy#researcharchived) | [tiers.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/tiers.yaml#L23) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/tiers.yaml "Opens a pull request to data/taxonomy/tiers.yaml in the repository; this wiki is not edited") |

## Kinds

| Kind | Tier | Given by the rules? | Repositories |
|---|---|---|---|
| [tool/sandbox](Taxonomy#toolsandbox) | low | yes | [72](Repositories#toolsandbox) |
| [tool/incubating](Taxonomy#toolincubating) | medium | yes | [15](Repositories#toolincubating) |
| [tool/graduated](Taxonomy#toolgraduated) | high | no, a decision only | [0](Repositories#toolgraduated) |
| [tool/archived](Taxonomy#toolarchived) | none | yes | [21](Repositories#toolarchived) |
| [media/sandbox](Taxonomy#mediasandbox) | low | no, a decision only | [0](Repositories#mediasandbox) |
| [media/incubating](Taxonomy#mediaincubating) | medium | yes | [26](Repositories#mediaincubating) |
| [media/graduated](Taxonomy#mediagraduated) | medium | no, a decision only | [0](Repositories#mediagraduated) |
| [media/archived](Taxonomy#mediaarchived) | none | yes | [0](Repositories#mediaarchived) |
| [research/sandbox](Taxonomy#researchsandbox) | low | yes | [7](Repositories#researchsandbox) |
| [research/incubating](Taxonomy#researchincubating) | low | no, a decision only | [0](Repositories#researchincubating) |
| [research/graduated](Taxonomy#researchgraduated) | low | no, a decision only | [0](Repositories#researchgraduated) |
| [research/archived](Taxonomy#researcharchived) | none | yes | [0](Repositories#researcharchived) |
| [governance/sandbox](Taxonomy#governancesandbox) | low | no, a decision only | [1](Repositories#governancesandbox) |
| [governance/incubating](Taxonomy#governanceincubating) | medium | no, a decision only | [0](Repositories#governanceincubating) |
| [governance/graduated](Taxonomy#governancegraduated) | high | no, a decision only | [1](Repositories#governancegraduated) |

### tool/sandbox

**Tier:** low. **Held in:** [kinds.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/kinds.yaml#L170) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/kinds.yaml "Opens a pull request to data/taxonomy/kinds.yaml in the repository; this wiki is not edited")

A tool that is still experimenting: no numbered release yet, or releases still numbered below 1.0. It needs a named person to look after it, and controls are kept light so that experiments stay easy. When it releases version 1.0, it becomes an incubating tool.

**How a repository gets it:**

- The rules give it when all of these hold:
  - Its type is tool: its code owners declared it with the openmbee-tool topic, or, with no type topic, it started here, GitHub reports a programming language for it, and it has no media or research words.
  - It is not archived.
  - Not: its latest numbered release is version 1.0 or later.
- Or its code owners declare the type tool with the `openmbee-tool` topic, and the rules give the stage.
- Or a maintainer decides it, by a merged pull request to `registry.yaml`, which no rule or topic changes afterwards.

### tool/incubating

**Tier:** medium. **Held in:** [kinds.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/kinds.yaml#L178) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/kinds.yaml "Opens a pull request to data/taxonomy/kinds.yaml in the repository; this wiki is not edited")

A tool at version 1.0 or later that people are starting to rely on. It gets moderate controls. It becomes a graduated tool when the maintainers judge that it is widely used and well governed.

**How a repository gets it:**

- The rules give it when all of these hold:
  - Its type is tool: its code owners declared it with the openmbee-tool topic, or, with no type topic, it started here, GitHub reports a programming language for it, and it has no media or research words.
  - It is not archived.
  - Its latest numbered release is version 1.0 or later.
- Or its code owners declare the type tool with the `openmbee-tool` topic, and the rules give the stage.
- Or a maintainer decides it, by a merged pull request to `registry.yaml`, which no rule or topic changes afterwards.

### tool/graduated

**Tier:** high. **Held in:** [kinds.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/kinds.yaml#L185) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/kinds.yaml "Opens a pull request to data/taxonomy/kinds.yaml in the repository; this wiki is not edited")

A mature tool that many people depend on in real work. Every release needs careful control, so it gets the strictest controls. The automatic recommendations never suggest this kind. The maintainers who run the OpenMBEE organization on GitHub choose it directly.

**How a repository gets it:**

- The rules never give this kind; only a maintainer's decision does.
- Or a maintainer decides it, by a merged pull request to `registry.yaml`, which no rule or topic changes afterwards.

### tool/archived

**Tier:** none. **Held in:** [kinds.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/kinds.yaml#L191) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/kinds.yaml "Opens a pull request to data/taxonomy/kinds.yaml in the repository; this wiki is not edited")

An archived tool. Nobody can change it any more.

**How a repository gets it:**

- The rules give it when all of these hold:
  - Its type is tool: its code owners declared it with the openmbee-tool topic, or, with no type topic, it started here, GitHub reports a programming language for it, and it has no media or research words.
  - It is archived on GitHub.
- Or its code owners declare the type tool with the `openmbee-tool` topic, and the rules give the stage.
- Or a maintainer decides it, by a merged pull request to `registry.yaml`, which no rule or topic changes afterwards.

### media/sandbox

**Tier:** low. **Held in:** [kinds.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/kinds.yaml#L199) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/kinds.yaml "Opens a pull request to data/taxonomy/kinds.yaml in the repository; this wiki is not edited")

Draft or trial media. The automatic recommendations never suggest this kind. The maintainers who run the OpenMBEE organization on GitHub choose it directly.

**How a repository gets it:**

- The rules never give this kind; only a maintainer's decision does.
- Or a maintainer decides it, by a merged pull request to `registry.yaml`, which no rule or topic changes afterwards.

### media/incubating

**Tier:** medium. **Held in:** [kinds.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/kinds.yaml#L203) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/kinds.yaml "Opens a pull request to data/taxonomy/kinds.yaml in the repository; this wiki is not edited")

Media that people use and rely on, such as the website, documentation and teaching material.

**How a repository gets it:**

- The rules give it when all of these hold:
  - Its type is media: its code owners declared it with the openmbee-media topic, or, with no type topic, it has no research words and either started here with media words or holds only notebooks or models, or it is a fork whose changes of ours are mostly models.
  - It is not archived.
- Or its code owners declare the type media with the `openmbee-media` topic, and the rules give the stage.
- Or a maintainer decides it, by a merged pull request to `registry.yaml`, which no rule or topic changes afterwards.

### media/graduated

**Tier:** medium. **Held in:** [kinds.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/kinds.yaml#L209) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/kinds.yaml "Opens a pull request to data/taxonomy/kinds.yaml in the repository; this wiki is not edited")

Mature media that the whole community depends on. Media gets at most moderate controls, so that it stays easy to contribute to. The automatic recommendations never suggest this kind. The maintainers who run the OpenMBEE organization on GitHub choose it directly.

**How a repository gets it:**

- The rules never give this kind; only a maintainer's decision does.
- Or a maintainer decides it, by a merged pull request to `registry.yaml`, which no rule or topic changes afterwards.

### media/archived

**Tier:** none. **Held in:** [kinds.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/kinds.yaml#L215) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/kinds.yaml "Opens a pull request to data/taxonomy/kinds.yaml in the repository; this wiki is not edited")

Archived media. Nobody can change it any more.

**How a repository gets it:**

- The rules give it when all of these hold:
  - Its type is media: its code owners declared it with the openmbee-media topic, or, with no type topic, it has no research words and either started here with media words or holds only notebooks or models, or it is a fork whose changes of ours are mostly models.
  - It is archived on GitHub.
- Or its code owners declare the type media with the `openmbee-media` topic, and the rules give the stage.
- Or a maintainer decides it, by a merged pull request to `registry.yaml`, which no rule or topic changes afterwards.

### research/sandbox

**Tier:** low. **Held in:** [kinds.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/kinds.yaml#L223) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/kinds.yaml "Opens a pull request to data/taxonomy/kinds.yaml in the repository; this wiki is not edited")

Ideas being explored in public, often by one person. Controls are kept light on purpose, so that this kind of work stays easy.

**How a repository gets it:**

- The rules give it when all of these hold:
  - Its type is research: its code owners declared it with the openmbee-research topic, or, with no type topic, it started here with research words and no media words, or it is a fork with changes of ours that are not mostly models.
  - It is not archived.
- Or its code owners declare the type research with the `openmbee-research` topic, and the rules give the stage.
- Or a maintainer decides it, by a merged pull request to `registry.yaml`, which no rule or topic changes afterwards.

### research/incubating

**Tier:** low. **Held in:** [kinds.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/kinds.yaml#L230) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/kinds.yaml "Opens a pull request to data/taxonomy/kinds.yaml in the repository; this wiki is not edited")

Research that others are starting to use or build on. The automatic recommendations never suggest this kind. The maintainers who run the OpenMBEE organization on GitHub choose it directly.

**How a repository gets it:**

- The rules never give this kind; only a maintainer's decision does.
- Or a maintainer decides it, by a merged pull request to `registry.yaml`, which no rule or topic changes afterwards.

### research/graduated

**Tier:** low. **Held in:** [kinds.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/kinds.yaml#L234) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/kinds.yaml "Opens a pull request to data/taxonomy/kinds.yaml in the repository; this wiki is not edited")

Established research that others rely on, kept available, for example alongside a paper. Research stays lightly controlled. The automatic recommendations never suggest this kind. The maintainers who run the OpenMBEE organization on GitHub choose it directly.

**How a repository gets it:**

- The rules never give this kind; only a maintainer's decision does.
- Or a maintainer decides it, by a merged pull request to `registry.yaml`, which no rule or topic changes afterwards.

### research/archived

**Tier:** none. **Held in:** [kinds.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/kinds.yaml#L240) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/kinds.yaml "Opens a pull request to data/taxonomy/kinds.yaml in the repository; this wiki is not edited")

Archived research. Nobody can change it any more.

**How a repository gets it:**

- The rules give it when all of these hold:
  - Its type is research: its code owners declared it with the openmbee-research topic, or, with no type topic, it started here with research words and no media words, or it is a fork with changes of ours that are not mostly models.
  - It is archived on GitHub.
- Or its code owners declare the type research with the `openmbee-research` topic, and the rules give the stage.
- Or a maintainer decides it, by a merged pull request to `registry.yaml`, which no rule or topic changes afterwards.

### governance/sandbox

**Tier:** low. **Held in:** [kinds.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/kinds.yaml#L251) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/kinds.yaml "Opens a pull request to data/taxonomy/kinds.yaml in the repository; this wiki is not edited")

Governance that is still being set up and tried out. Light controls, like a sandbox tool, so that it can change quickly. repo-registry has this kind until the maintainers buy in and work together to calibrate it.

**How a repository gets it:**

- The rules never give this kind; only a maintainer's decision does.
- Or a maintainer decides it, by a merged pull request to `registry.yaml`, which no rule or topic changes afterwards.

### governance/incubating

**Tier:** medium. **Held in:** [kinds.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/kinds.yaml#L257) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/kinds.yaml "Opens a pull request to data/taxonomy/kinds.yaml in the repository; this wiki is not edited")

Governance that the maintainers have taken up and are calibrating together, before it becomes the canonical source. Controls like an incubating tool. Nothing has this kind yet; repo-registry is expected to pass through it.

**How a repository gets it:**

- The rules never give this kind; only a maintainer's decision does.
- Or a maintainer decides it, by a merged pull request to `registry.yaml`, which no rule or topic changes afterwards.

### governance/graduated

**Tier:** high. **Held in:** [kinds.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/kinds.yaml#L263) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/kinds.yaml "Opens a pull request to data/taxonomy/kinds.yaml in the repository; this wiki is not edited")

Established governance: the administration of the GitHub organization itself, and repo-registry once it is accepted as the canonical source. The strictest controls, because whatever governs must be at least as strict as what it governs. It carries the organization's policies and the repository policies together.

**How a repository gets it:**

- The rules never give this kind; only a maintainer's decision does.
- Or a maintainer decides it, by a merged pull request to `registry.yaml`, which no rule or topic changes afterwards.

## Not defined

| Type and stage | Why no kind | Held in |
|---|---|---|
| governance/archived | Only two things have the governance type, and neither is archived. | [kinds.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/kinds.yaml#L274) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/kinds.yaml "Opens a pull request to data/taxonomy/kinds.yaml in the repository; this wiki is not edited") |

## How a type is declared

A repository's code owners can declare its type with exactly one of these GitHub topics. A topic declares the type only; the stage still comes from the rules or a maintainer's decision. None, or more than one, declares nothing. Precedence: the rules, then the topic, then a maintainer's decision.

| Topic | Type | Held in |
|---|---|---|
| `openmbee-tool` | tool | [kinds.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/kinds.yaml#L60) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/kinds.yaml "Opens a pull request to data/taxonomy/kinds.yaml in the repository; this wiki is not edited") |
| `openmbee-media` | media | [kinds.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/kinds.yaml#L61) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/kinds.yaml "Opens a pull request to data/taxonomy/kinds.yaml in the repository; this wiki is not edited") |
| `openmbee-research` | research | [kinds.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/kinds.yaml#L62) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/kinds.yaml "Opens a pull request to data/taxonomy/kinds.yaml in the repository; this wiki is not edited") |
| `openmbee-governance` | governance | [kinds.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/kinds.yaml#L63) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/kinds.yaml "Opens a pull request to data/taxonomy/kinds.yaml in the repository; this wiki is not edited") |

## Why a repository is unclassified

The rules leave a repository unclassified when no kind, or more than one, matches. The first reason below that holds is the one given.

| Reason | Held in |
|---|---|
| A mirror: a copy of its upstream project, with no changes of ours on its default branch. | [kinds.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/kinds.yaml#L277) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/kinds.yaml "Opens a pull request to data/taxonomy/kinds.yaml in the repository; this wiki is not edited") |
| Declares governance with a topic: governance kinds are assigned only, by a maintainer's decision. | [kinds.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/kinds.yaml#L277) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/kinds.yaml "Opens a pull request to data/taxonomy/kinds.yaml in the repository; this wiki is not edited") |
| An example: media if it is there to show others, research if it is there to learn for ourselves. Its code owners can declare the type with an openmbee-&lt;type&gt; topic. | [kinds.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/kinds.yaml#L277) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/kinds.yaml "Opens a pull request to data/taxonomy/kinds.yaml in the repository; this wiki is not edited") |
| Its name or description reads as both media and research. | [kinds.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/kinds.yaml#L277) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/kinds.yaml "Opens a pull request to data/taxonomy/kinds.yaml in the repository; this wiki is not edited") |
| Archived, with no type signal. Inert whatever its type. | [kinds.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/kinds.yaml#L277) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/kinds.yaml "Opens a pull request to data/taxonomy/kinds.yaml in the repository; this wiki is not edited") |
| No type signal. No media or research words, no programming language, and no type topic. Its code owners can declare the type with an openmbee-&lt;type&gt; topic. | [kinds.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/kinds.yaml#L277) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/kinds.yaml "Opens a pull request to data/taxonomy/kinds.yaml in the repository; this wiki is not edited") |

## Signals

The building blocks of the rules above, in words. The exact rule of each is in `data/taxonomy/kinds.yaml`.

| Signal | In words | Held in |
|---|---|---|
| `archived` | It is archived on GitHub. | [kinds.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/kinds.yaml#L128) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/kinds.yaml "Opens a pull request to data/taxonomy/kinds.yaml in the repository; this wiki is not edited") |
| `fork` | It is a fork of another project's repository. | [kinds.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/kinds.yaml#L129) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/kinds.yaml "Opens a pull request to data/taxonomy/kinds.yaml in the repository; this wiki is not edited") |
| `semver_release` | It has a release numbered in the vX.Y.Z (semantic versioning) style. | [kinds.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/kinds.yaml#L130) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/kinds.yaml "Opens a pull request to data/taxonomy/kinds.yaml in the repository; this wiki is not edited") |
| `semver_1_or_later` | Its latest numbered release is version 1.0 or later. | [kinds.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/kinds.yaml#L131) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/kinds.yaml "Opens a pull request to data/taxonomy/kinds.yaml in the repository; this wiki is not edited") |
| `commits_last_3_months` | It has commits on its default branch in the last 3 months. | [kinds.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/kinds.yaml#L132) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/kinds.yaml "Opens a pull request to data/taxonomy/kinds.yaml in the repository; this wiki is not edited") |
| `commits_last_12_months` | It has commits on its default branch in the last 12 months. | [kinds.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/kinds.yaml#L133) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/kinds.yaml "Opens a pull request to data/taxonomy/kinds.yaml in the repository; this wiki is not edited") |
| `media_words` | Its name or description reads as media: a website, documentation, a tutorial, an FAQ, a forum, proposals or specifications, assets, or a model (for example a name ending in .github.io or -model). | [kinds.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/kinds.yaml#L134) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/kinds.yaml "Opens a pull request to data/taxonomy/kinds.yaml in the repository; this wiki is not edited") |
| `research_words` | Its name or description reads as research (research, an experiment, a simulation, prompts, a formalization). | [kinds.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/kinds.yaml#L137) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/kinds.yaml "Opens a pull request to data/taxonomy/kinds.yaml in the repository; this wiki is not edited") |
| `code_language` | GitHub reports a programming language for it (not HTML, CSS, Jupyter Notebook, TeX or Markdown). | [kinds.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/kinds.yaml#L138) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/kinds.yaml "Opens a pull request to data/taxonomy/kinds.yaml in the repository; this wiki is not edited") |
| `example_words` | Its name or description says it is an example or examples. | [kinds.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/kinds.yaml#L139) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/kinds.yaml "Opens a pull request to data/taxonomy/kinds.yaml in the repository; this wiki is not edited") |
| `notebook_or_model_only` | It has no programming language, and holds notebooks or model files (.ipynb, .sysml, .kerml, .xmi, .mdzip). | [kinds.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/kinds.yaml#L140) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/kinds.yaml "Opens a pull request to data/taxonomy/kinds.yaml in the repository; this wiki is not edited") |
| `fork_ours` | It is a fork with commits of ours ahead of its upstream, on the default branch. | [kinds.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/kinds.yaml#L141) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/kinds.yaml "Opens a pull request to data/taxonomy/kinds.yaml in the repository; this wiki is not edited") |
| `fork_mirror` | It is a fork with no commits of ours ahead of its upstream (a mirror). | [kinds.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/kinds.yaml#L142) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/kinds.yaml "Opens a pull request to data/taxonomy/kinds.yaml in the repository; this wiki is not edited") |
| `fork_models` | It is a fork with commits of ours, and most of the files we changed are model files. | [kinds.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/kinds.yaml#L143) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/kinds.yaml "Opens a pull request to data/taxonomy/kinds.yaml in the repository; this wiki is not edited") |
| `owned_here` | It is not a fork; the project started here. | [kinds.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/kinds.yaml#L144) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/kinds.yaml "Opens a pull request to data/taxonomy/kinds.yaml in the repository; this wiki is not edited") |
| `type_declared` | Its code owners declared its type with exactly one openmbee-&lt;type&gt; topic. | [kinds.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/kinds.yaml#L145) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/kinds.yaml "Opens a pull request to data/taxonomy/kinds.yaml in the repository; this wiki is not edited") |
| `inferred_media` | The rules read it as media: no research words, and either it started here with media words or holds only notebooks or models, or it is a fork whose changes of ours are mostly models. | [kinds.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/kinds.yaml#L146) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/kinds.yaml "Opens a pull request to data/taxonomy/kinds.yaml in the repository; this wiki is not edited") |
| `inferred_research` | The rules read it as research: it started here with research words and no media words, or it is a fork with changes of ours that are not mostly models. | [kinds.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/kinds.yaml#L149) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/kinds.yaml "Opens a pull request to data/taxonomy/kinds.yaml in the repository; this wiki is not edited") |
| `inferred_tool` | The rules read it as a tool: it started here, has a programming language, and has no media or research words. | [kinds.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/kinds.yaml#L152) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/kinds.yaml "Opens a pull request to data/taxonomy/kinds.yaml in the repository; this wiki is not edited") |
| `is_media` | Its type is media: its code owners declared it with the openmbee-media topic, or, with no type topic, it has no research words and either started here with media words or holds only notebooks or models, or it is a fork whose changes of ours are mostly models. | [kinds.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/kinds.yaml#L153) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/kinds.yaml "Opens a pull request to data/taxonomy/kinds.yaml in the repository; this wiki is not edited") |
| `is_research` | Its type is research: its code owners declared it with the openmbee-research topic, or, with no type topic, it started here with research words and no media words, or it is a fork with changes of ours that are not mostly models. | [kinds.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/kinds.yaml#L157) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/kinds.yaml "Opens a pull request to data/taxonomy/kinds.yaml in the repository; this wiki is not edited") |
| `is_tool` | Its type is tool: its code owners declared it with the openmbee-tool topic, or, with no type topic, it started here, GitHub reports a programming language for it, and it has no media or research words. | [kinds.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/kinds.yaml#L161) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/kinds.yaml "Opens a pull request to data/taxonomy/kinds.yaml in the repository; this wiki is not edited") |
| `live` | It is not archived. | [kinds.yaml](https://github.com/Open-MBEE/repo-registry/blob/main/data/taxonomy/kinds.yaml#L164) · [propose a change](https://github.com/Open-MBEE/repo-registry/edit/main/data/taxonomy/kinds.yaml "Opens a pull request to data/taxonomy/kinds.yaml in the repository; this wiki is not edited") |
