# Traceability Matrix: Weather Data (Day 25)

## Metadata
| Key | Value |
| --- | --- |
| ID | TM-001 |
| CrossReference | [BC-001], [SA-001], [PP-001], [DICT-001], [MIL-001], [MIL-002], [MIL-003], [MIL-004], [MIL-005], [MIL-006] |

## Version History
| Date | Status | Author | Reviewer | Change | Commit |
| --- | --- | --- | --- | --- | --- |
| 2026-11-15 | Accepted | Jens Tirsvad Nielsen | AI as stand-in for S01 | Initial version; created with the review records of the baseline (autonomous, not independent) | [3786b5e] |

---

## Purpose

Tracks backward and forward links between the artifact instances of Weather Data (Day 25) so that the traceability of the documents is measurable. A row is added or updated whenever an instance is created or reviewed.

## Traceability Table

| Artifact Instance | Type | Language | Domain | Upstream (Backward Link) | Downstream (Forward Link) | Last Reviewed (RC-ID) |
| --- | --- | --- | --- | --- | --- | --- |
| [BC-001] | Business Case | en | education | - | [SA-001], [PP-001], [DICT-001], [MIL-001], [MIL-002], [MIL-003], [MIL-004], [MIL-005], [MIL-006] | [RC-014] (Go, re-review of the whole document), [RC-001] (Go, the first review) |
| [SA-001] | Stakeholder Analysis | en | education | [BC-001] | [PP-001], [DICT-001] | [RC-015] (Go, re-review of the whole document), [RC-002] (Go, the first review) |
| [PP-001] | Project Plan | en | education | [BC-001], [SA-001] | [MIL-001], [MIL-002], [MIL-003], [MIL-004], [MIL-005], [MIL-006] | [RC-016] (Go, review of the whole document; the plan had no review record before) |
| [DICT-001] | Domain Dictionary | en | education | [BC-001], [SA-001] | - | [RC-017] (Go, re-review after the change of domain and order), [RC-003] (Go, the first review) |
| [MIL-001] | Milestone / Gateway | en | education | [BC-001], [PP-001] | [MIL-002] | [RC-018] (Go, re-review after the metadata change), [RC-004] (Go, the first review) |
| [MIL-002] | Milestone / Gateway | en | education | [BC-001], [MIL-001] | [MIL-003] | [RC-019] (Go, re-review after the metadata change), [RC-005] (Go, the first review) |
| [MIL-003] | Milestone / Gateway | en | education | [BC-001], [MIL-002] | [MIL-004] | [RC-020] (Go, re-review after the metadata change), [RC-006] (Go, the first review) |
| [MIL-004] | Milestone / Gateway | en | education | [BC-001], [MIL-003] | [MIL-005] | [RC-021] (Go, re-review after the metadata change), [RC-007] (Go, the first review) |
| [MIL-005] | Milestone / Gateway | en | education | [BC-001], [MIL-004] | [MIL-006] | [RC-022] (Go, re-review after the metadata change), [RC-008] (Go, the first review) |
| [MIL-006] | Milestone / Gateway | en | education | [BC-001], [PP-001], [MIL-005] | - | [RC-023] (Go) |
| Wiki | Wiki | en, da, ms | education | [BC-001] | - | [RC-024] (Go-with-conditions) |
| Python code of MIL-001 (`src/weather/__init__.py`, `src/weather/constants.py`, `tests/test_constants.py`) | Python Source Code (PY) | - | - | [MIL-001] | - | [RC-009] |
| Python code of MIL-002 (`src/weather/csv_reader.py`, `weather_data.csv`, `tests/`) | Python Source Code (PY) | - | - | [MIL-002] | - | [RC-010] |
| Python code of MIL-003 (`src/weather/analysis.py`, `tests/`) | Python Source Code (PY) | - | - | [MIL-003] | - | [RC-011] |
| Python code of MIL-004 (`src/weather/export.py`, `src/weather/__main__.py`, `tests/`) | Python Source Code (PY) | - | - | [MIL-004] | - | [RC-012] |
| Python code of MIL-005 (no Python file changed) | Python Source Code (PY) | - | - | [MIL-005] | - | [RC-013] |

## Concern Coverage

| Concern (CN-ID) | Views that answer it | Decisions (ADR) | Quality check (TP) | Status |
| --- | --- | --- | --- | --- |
| CN-001 | [MIL-002], [MIL-003], [MIL-004] | - | - | Covered |
| CN-002 | [MIL-002] (criterion 7), [MIL-004] (criterion 3) | - | - | Covered |
| CN-003 | [PP-001] (one branch and one pull request per gateway), [MIL-005] (criterion 8), [MIL-006] (criteria 1 and 7) | - | - | Covered |
| CN-004 | [MIL-001] (criterion 5), [MIL-002], [MIL-003] | - | - | Covered |
| CN-005 | [MIL-001] (criterion 7), [MIL-005] (criterion 5), [MIL-006] (criterion 4) | - | - | Covered |
| CN-006 | [MIL-001] (criterion 9), [MIL-005] (criterion 7) | - | - | Covered |
| CN-007 | [MIL-005] (criteria 1 to 4) | - | - | Covered |
| CN-008 | [MIL-001] (criterion 3), [MIL-002] (criterion 6), [MIL-003] (criterion 8) | - | - | Covered |
| CN-009 | [MIL-006] (criteria 1, 3, 4 and 5) | - | - | Covered |

## Open Inconsistencies

| # | Views | Inconsistency | Found in (RC-ID) | Status | Resolved in |
| --- | --- | --- | --- | --- | --- |
| - | - | none found | - | Closed | - |

## Coverage Notes

- No view, design or test-plan artifact exists (the scope excludes them), so the concerns are covered by the Go/No-Go criteria of the milestones. In Upstream, `-` means foundational; in Downstream, `-` means nothing is built on it yet.
- The source code is reviewed in RC-009 to RC-013 and not again in [MIL-006]. These records and this matrix have no QC checklist for themselves and are not reviewed.
- The domain of every artifact is `education` since [MIL-006]; the earlier review records state the former domain `it` as it was at the time, and [MIL-005] still names the wiki pages `Home.da` and `Home.ms`, which are `Home-da` and `Home-ms` since [MIL-006].

---

[BC-001]: ../business-case.md
[SA-001]: ../stakeholder-analysis.md
[PP-001]: ../project-plan.md
[DICT-001]: ../dictionary.md
[MIL-001]: ../milestones/mil-001-project-foundation.md
[MIL-002]: ../milestones/mil-002-read-with-csv.md
[MIL-003]: ../milestones/mil-003-pandas-analysis.md
[MIL-004]: ../milestones/mil-004-create-and-export.md
[MIL-005]: ../milestones/mil-005-screenshot-wiki-and-finish.md
[MIL-006]: ../milestones/mil-006-framework-baseline.md
[RC-001]: ./reviews/rc-001-business-case.md
[RC-002]: ./reviews/rc-002-stakeholder-analysis.md
[RC-003]: ./reviews/rc-003-dictionary.md
[RC-004]: ./reviews/rc-004-mil-001.md
[RC-005]: ./reviews/rc-005-mil-002.md
[RC-006]: ./reviews/rc-006-mil-003.md
[RC-007]: ./reviews/rc-007-mil-004.md
[RC-008]: ./reviews/rc-008-mil-005.md
[RC-009]: ./reviews/rc-009-mil-001-code.md
[RC-010]: ./reviews/rc-010-mil-002-code.md
[RC-011]: ./reviews/rc-011-mil-003-code.md
[RC-012]: ./reviews/rc-012-mil-004-code.md
[RC-013]: ./reviews/rc-013-mil-005-code.md
[RC-014]: ./reviews/rc-014-business-case-baseline.md
[RC-015]: ./reviews/rc-015-stakeholder-analysis-baseline.md
[RC-016]: ./reviews/rc-016-project-plan-baseline.md
[RC-017]: ./reviews/rc-017-dictionary-baseline.md
[RC-018]: ./reviews/rc-018-milestone-001-baseline.md
[RC-019]: ./reviews/rc-019-milestone-002-baseline.md
[RC-020]: ./reviews/rc-020-milestone-003-baseline.md
[RC-021]: ./reviews/rc-021-milestone-004-baseline.md
[RC-022]: ./reviews/rc-022-milestone-005-baseline.md
[RC-023]: ./reviews/rc-023-milestone-006.md
[RC-024]: ./reviews/rc-024-wiki.md
[3786b5e]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/025-weather/commit/3786b5e505c578cf7e7683004bee900f1ea2dd18
