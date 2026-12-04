# Learn R

**Live:** https://nlcsbiology.com/learn-r/

![Learn R's front page: its three courses, Variation in our class, Statistics in R and Starch curves in R](docs/img/screen.jpg)

Learn R, the language scientists use for data, with **real R running in the browser**
([webR](https://docs.r-wasm.org/webr/)): nothing to install, and nothing a student types or opens
leaves their computer. Three courses, one look:

- **Year 8 · Variation in our class** — measure the class, then summarise, graph and compare two groups.
- **IB Biology · Statistics in R** — the p-value, the normal distribution, SD and SE, then χ², the t-test
  and correlation, each told click by click before it is done in R. It follows the IB's own guidance: H₀ and H₁
  stated with every test, Welch's t-test for two groups (no test of the spread first), each normality check where
  the test looks, and ANOVA or Kruskal-Wallis before comparing pairs.
- **IB Biology B1.1 · Starch curves in R** — the calibration curve from the starch practical: average,
  choose the straight part, fit the line, read R², read off unknowns; in the browser, or download the
  script for RStudio.

Stages open one at a time: the next opens when the tasks of the one before are done. Progress is saved in
the student's browser.

Made by Dr Daniel Mompel Riera. Code: AGPL-3.0 (LICENSE). Teaching material: CC BY-NC-SA 4.0
(LICENSE-CONTENT). See NOTICE.

The `tools/` named here stay on Daniel's computer: they are not in this repository (since 18 Oct 2026), except `tools/live-check.mjs`, which GitHub runs every week to check that R still starts on the live pages.

For whoever edits it next: read `SPEC.md`, then run `node tools/check.mjs` (it runs every model answer in
real R). The KS3 sample class is invented (`tools/make-ks3-sample.R`).
