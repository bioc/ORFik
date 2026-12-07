---
name: orfik-development
description: Develop and validate ORFik R/C++ code and reproducible Bioconductor vignettes in this repository.
---

Read the root AGENTS.md and recent commits first. Inspect related callers,
tests, and Bioconductor methods before changing behavior.

Run from the repository root:

```sh
env -u LC_ALL R --vanilla -q -e 'devtools::load_all("."); devtools::test(filter = "granges_helpers")'
```

Use the checkout for subprocess tests too. Preserve coordinates, strand,
seqinfo, outer transcript names, inner range names, and metadata: these are
separate contracts. Test both strands and exon-spanning ranges. Use grDT()
for range table conversion to avoid duplicate reserved names columns on newer
Bioconductor. Prefer direct data.table row/column updates over nested subset
replacement; copy caller-owned tables before reference updates.

RcppExports files are generated. Change native definitions and regenerate
with Rcpp::compileAttributes(). Compare complete public calls, including
conversion and allocation costs, and assert equal biological results before
timing. See benchmark/transcript_mapping/README.md and
vignettes/Speed_optimization.Rmd.

Keep vignettes reproducible with bundled fixtures and temporary outputs.
Basic examples should not require downloads, aligners, or worker processes.
Render changed vignettes after loading the checkout. Report local package
versions and skipped integration tests separately from remote devel coverage.
