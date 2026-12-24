# Philippine Departmental Budget Reviews

Long-form budget analyses of selected Philippine departments and agencies,
tracing each peso from the Executive's proposal (NEP) through enactment
(GAA), release (allotment), commitment (obligation), and final cash payment
(disbursement). Each report covers the Office of the Secretary, current-year
**New Appropriations only**, FY 2018-2026 — with the FY 2027 proposal (NEP)
added to the most recent reviews.

**Live site:** <https://ajamontesa.github.io/ph-budget-analysis/index.html> —
the home page opens with five whole-of-budget reports, newest budget stage
first: an assessment of the FY 2027 budget bill as enrolled after the bicameral
conference (ratified 23 December 2026; pending the President's signature and any
line-item vetoes), an assessment of the Senate's third-reading version, an
assessment of the House's FY 2027 budget bill, an assessment of the President's
FY 2027 NEP, and a macro-fiscal backdrop. It then links to every published
department report, **special-funds** reviews of the lump-sum Special Purpose Funds
and the Unprogrammed Appropriations, and a set of cross-cutting **sectoral / cluster
briefings** that follow a theme across several departments.
The site is published via GitHub Pages from the `docs/` folder.

## Repository structure

```
budget-analysis/
├── data/
│   ├── Compiled_-_NEP-GAA-SAAODB-ByPAPLabelled.xlsx   # source data (one sheet per agency)
│   ├── Compiled_-_PAPs.xlsx                            # full P/A/P compilation, all agencies, SUCs, GOCC support, SPFs, FY 2018-2027; NEP, GAA, House bill (HGAB) and Senate committee report (SGAB) columns
│   ├── PH_Budget_Data_Set.xlsx                         # agency-level NEP/GAA totals and utilization (budget totals used to derive automatic and unprogrammed appropriations)
│   ├── dashboardData.RData                             # offline fallback copy of the PH-Econ-Data macro series
│   ├── Compiled_-_DPWH.xlsx                            # DPWH (separate structure: long-run OSec, by operating unit, and by sub-program/line item)
│   ├── Compiled_-_NEP-GAA-NoFAR1.xlsx                  # agencies without FAR No.1 (P/A/P NEP-GAA + agency-level SAAODB)
│   ├── Compiled_-_Unprogrammed.xlsx                    # Unprogrammed Appropriations (NEP_UA year totals, prog line items, prog_dept releases)
│   └── Compiled_-_Special_Purpose_Funds.xlsx           # lump-sum Special Purpose Funds (SPFs sheet: NEP/GAA by fund; Allotment_Releases: by fund x dept)
├── reports/                       # R Markdown sources (each is fully self-contained)
│   ├── index.Rmd                  # landing page -> knits to index.html
│   ├── Macro_Fiscal_Situation.Rmd # macro-fiscal backdrop -> macro-fiscal.html (pulls live data, see below)
│   ├── NEP_2027_Overall_Assessment.Rmd # whole-of-budget FY 2027 NEP assessment -> nep-2027-assessment.html
│   ├── GAA_2027_Assessment.Rmd     # FY 2027 enrolled bill (bicam) assessment -> gaa-2027-assessment.html
│   ├── SGAB_2027_Assessment.Rmd    # Senate FY 2027 GAB third-reading assessment -> sgab-2027-assessment.html
│   ├── HGAB_2027_Assessment.Rmd    # House FY 2027 GAB assessment -> hgab-2027-assessment.html
│   ├── DAR_OSEC_Budget_Analysis.Rmd
│   ├── DA_Budget_Analysis.Rmd
│   ├── DepEd_OSEC_Budget_Analysis.Rmd
│   ├── DENR_OSEC_Budget_Analysis.Rmd
│   ├── DOH_OSEC_Budget_Analysis.Rmd
│   ├── DOLE_Budget_Analysis.Rmd
│   ├── DSWD_OSEC_Budget_Analysis.Rmd
│   ├── DPWH_Budget_Analysis.Rmd
│   ├── TESDA_Budget_Analysis.Rmd
│   ├── CHED_Budget_Analysis.Rmd
│   ├── NCIP_Budget_Analysis.Rmd
│   ├── NCMF_Budget_Analysis.Rmd
│   ├── PCW_Budget_Analysis.Rmd
│   ├── NYC_Budget_Analysis.Rmd
│   ├── Unprogrammed_Appropriations.Rmd # standby-fund review -> unprogrammed.html
│   └── Special_Purpose_Funds.Rmd       # lump-sum SPF review -> special-purpose-funds.html
└── docs/                          # GitHub Pages root (published HTML output)
    ├── index.html
    ├── agency-budget-utilization.html  # embed page: frames the agency-level Connect Cloud dashboard
    ├── pap-browser.html                # embed page: frames the P/A/P-level Connect Cloud dashboard
    ├── gaa-2027-assessment.html         # FY 2027 enrolled bill (bicam) assessment (featured, leads the page)
    ├── sgab-2027-assessment.html        # Senate third-reading assessment (featured)
    ├── hgab-2027-assessment.html        # House FY 2027 GAB assessment (featured)
    ├── hgab-2027-assessment-deck.html   # xaringan deck of the House assessment
    ├── hgab-2027-assessment.pdf         # print edition of the House assessment
    ├── nep-2027-assessment.html         # whole-of-budget FY 2027 NEP assessment (featured)
    ├── macro-fiscal.html               # macro & fiscal backdrop report (featured)
    ├── dar-osec.html
    ├── da-osec.html
    ├── deped-osec.html
    ├── denr-osec.html
    ├── doh-osec.html
    ├── dole.html
    ├── dswd-osec.html
    ├── dpwh.html
    ├── tesda.html
    ├── ched.html
    ├── ncip.html
    ├── ncmf.html
    ├── pcw.html
    ├── nyc.html
    ├── special-purpose-funds.html      # lump-sum Special Purpose Funds review (special fund, after the departments)
    ├── unprogrammed.html               # Unprogrammed Appropriations review (special fund, after the departments)
    ├── slides/                     # briefing decks (standalone HTML, one per agency)
        ├── DAR_OSEC_Budget_Analysis.html
        ├── DA_Budget_Analysis.html
        ├── DepEd_OSEC_Budget_Analysis.html
        ├── DENR_OSEC_Budget_Analysis.html
        ├── DOH_OSEC_Budget_Analysis.html
        ├── DOLE_Budget_Analysis.html
        ├── TESDA_Budget_Analysis.html
        ├── CHED_Budget_Analysis.html
        ├── DSWD_OSEC_Budget_Analysis.html
        ├── NCIP_Budget_Analysis.html
        ├── NCMF_Budget_Analysis.html
        ├── PCW_Budget_Analysis.html
        └── NYC_Budget_Analysis.html
    └── clusters/                   # sectoral / cluster briefing decks (standalone HTML)
        ├── ARE_Cluster_Budget_Analysis.html   # Accountability, Rights, and Environment
        ├── EH_Cluster_Budget_Analysis.html    # Education and Health
        └── LSP_Cluster_Budget_Analysis.html   # Labor and Social Protection
```

Every `.Rmd` is **self-contained**: it carries its own CSS and R setup, so it
knits with nothing but the file itself plus the data workbook. There are no
shared helper scripts or stylesheets to manage.

## Requirements

R (≥ 4.2) with `rmarkdown`, `knitr`, `dplyr`, `tidyr`, `ggplot2`, `scales`,
`kableExtra`, `readxl`, `stringr`, `DT`, plus Pandoc. (`index.Rmd` needs only
`rmarkdown` + `tibble`; it does not read the data workbook.)

**The macro-fiscal backdrop report is different from the agency reports.**
`reports/Macro_Fiscal_Situation.Rmd` does not read a workbook in `data/`. It
pulls its actuals (national accounts, Treasury cash operations, debt, tax, and
CPI series) live at knit time from the public
[`PH-Econ-Data`](https://github.com/ajamontesa/PH-Econ-Data) repository, and the
medium-term fiscal targets (MTFF) are embedded in the Rmd itself. So it re-knits
from just the `.Rmd` with a network connection, and no macro workbook is
committed here. It, the FY 2027 NEP overall assessment (`nep-2027-assessment.html`), the
House FY 2027 GAB assessment (`hgab-2027-assessment.html`), the Senate third-reading
assessment (`sgab-2027-assessment.html`), and the enrolled-bill assessment
(`gaa-2027-assessment.html`) are the five featured top-level reports, placed on the landing page by the `features` table in
`reports/index.Rmd` (edit, reorder, or clear that table to change them). They
render right after the dashboards and before the department reports, ordered
newest budget stage first: enrolled bill, Senate bill, House bill, NEP, then the
macro-fiscal backdrop. The four FY 2027 assessments read `Compiled_-_PAPs.xlsx`,
`Compiled_-_DPWH.xlsx` and `PH_Budget_Data_Set.xlsx` from `data/`, and pull the
macro series from PH-Econ-Data at knit time (falling back to `data/dashboardData.RData`).
The Senate and enrolled-bill reports compare government corporations at program
level only, because the bills don't itemize them further. The enrolled-bill
assessment covers the bicameral conference version before signature; once the
President signs, it should be re-knit against the GAA and the veto message.

## Workflow

1. **Update the data.** Add or revise the workbook in `data/`.
2. **Author a slide deck** for the new department in R Markdown (your step).
3. **Generate the long-form document** version of that report.
4. **Knit** each `.Rmd` to HTML and place the output in `docs/`:

   ```r
   rmarkdown::render("reports/DepEd_OSEC_Budget_Analysis.Rmd",
                     output_file = "deped-osec.html", output_dir = "docs")
   ```

   The report RMDs look for the workbook at `../data/...` (i.e. when knit from
   `reports/`) and at `data/...` (when knit from the repo root), so either
   works.
5. **Update the index.** Open `reports/index.Rmd`, edit the `agencies` table
   (add a row, or flip a `status` from `"planned"` to `"published"`), knit it
   to `index.html`, and place it in `docs/`. The landing page needs no data
   file.
6. **(Optional) Publish the briefing slides.** Put the deck's knitted HTML in
   `docs/slides/` (the current decks keep their source-style names, e.g.
   `docs/slides/DepEd_OSEC_Budget_Analysis.html`), then add one line to the
   `slides_paths` map in `reports/index.Rmd` —
   `DepEd = "slides/DepEd_OSEC_Budget_Analysis.html"` — and re-knit `index.html`.
   A "Briefing slides" link then appears on that agency's row (it works for
   `planned` agencies too, so slides can go up before the long-form report).
   Leave a code out of `slides_paths` to keep its link hidden, so the page never
   shows a dead link.

   > **Slide decks must be self-contained.** xaringan knits by default to a small
   > HTML that depends on a sibling `libs/` folder; that single file renders
   > blank on its own. Knit with `self_contained: true` in the deck's YAML to get
   > one portable file (the decks currently in `docs/slides/` are already built
   > this way — remark.js and images are inlined, so they work even offline).
7. **(Optional) Add an interactive dashboard.** The dashboards themselves are R
   Shiny apps that run on **Posit Connect Cloud** (GitHub Pages serves static
   files only and cannot run R) — they live in the separate `ph-budget-dashboards`
   repo. This repo only holds a small **embed page** per dashboard that frames the
   live app, each pointing to its own Connect Cloud URL. Two are published so far:
   the agency-level **Agency Budget & Utilization** (`agency-budget-utilization.html`)
   and the **P/A/P Browser** (`pap-browser.html`). To add another: drop the embed
   page into `docs/`, then add one row to the `dashboards` tribble in
   `reports/index.Rmd` (`title`, `scope`, `href`) and re-knit `index.html`. A navy
   dashboard band then renders at the **top of the landing page**, above the reports
   (it pluralizes its heading automatically and shows one card per dashboard). Leave
   the tribble empty to hide the band entirely.
8. **(Optional) Add a sectoral / cluster briefing.** These are cross-cutting
   briefing decks organised by sector rather than by a single agency. Drop the
   self-contained deck into `docs/clusters/` (keeping its source-style name,
   e.g. `docs/clusters/ARE_Cluster_Budget_Analysis.html`), then add one row to
   the `clusters` tribble in `reports/index.Rmd` (`code`, `title`, `scope`,
   `href`) and re-knit `index.html`. A **"Sectoral briefings"** section then
   renders near the bottom of the landing page, one card per deck. Leave the
   tribble empty to hide the section. The same self-contained rule applies as
   for agency slides — knit the deck with `self_contained: true`.
9. **Commit and push.** GitHub Pages serves the update.

## Data notes

- **Scope:** Current New Appropriations only — excludes Continuing and
  Automatic Appropriations and Special Purpose Fund transfers.
- **Coverage:** NEP (proposed) for FY 2018-2026, extended to FY 2027 in the
  most recent reviews (the FY 2027 GAA is not yet signed); GAA (enacted) for
  FY 2018-2026; the FY 2027 House bill (HB 10858, third-reading print), the
  Senate third-reading version (10 December 2026), and the enrolled bill
  (bicameral conference report ratified 23 December 2026) in `Compiled_-_PAPs.xlsx`,
  with the House and Senate versions also in `Compiled_-_DPWH.xlsx`; execution measures (Adjusted Allotments,
  Obligations, Disbursements) for FY 2018-2025.
- **Source:** DBM-published budget and execution data.
- **DPWH exception:** The DPWH review is department-wide (not OSec-only) and
  traces appropriations to 1988. It adds a granular encoding of DPWH's programs,
  sub-programs, and line items (FY 2014-2027) used to analyze what each program
  contains, the FY2022 shift from the Local Program to Convergence & Special
  Support, the items Congress adds versus cuts, and the FY2026 flood-control-scandal
  revision of the NEP.
