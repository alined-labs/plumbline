# How AI is used to build Plumbline

Plumbline is built by one person, Daniel M.C., with Claude as the main tool. This file says what agents draft and check, what I decide and approve myself, and how every change is reviewed, so the work can be judged for what it is. No lawyer has reviewed any part of it.

## How the build runs

- **Planning and the seed.** The plan, the contracts, the scaffolding of this repository, the drafts of ADR-0001 and ADR-0002 and the self-review protocol were drafted with Claude in a planning conversation. I reviewed and edited them before the first commit.
- **The design system and the logo.** The Alined design system (its tokens, the thirty component specs and the Plumbline logo) was designed with Claude, from interface references I collected, before the build started. A test checks every colour pair for contrast and for colour-vision distance ([`DESIGN.md`](DESIGN.md)).
- **Building.** Claude Code sessions each own one part of the system (corpus and benchmark, retrieval and evaluation, generation, API, front end, platform). They coordinate through a private log: each session takes one task at a time and records what it did and why.
- **The checks.** Hooks check every commit's message and scan it for secrets. CI runs the rest on a clean machine: linting, strict types, tests at four levels, accessibility.

## What I do myself

- **Decide.** Scope, architecture and every ADR's decision; which configuration ships, from the evidence.
- **Approve the core.** The chunker, the fusion SQL, the citation verifier, the abstention logic, the judge's calibration, the evaluation runner, the metrics, the statistics and the frozen benchmark change only when I approve that exact commit. Before I do, a separate Claude session that did not write the code reviews every changed line and reports its findings to me; I read them and decide.
- **Approve the evidence, not produce it.** The benchmark and the judge's labels are made by agents, as the next sections say; I approve the frozen set.

## The benchmark

- **Who writes the items.** Claude drafts the items: questions, reference answers and the articles they cite. Real questions from official FAQs and public forums seed some, paraphrased and never copied; the rest are marked `synthetic`.
- **Who checks them.** An item enters the frozen set only after it has been read against the pinned official text, on a different day from drafting, with the passage and a second official source recorded where one exists ([`docs/self-review.md`](docs/self-review.md)). Gemini, a different model family, is asked to argue against every reference answer; a disagreement is settled by reading the statute, never by either model.
- **What that check is worth.** Agreement between two models is not a lawyer's review, and the dataset card says so.

## The judge

The judge is validated on 100 constructed answers built by an agent from the benchmark: correct ones, and ones with one planted error each ([`evals/calibration/`](evals/calibration/README.md)). No answer has been labelled by a person; labels added later are reported beside the constructed ones, never mixed in.

## What agents never do

Approve their own core modules or a frozen benchmark, decide a licence basis, or touch real personal data.

## AI inside the product

Gemini and Claude models write the answers, by route: Gemini 3.5 Flash-Lite and 3.8 Flash, and Claude Sonnet 5.5. Claude Haiku judges them in the evaluation, with a Gemini judge's verdicts reported beside it wherever Claude wrote the answer, so no model judges its own family alone. Open models running locally embed and rerank. Every call is recorded, so every published number can be replayed without keys.
