# OpenMBEE repository registry: the review pack

> **PROVISIONAL** until the OpenMBEE maintainers approve it. Rendered by `scripts/wiki.py` from the commit named in the sidebar; never edit this wiki by hand: each publish replaces it. The model it shows is in [Open-MBEE/repo-registry](https://github.com/Open-MBEE/repo-registry). To propose a change, open a pull request to the model file linked on each row ([how](Home#how-to-propose-a-change)).

This wiki summarizes the registry's model for the maintainers' review: what kinds and tiers mean, what each repository is and why, what each policy asks and of whom, and where each policy comes from. Nothing here is in effect yet: no repository is checked and no rule is enforced. The registry is at the sandbox stage, and this is a draft for the maintainers to question and change.

| Page | What it shows |
|---|---|
| [Taxonomy](Taxonomy) | The types, stages and tiers; every kind, its tier, and how a repository gets it (the rules' heuristics in words, a type topic, or a maintainer's decision) |
| [Repositories](Repositories) | All 182 repositories, and the organization's administration, grouped by kind, with tier, source of the kind, and the pilot marked |
| [Policies](Policies) | All 22 policies: the kinds and tiers each is in effect for, its rule in words, its citations, and its SOP page |
| [Sources](Sources) | The cited sources, and for each item the policies that adopt it, or why we depart from it |

## What we ask of you

Read the pack, and either agree or propose a change. First, the co-founders choose OpenMBEE's first owners and maintainers, because that group governs everything else; until then the named maintainers are a placeholder ([maintainer-policy.md](https://github.com/Open-MBEE/repo-registry/blob/main/docs/maintainer-policy.md)). Then the maintainers approve, in turn: the taxonomy ([Taxonomy](Taxonomy)), the policies ([Policies](Policies) and their SOPs), the pilot (marked on [Repositories](Repositories)), and each pilot repository's kind. Until then everything here is PROVISIONAL and demonstrative: drawn from real data, but not a decision.

## How the model fits together

A repository has a **type** and a **stage** in its lifecycle. Together they name its **kind**, and the kind gives its **tier**, which says how strict the controls are. Each policy says, with a rule over type, stage and tier, where it is in effect. So a repository's kind decides which policies apply to it. A kind says what a repository is, not whether its duties are done: that is checked by the policies, later (WP6).

## How to propose a change

Every row on these pages links to the file in the repository that holds it, with a **propose a change** link. That link edits the model file, never this wiki, which is rendered from code. A change is a pull request to that file:

1. Read the row's source first: the [Taxonomy](Taxonomy) says how a kind is given, and the [Sources](Sources) say where each policy comes from.
2. Click **propose a change** on the row, change the record, and open a pull request with your reason.
3. The required check (named `check`) validates the model on every pull request, so an invalid change can't be merged. Its summary also shows how the change would alter these pages. Discuss the change in the pull request; a draft pull request is a good way to start a conversation, and an issue in the repository suits a question that isn't a proposal yet.
4. Who merges: a kind change, any maintainer; the maintainer list and maintainers' powers, an owner ([current-state.md](https://github.com/Open-MBEE/repo-registry/blob/main/docs/current-state.md)). After a merge, an owner republishes the wiki from `main` by hand (`scripts/render.py --mode live`); until WP7 publishes it from CI, the wiki can lag `main`, and the sidebar names the commit you are reading.

A repository's code owners can also declare its type themselves, with one `openmbee-<type>` GitHub topic ([Taxonomy](Taxonomy#how-a-type-is-declared)).
