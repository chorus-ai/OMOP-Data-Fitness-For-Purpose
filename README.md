# OMOP Data Fitness for Purpose

This repository provides a Jupyter-based, read-only screening tool for research teams and data custodians working with the OMOP CDM on PostgreSQL. It helps answer a practical question: **Does this site's data contain the records, coding, timing, and linkages we need for a specific clinical use case, and what should we verify before using them?**

Data fitness for purpose means that data are suitable for a defined use. The same dataset can support one analysis and be inadequate for another. This tool provides an initial screen using a limited set of measurements. It does not certify site readiness, validate phenotypes, or modify the database.

## What the default run checks

| Clinical topic | What the screen examines | What it does not establish |
| --- | --- | --- |
| Microbiology and antimicrobial susceptibility testing (AST) | Candidate concepts, culture counts and positivity, and the presence of relevant data structures | Validated links between specimens, organisms, and susceptibility results |
| Continuous infusions | Norepinephrine and propofol candidates, timestamps, intervals, and rate-like values | Validated administration or dose trajectories |
| Mechanical ventilation | Candidate procedure, observation, and device records, plus timing and visit fields | Ventilation episodes or their duration |
| Code status | Candidate records and broad code-status categories | Separate estimates for do-not-resuscitate and do-not-intubate orders, or the sequence of changes |
| Fluid balance | Selected intake and output records and fields needed to calculate balance | A validated net fluid balance |
| Dialysis and renal replacement therapy (RRT) | Candidate treatment and fluid-removal records and their co-occurrence | Treatment indications or validated sessions |
| Blood transfusion | Candidate records, semantic groupings, and visit linkage checks | Administered red-cell units, pediatric transfusion volume, or overlap with the first ICU day |

The default run executes **18 SQL queries**: six historical queries whose logic is preserved with schema substitution only, and 12 adapted transfusion aggregate queries. The [screening manifest](config/screening_manifest.json) and [query manifest](config/manifest.json) document the executed queries. Supplementary SQL under [sql/](sql/) is not run by the notebook button.

## Run one site

**You need:** Python, the full repository, and a read-only account for an authorized, single-site PostgreSQL schema. The queries target OMOP CDM 5.4. Confirm your site's CDM and vocabulary versions before interpreting results.

1. Open a terminal in the environment where Jupyter runs. From the repository root, activate your project Python environment, then run:

   ```bash
   python -m pip install -r requirements/notebook.txt -r requirements/db.txt
   python -m jupyter lab Run_site_assessment.ipynb
   ```

2. Select that Python environment as the notebook kernel and run the setup cell.
3. Enter the database host, port, name, user, and schema. Choose a site alias and a private output location outside the repository. **The alias labels the report; it does not filter a shared schema.** The selected schema must already be limited to the intended site.
4. Confirm the site scope, click **Run all screening checks**, and enter the database password at the prompt. Do not save credentials in the notebook.
5. Review the query execution statuses before interpreting the report. Repeat the workflow separately for each site.

See the [notebook guide](docs/NOTEBOOK_GUIDE.md) for setup and troubleshooting.

## What you get

- **DOCX and PDF reports** with measurement definitions, observed values, denominator descriptions, limitations, and suggested follow-up.
- **CSV and JSON summaries and findings** for review or downstream processing.
- **Raw aggregate query results and run provenance** to trace findings back to the queries that produced them.

The interpretation engine applies query-specific rules. A zero is different from a missing, unavailable, or failed result. A result without a matching rule stays unmapped; the tool does not infer meaning from its label. Suggested actions are follow-up checks, not automatic corrections or clinical conclusions.

Open the synthetic [PDF](example/feedback_report.pdf), [editable DOCX](example/feedback_report.docx), or [example exports](example/). The example contains no real site or patient data. Keep real results outside the repository and review them under your site's disclosure policy before sharing.

## Documentation

- [Report format and interpretation](docs/README_REPORT.md)
- [Evidence and limitations of the metric rules](docs/EVIDENCE.md)
- [Validation and test scope](docs/VALIDATION.md)
```
