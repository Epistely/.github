# Epistely · Repository guide v2.0

[简体中文](./GOVERNANCE.zh-CN.md) · [Project register](./README.md)

## 1. Choose a scope and primary category

Create a separate repository when an output needs its own citation, releases or access controls. Keep related material with its parent project. Choose one category based on what readers will use. Add topics for secondary fields.

| ID | Category | Scope | Suggested names |
| --- | --- | --- | --- |
| 01 | Research resources | Curated directories, dataset guides and reusable general templates | `awesome-*`, `template-*` |
| 02 | Research software | Reusable packages and analysis tools | `epistely-*` |
| 03 | AI for research | Original skills, agents and evaluation suites | `epistely-*`, `benchmark-*` |
| 04 | Open research | Analysis code and materials for a specific study | `paper-*` |
| 05 | Reproduction and replication | Original data for reproduction, new data for replication | `repro-*`, `replication-*` |
| 06 | Open education and outreach | Courses, teaching materials and outreach activities | `learn-*`, `outreach-*` |

A skills directory belongs in 01 and original skills in 03. Simulation scripts accompanying a paper belong in 04 and a separately released statistics package in 02. Organisation infrastructure sits outside these categories.

## 2. Name the repository

Use lowercase English words, digits and hyphens. Replace the asterisk with a short, enduring subject. For reproductions, start with a three-digit sequence and include the author and year, as in `repro-001-smith-2024`. For papers, use a topic such as `paper-meta-analysis-overlap`. Put versions in release tags and tiers and status in the register. Keep names already used in citations and special names such as `.github`.

## 3. Assign a maintenance tier

| Tier | When to use it | Review schedule and focus |
| --- | --- | --- |
| S · Flagship | Serves several research communities and has a designated maintainer | Weekly review of feedback, external sources and key user tasks |
| A · Core | Tools, templates or indexes reused across projects | Monthly checks of dependencies, examples and documentation |
| B · Study-specific | A paper, reproduction or course companion | Rerun key steps at submission, publication, correction or data changes |
| C · Exploratory | Prototypes or paused projects | Check limitations and dependencies before reuse |

Tiers describe maintenance effort. Studies usually start at B and prototypes at C. When scope or capacity changes, explain the proposed tier and next review point in a pull request. Review intervals carry no response deadline.

## 4. Record the current status

| Status | When it applies |
| --- | --- |
| Planned | Scope defined. Keep in plans until a public output is available for the register |
| Experimental | Feasibility under investigation and main limitations documented |
| Alpha | Core steps work but interfaces or materials may change substantially |
| Beta | External users can follow instructions and provide feedback |
| Stable | Citable release with documentation and checks of key steps or catalogue links |
| Maintenance | Essential corrections and compatibility fixes only |
| Archived | Maintenance has ended. Preserve the last usable version and any successor link |

Use one current status per project and skip stages that do not apply. Routine reviews end at archival. Record manuscript progress separately (in preparation, under review, published). Reproduction reports should specify target results, tolerances and observed differences.

## 5. Publish and maintain

1. **Before creation**, identify the maintainer, audience, category, tier and access scope. Check licences, ethics requirements and redistribution rights before publication. Provide access instructions or synthetic examples for restricted data. Keep credentials and identifiable participant records out of Git.
2. **At first release**, cover purpose, quick start, expected results, limitations, citation and feedback in the README. Specify permissions separately for code, data and materials. Research projects should document provenance, environment, run order and verification.
3. **For changes**, summarise edits, checks and limitations in a pull request. Check links and sources, run examples or verify key values as appropriate. Update both editions of the register and both profiles where the project appears.
4. **At review and archival**, record the date, scope and follow-up items in an issue, pull request or release. Preserve cited versions and issue corrections separately. Document the last usable release, any successor and outstanding issues before archiving and updating the register.

Use these fields when proposing a listing.

```text
Project name and URL
Purpose and audience
Primary category / tier / status
Maintainer or team / next review point
Access scope and licences
Checks and limitations
```
