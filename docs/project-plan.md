# Project Plan: Weather Data (Day 25)

## Metadata
| Key | Value |
| --- | --- |
| ID | PP-001 |
| CrossReference | [BC-001], [SA-001], [DICT-001], [MIL-001], [MIL-002], [MIL-003], [MIL-004], [MIL-005], [MIL-006] |
| Language | en |
| Domain | education |

## Version History
| Date | Status | Author | Reviewer | Change | Commit |
| --- | --- | --- | --- | --- | --- |
| 2026-10-13 | Deprecated | Jens Tirsvad Nielsen | S01 | Initial version; accepted by S01 (Product Owner) in chat on 2026-10-13 | [165e91a] |
| 2026-11-15 | Accepted | Jens Tirsvad Nielsen | AI as stand-in for S01 | Added the baseline milestone MIL-006, its scope coverage, dependency, risk and Gantt entries; filled the milestone links of MIL-001 to MIL-005; updated the open issues about the README template, the traceability matrix and the diagram check; set the domain to education; reviewed in autonomous mode, not independent | [3786b5e] |

---

## Purpose

This plan schedules the five milestones that deliver the Weather Data (Day 25) repository of [BC-001]. The milestones set up the repository, read the weather file with the `csv` library, read and analyse it with `pandas`, create and export a `DataFrame` with a main flow that prints the results, and finish the repository with a screenshot, a wiki in three languages and an end-to-end check. Each milestone is one gateway document, one branch and one pull request, so that every step is kept track of and reviewed before the next one starts. A sixth gateway, [MIL-006], was added on 2026-11-15 to bring the finished project to the baseline of the framework; it runs from 2026-11-15 to 2026-11-22.

## Planning Assumptions

- The phase starts 2026-10-14 and ends by 2026-10-23. All dates are proposed and need the Product Owner's confirmation (see Open Issues).
- Phase length: two days per milestone, sized for the spare time of S01, who owns every phase ([SA-001]).
- One branch per milestone, named after it (`mil-001-project-foundation` and so on), and one pull request that closes the issues of that milestone with one `Closes #N` line each. The planning documents themselves are delivered on the branch `plan-baseline`.
- S01 switched on autonomous mode in chat on 2026-10-13 (see `AGENTS.md`, Modes): S01's acceptance of this plan is the request, and the commit, the push, the pull request and its merge follow without further asking. The reviews are done by the assistant as stand-in for S01 and are not independent; each record says `Mode: autonomous, not independent`.
- The plan gate is enabled for commits in this clone: a commit that changes `src/` or `tests/` needs a `Task: MIL-NNN#N` trailer for an accepted, reviewed milestone.
- The tokens in `.env` are used only by commands that the assistant runs (repository description and topics, sync of issues); the project never imports, tests or tracks the file.
- The baseline gateway [MIL-006] starts 2026-11-15 and ends by 2026-11-22, one week (source: [BC-001], Assumptions). The end date of the plan moves from 2026-10-23 to 2026-11-22 because of it; the reason is the agreed minimum quality baseline of the framework.
- For [MIL-006] S01 has authorised the assistant to commit, push, open the pull request and merge it, and the review is done by an AI stand-in for S01 (source: [BC-001], Constraints; [SA-001], Conflicting Interests and Mitigations).
- The lecture summaries in the request (reading CSV data, then `DataFrame` and `Series`) are the specification; the two lectures are planned together because the second continues the first.

## Gateway Schedule

| Gateway | Document | Window | Decision date | Owner | Stories | Main deliverable | Milestone |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Project foundation | [MIL-001] | 2026-10-14 to 2026-10-15 | 2026-10-15 | S01 | None (see Open Issues) | `pyproject.toml`, `.gitignore`, `constants.py`, README, `Doxyfile`, CI workflow, repository description and topics | [milestone-119] |
| Read with the csv library | [MIL-002] | 2026-10-16 to 2026-10-17 | 2026-10-17 | S01 | None (see Open Issues) | `weather_data.csv`, `read_rows` and `read_temperatures`, with tests | [milestone-120] |
| Read and analyse with pandas | [MIL-003] | 2026-10-18 to 2026-10-19 | 2026-10-19 | S01 | None (see Open Issues) | `read_data`, conversions, average, maximum, row selection, Fahrenheit, with tests | [milestone-121] |
| Create and export a DataFrame | [MIL-004] | 2026-10-20 to 2026-10-21 | 2026-10-21 | S01 | None (see Open Issues) | `create_scores_frame`, `export_frame`, `python -m weather`, with tests | [milestone-122] |
| Screenshot, wiki and finish | [MIL-005] | 2026-10-22 to 2026-10-23 | 2026-10-23 | S01 | None (see Open Issues) | Screenshot in README and wiki; wiki in English, Danish and Bahasa Melayu; end-to-end verification | [milestone-123] |
| Framework baseline | [MIL-006] | 2026-11-15 to 2026-11-22 | 2026-11-22 | S01 | None (see Open Issues) | The framework release, the wiki pages in the framework's naming, the README in the framework template, the licence metadata, the traceability matrix and the review records | [milestone-536] |

```plantuml
@startgantt
Project starts 2026-10-14
[MIL-001 Project foundation] starts 2026-10-14 and ends 2026-10-15
[MIL-002 Read with the csv library] starts 2026-10-16 and ends 2026-10-17
[MIL-003 Read and analyse with pandas] starts 2026-10-18 and ends 2026-10-19
[MIL-004 Create and export a DataFrame] starts 2026-10-20 and ends 2026-10-21
[MIL-005 Screenshot, wiki and finish] starts 2026-10-22 and ends 2026-10-23
[MIL-001 Go/No-Go] happens 2026-10-15
[MIL-002 Go/No-Go] happens 2026-10-17
[MIL-003 Go/No-Go] happens 2026-10-19
[MIL-004 Go/No-Go] happens 2026-10-21
[MIL-005 Go/No-Go] happens 2026-10-23
[MIL-006 Framework baseline] starts 2026-11-15 and ends 2026-11-22
[MIL-006 Go/No-Go] happens 2026-11-22
@endgantt
```

## Scope Coverage

| Business Case scope item | Gateway |
| --- | --- |
| Constants in `constants.py`; `src/`, `tests/`, `docs/` layout | [MIL-001], extended in [MIL-002] to [MIL-004] |
| `pyproject.toml`, Python `.gitignore`, `Doxyfile`, README, continuous integration workflow | [MIL-001], README finished in [MIL-005] |
| Repository description and topics | [MIL-001] (task 7), checked again in [MIL-005] |
| The data file `weather_data.csv` | [MIL-002] |
| Lecture "Reading CSV data": reading with the `csv` library, temperatures as integers | [MIL-002] |
| Lecture "Reading CSV data": reading with `pandas` in one line | [MIL-003] |
| Lecture "DataFrame and Series": types, `to_dict`, `to_list`, average, maximum, row selection, Fahrenheit | [MIL-003] |
| Lecture "DataFrame and Series": creating a `DataFrame` from a dictionary and exporting it with `to_csv` | [MIL-004] |
| A main flow that prints the results | [MIL-004] |
| Screenshot in the README and on the wiki | [MIL-005] |
| Wiki in English, Danish and Bahasa Melayu | [MIL-005] |
| The baseline milestone: framework release, wiki pages, README template, licence metadata, traceability matrix, review records (objective 15) | [MIL-006] |

## Dependencies

```
MIL-001 → MIL-002 → MIL-003 → MIL-004 → MIL-005 → MIL-006
```

A No-Go on a gateway returns it to S01 for rework and moves every later date by the same number of days; no buffer day is planned.

[MIL-006] documents and baselines the finished program and changes no code. A No-Go on it leaves the program and the earlier gateways as they are, and S01 decides a new date.

## Plan Risks

| Risk | Impact | Mitigation |
| --- | --- | --- |
| The planning documents take longer to review than the work left on the code | The first gateway slips | Review [BC-001], [SA-001] and this plan together in one sitting; keep the milestones small |
| Author and reviewer are the same person (S01) | A review can miss a defect | Use the QC checklists and the pull request as the second look; recorded in [BC-001] |
| The git host has no Actions runner | The CI workflow is never executed | Run the same commands locally before each pull request |
| Lecture details are only available as the summaries in the request | The code differs from the video | S01 compares the finished program with the video at the [MIL-003] and [MIL-004] Go/No-Go |
| The sync matches issues by title, so a title used twice overwrites an issue | A task disappears from the board | Every task title is unique across all milestones; check before each `--apply` |
| `pandas` does not install on Python 3.13 on a platform | The `pandas` milestones cannot be tested there | `pandas` is an extra, the `csv` part stays testable; reported, not worked around |
| The screenshot is a capture of a real terminal window, which needs a display | It cannot be repeated in CI | Taken once on S01's machine with a one-off script outside the repository and committed as a file |
| The wiki publish workflow needs a secret of the organization | The wiki stays empty | Reported to S01, never worked around; the pages are files in `wiki/` and are not lost |
| A continuous integration (CI) check fails on the pull request of [MIL-006] | The merge is delayed past 2026-11-22 | The failure is fixed on the same branch and the checks run again; after three failed rounds on one cause the work stops and S01 decides (trace: success criterion 14 of [BC-001]) |

## Open Issues

- **Dates:** the start date, milestone lengths and the end date 2026-10-23 are proposed and not given by the Product Owner; confirm or replace them.
- **Product Owner (PO) language:** English, recorded as `en` in `docs/artifact-registry.md` (the request and the other repositories of the course are in English); confirm.
- **Stakeholder levels:** the Power and Interest levels of S02 and S03 in [SA-001] are proposals.
- **Repository:** the request names the organization page `https://git.tirsystem.com/Tirsvad-Udemy-100_days_of_code` (underscores). The repository of `origin` is `Tirsvad-Udemy-100-days-of-code/025-weather`, already created and empty; the description and topics are set there.
- **Working folder:** the session started in `024-snake` (a finished project); the work is done in the `025-weather` clone, which S01 selected in chat.
- **`pandas` and "no runtime dependencies":** the lectures need `pandas`. The plan keeps `[project].dependencies` empty and makes `pandas` an optional extra (also in `dev`), so S03 gets a `csv` part with nothing to install. The alternative is `pandas` as a normal dependency. Confirm.
- **Place of the data file:** `weather_data.csv` is kept next to the code in `src/weather/`, so the default path works from any folder and the layout stays `src/`, `tests/`, `docs/`. Confirm, or ask for a `data/` folder.
- **Names:** the lectures use script variables, not functions. The functions of the plan (`read_rows`, `read_temperatures`, `read_data`, `to_data_dict`, `to_temp_list`, `average_temp`, `average_temp_mean`, `max_temp`, `row_for_day`, `hottest_row`, `day_in_fahrenheit`, `create_scores_frame`, `export_frame`) are proposals that wrap the lectures' expressions; the lectures' variable names are used inside them. Confirm.
- **"Python greater than 3.13":** read as Python 3.13 or newer (`requires-python = ">=3.13"`). Confirm.
- **README template:** since [MIL-006] the README follows `framework/templates/README-template.md`, as `framework/scripts/check-readme.sh` expects, and the opt-in check is enabled. The sections of the Product Owner's earlier template are kept as sections or subsections of it, with their text unchanged; [MIL-001] describes the earlier layout as it was when that milestone was accepted.
- **Screenshot:** the program is a command-line program, so the screenshot is of a terminal window running `python -m weather`, not of a graphical window. Confirm.
- **No user story or use case:** the tasks are written as build and check steps, so they are plain technical tasks.
- **Governance and traceability matrix:** `GOV` does not exist yet. The Traceability Matrix `TM-001` exists since [MIL-006] and has a row for every document and for the code reviews RC-009 to RC-013; the Project Plan is reviewed against `QC-PP-001` in a review record of [MIL-006]. The Domain Dictionary [DICT-001] was added on 2026-10-13 so that criterion 5 of `QC-LANG-001` can be checked.
- **Diagram check:** the Gantt chart above is checked with the PlantUML server named in the artifact registry (`framework/scripts/render-diagrams.sh`).
- **Published wiki:** the wiki is checked on the git host after the merge, because the host copies it only then.
- **Sync:** `sync-project.sh --apply` is run with `GITEA_TOKEN` from the personal `.env` after the plan is accepted; the sync matches issues by title.
- **Framework baseline (closed in [MIL-006]):** [MIL-006] adds the framework release, the wiki pages Getting-Started and Project-Documents in English, Danish and Malay, the licence URLs and the traceability matrix. The domain of every document is now `education`. The Business Case, Stakeholder Analysis, Project Plan, dictionary and the five milestones were reviewed again against the current checklists (RC-014 to RC-024, autonomous, not independent); the source code is not reviewed again, and RC-009 to RC-013 stay its reviews. The pages of the wiki are in `docs/wiki/`; the Danish and Malay pages are named `Home-da` and `Home-ms`, as `framework/process/wiki.md` requires, while [MIL-005], [BC-001] criterion 12 and [SA-001] name them `Home.da` and `Home.ms`, as they were accepted. The older wiki pages `Home.da` and `Home.ms` stay on the git host; this project does not delete them. The wiki text of the earlier pages that said they are generated from the README was removed, because the pages are written by hand.

---

[BC-001]: ./business-case.md
[SA-001]: ./stakeholder-analysis.md
[DICT-001]: ./dictionary.md
[MIL-001]: ./milestones/mil-001-project-foundation.md
[MIL-002]: ./milestones/mil-002-read-with-csv.md
[MIL-003]: ./milestones/mil-003-pandas-analysis.md
[MIL-004]: ./milestones/mil-004-create-and-export.md
[MIL-005]: ./milestones/mil-005-screenshot-wiki-and-finish.md
[165e91a]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/025-weather/commit/165e91a0183c6351fbfdad53b050bb2918275e6d
[milestone-119]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/025-weather/milestone/119
[milestone-120]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/025-weather/milestone/120
[milestone-121]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/025-weather/milestone/121
[milestone-122]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/025-weather/milestone/122
[milestone-123]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/025-weather/milestone/123
[MIL-006]: ./milestones/mil-006-framework-baseline.md
[milestone-536]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/025-weather/milestone/536
[3786b5e]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/025-weather/commit/3786b5e505c578cf7e7683004bee900f1ea2dd18
