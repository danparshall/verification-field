# How this list was made

[← The problems](README.md)

Conceived and overseen by Dan Parshall, Ph.D., a data scientist, using natural language processing methods together with AI models.

This breakdown used a combination of:

- agent review
- exact quotes checked mechanically via python script
- problem statements formed from quotes and surrounding content
- natural-language processing (TF-IDF and K-means) for topic grouping
- human cross-checking of selected problem statements and grouping areas
- de-duplication screening on cosine similarity, followed by agent review

In numbers:

- Under Dan Parshall's direction, AI models read 44 documents on verifying AI agreements and picked out about 6,000 statements.
- Other model runs compared 206 of the 206 problems with the statements behind them: 198 matched. Most of the rest include a statement that belongs elsewhere.
- 60 problems list related work from other fields, 108 papers in all. Models matched them from titles and abstracts.

## What has not been checked

- The list is public but unindexed, available for community feedback.
- A problem is listed because one of the documents raises it. We have not searched the wider literature, so some may already be solved.
- Dan Parshall checked many of the related papers' titles, but the papers themselves have not been individually reviewed. A paper listed here does not mean that its authors work on AI, or have seen this site.
- The list is not complete. Some problems were left out of this version, so the numbering has gaps.

## What each problem bears on

Each problem is marked with the checks that solving it would help. A problem can have several marks.

- **correctness:** Is what was declared true?
- **completeness (declared):** Is there undeclared work at declared sites?
- **completeness (covert):** Are there undeclared sites, chips or copies of a model?
- **compliance:** Taking the declaration as true, is it allowed by the rules?
- **tooling:** Can the instruments and methods be trusted, and do they keep secrets?
- **cost:** What would the checks cost in money, speed or time to build?
- **prevention:** Does this make a violation physically or technically hard to commit?

## Status

Two AI models rated each problem separately from the documents and papers we hold; where they differed, the less advanced rating is shown. We have not searched the wider literature, so a Posed or Analyzed problem may have work we have not seen.

- **Posed:** a document states the problem, and no public document we hold reports work on it.
- **Analyzed:** a design, protocol, analysis, model or simulation exists, but nothing has been built, run on hardware, or run on real data.
- **Started:** something built, measured or run on real data bears on the question, but does not yet answer it.
- **Done:** a public document answers every part of the question within a stated scope.
- **Failed:** a test, proof or systematic assessment shows that a named family of mechanisms does not work.

## Corrections

[Open an issue](https://github.com/danparshall/verification-field/issues) with the problem's id. If something here should not be public, write to dan@canaryinstitute.ai instead.
