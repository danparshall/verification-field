# Open problems in verifying AI agreements (beta)

If countries agree to limit AI, how could each check that the others comply? This is a map of 206 problems that still need work, in 12 areas, drawn from [44 documents](references.md).

Conceived and overseen by Dan Parshall, Ph.D., a data scientist, using natural language processing methods together with AI models. This is a beta version. It is public but unindexed, available for community feedback. See [how it was made, and what has not been checked](how-it-was-made.md).

## Where to start

Pick an area. Each page lists its problems, and each problem says what is unsolved, what progress would look like, how far public work has got, and which documents raise it.

| Area | Problems | Posed | Analyzed | Started | Done | Failed |
|---|---|---|---|---|---|---|
| [Chip production, ownership and location](areas/chip-supply.md) | 8 | 1 | 6 | 1 | 0 | 0 |
| [Hidden sites and secret projects](areas/hidden-projects.md) | 8 | 1 | 6 | 1 | 0 | 0 |
| [Trustworthy chips, firmware and attestation](areas/trusted-chips.md) | 19 | 2 | 8 | 9 | 0 | 0 |
| [Trustworthy monitoring equipment and facilities](areas/monitoring-equipment.md) | 16 | 2 | 8 | 6 | 0 | 0 |
| [Limits and licences built into hardware](areas/hardware-limits.md) | 24 | 3 | 18 | 3 | 0 | 0 |
| [Declared work is true and complete](areas/declared-work.md) | 17 | 2 | 3 | 12 | 0 | 0 |
| [Kind and amount of computing](areas/workload-kind.md) | 10 | 2 | 4 | 4 | 0 | 0 |
| [Models, training data and use](areas/models-and-use.md) | 28 | 8 | 9 | 11 | 0 | 0 |
| [Protection of secrets and model weights](areas/secrets.md) | 15 | 7 | 4 | 4 | 0 | 0 |
| [Rule content and sufficient proof](areas/rules-and-proof.md) | 21 | 6 | 15 | 0 | 0 | 0 |
| [Institutions, politics and enforcement](areas/institutions.md) | 28 | 8 | 20 | 0 | 0 | 0 |
| [Readiness of the verification field](areas/field-readiness.md) | 12 | 4 | 4 | 4 | 0 | 0 |

- **Posed:** a document states the problem, and no public document we hold reports work on it.
- **Analyzed:** a design, protocol, analysis, model or simulation exists, but nothing has been built, run on hardware, or run on real data.
- **Started:** something built, measured or run on real data bears on the question, but does not yet answer it.
- **Done:** a public document answers every part of the question within a stated scope.
- **Failed:** a test, proof or systematic assessment shows that a named family of mechanisms does not work.

## How to send a correction

[Open an issue](https://github.com/danparshall/verification-field/issues) and give the problem's id, such as `controls-01`. Useful things to tell us:

- a problem that is already solved, or work we missed
- a statement that is wrong or unclear
- a problem that is missing, or two that are the same

Please don't send pull requests that edit these files: they are generated, and the next build would overwrite the change. We make the correction at the source.

If something here should not be public, please don't open an issue. Write to dan@canaryinstitute.ai.

## What is here

- [areas/](areas): the problems, one page for each area
- [references.md](references.md): the documents behind the list
- [how-it-was-made.md](how-it-was-made.md): the method, and what has not been checked
- [site/](site): the same list as web pages, with the data files:
  - [problems.csv](site/problems.csv): one row per problem, with its text and what it bears on
  - [problem_sources.csv](site/problem_sources.csv): the documents that raise each problem
  - [related_papers.csv](site/related_papers.csv): the related work from other fields listed for each problem
