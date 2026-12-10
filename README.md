# IJCAI-27 paper

Main track, Kyoto, August 7–13, 2027.
[Call for papers](https://2027.ijcai.org/ijcai-2027-call-for-papers-main-track/) ·
[submission process](https://2027.ijcai.org/ijcai-2027-submission-process/) ·
[ChairingTool](https://chairingtool.com/conferences/ijcai27/main-track?role=author)

| Date (23:59 AoE) | What |
| --- | --- |
| **2027-01-04** | Abstract: title, authors, contact details and a real abstract (placeholders are removed) |
| **2027-01-11** | Full paper, supplementary material and author information (ORCID for every author) |
| 2027-01-18 | Fee of USD 100 for non-primary papers |
| 2027-04-21 | Notification |

## Rules that bite

- **Length**: 7 pages of body, figures and tables included, plus at most 2 pages for references and the optional ethical statement. Longer papers are rejected without review.
- **Style**: `ijcai27.sty` unchanged. Smaller margins or fonts get the paper rejected. Line numbers stay on.
- **Double-blind**: no names, affiliations, acknowledgements, funding or contribution statement. Cite our own work in the third person. Anonymize the supplementary material and any code, hardcoded paths included. Clean the PDF metadata.
- **Abstract**: at most 200 words, one paragraph. Minor edits to the title and abstract are allowed until the paper deadline.
- **Keywords**: up to 3, ordered by relevance, from the list on ChairingTool. Candidates, to be checked there: *CSO: Satisfiability*, *CSO: Constraint optimization*, *PS: Scheduling*.
- **Supplementary material**: one PDF or ZIP of at most 50 MB, due with the paper. Reviewers do not have to read it.
- **Reciprocal reviewer**: one qualified author per submission, or an exemption request.
- **Reproducibility**: follow the [checklist](https://2027.ijcai.org/reproducibility/). It is not submitted, and a "Reproducibility" section is optional.

## Files

| File | Content |
| --- | --- |
| `abstract.tex` | The abstract. Its header lists the evidence behind each claim and what the pending ones need |
| `main.tex` | The paper: template preamble, anonymous author, and section skeleton with page budgets |
| `macros.tex` | `\pending{...}` |
| `references.bib` | Bibliography (`named` style) |
| `ijcai/` | `ijcai27.sty` and `named.bst` from the [author kit](https://www.ijcai.org/authors_kit) (`FormattingGuidelines-IJCAI-27.zip`), unchanged |

```sh
cd papers/ijcai27
TEXINPUTS=.:./ijcai//: BSTINPUTS=./ijcai//: latexmk -pdf main.tex
```

Or by hand: `pdflatex`, `bibtex`, `pdflatex`, `pdflatex` with the same variables.

`\pending{...}` marks a claim that the results do not support yet. None may remain at submission.

Before submitting, these must print nothing:

```sh
pdftotext main.pdf - | grep -iE "bermeo|coll|villaret|girona|udg"
pdfinfo main.pdf | grep -i author
```

## Story

Expose, then steer. Cutting planes beats resolution on pigeonhole formulas, but a PB solver gets that advantage only if (1) the encoding states the pigeonhole explicitly, since the solver may never derive it on its own (Vinyals et al., SAT 2018), and (2) those constraints are the ones that propagate and conflict, since conflict analysis only combines those.

- **Expose (modelling).** On the MSPSP, the model and the known implied constraints I1–I3 are natural PB constraints, yet MaxSAT wins, and I3 helps MaxSAT about as much as RoundingSat. The new I4 is a generalised pigeonhole (units of skill demand are pigeons, resources are holes). It helps RoundingSat far more than MaxSAT. This step alone is already a win. I5, and I4 over skill subsets, are compared alongside it.
- **Steer (solving).** Constraint priorities in RoundingSat propagate the pigeonhole constraints, and learned constraints lifted from them, first. This widens the gap.
- **Takeaway.** Being a PB constraint is not enough. Which implied constraints pay off depends on the proof system of the solver.

The comparison with MaxSAT/SAT shows where resolution-based solvers stall and PB succeeds. It is not a raw head-to-head.

Earlier route, for SAT 2027: [udg-lai/mspsp#154](https://github.com/udg-lai/mspsp/issues/154) and branch `paper/sat27`.

This worktree was created without the Git LFS files. To get them: `git lfs pull`.
