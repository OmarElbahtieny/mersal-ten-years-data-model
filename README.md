# A decade of records, one source of truth

**Mersal Foundation · Data from 2014–2024 · In progress with the data team**

Ten years of historical files from every department, consolidated into one unified database that can produce any report, in any format, on demand.

| | |
|---|---|
| **Organization** | Mersal Foundation |
| **Data covered** | 2014 – 2024, all departments |
| **Tools** | Excel · Power Query · Power BI |
| **Status** | In progress, with the Mersal data team |

![The unified data model](screenshots/ten-years-model.jpg)

*The unified data model: eleven departmental tables, from medical services and oncology to sponsorships and the guest house, linked through one shared Date table in Power BI.*

## The brief

Mersal Foundation's history lived in separate files: operational logs, medical services, social services, each kept by a different department in its own format. Any question that crossed two departments meant matching files by hand.

The goal is bigger than tidying ten years of files. It is to build one comprehensive database, linking every department, so that any report can be generated in real time and in whatever format leadership needs.

## What links together

Medical services · Medical administration · Follow-up · Oncology · Sponsorships · Guest house · PKU program · Case information · Committee decisions · Social research · Family framework · plus a shared Date table.

Each department keeps its own table, and every table connects through one shared calendar. Once linked, the records can be cross-referenced instantly: a case, a service, a cost and a decision all point to each other.

## The approach

1. **Standardize.** Reorganize every file into standard templates, one per department and service.
2. **Clean.** Remove duplicates and errors, fill in missing data and resolve inconsistencies in Power Query.
3. **Verify.** Review each file against system logs and official approvals before it enters the database.
4. **Link & model.** Connect departments in a Power BI data model, ready for dashboards and recurring reports.

## What it makes possible

- **Reports in real time,** in any format, without rebuilding the data each time.
- **Instant cross-referencing** between departments and years.
- **Operational monitoring** and data-driven insights from ten years of history.

## Six recommendations

1. **Centralize.** One unified database, consistent access for every department, used for reporting and strategy.
2. **Standardize.** Shared entry templates and report formats, with validation at the point of entry.
3. **Govern.** Clear ownership, validation rules and approval workflows, plus a data dictionary of sources and definitions.
4. **Automate.** Recurring reports and role-based dashboards for management, medical teams and operations.
5. **Protect.** Regular audits, backups and version control, with privacy and security applied everywhere.
6. **Invest in people.** Ongoing training and cross-department collaboration to keep data complete and silos down.

## About the data

This repository holds documentation only. No data files, workbooks or Power BI files are included, to protect Mersal Foundation's internal data and its beneficiaries' privacy.

---

Read the full case on the portfolio: **[The Healthcare Data Gazette](https://omarelbahtieny.github.io/case-ten-years.html)**
Omar Essa ElBahtieny · Healthcare Data Analyst · Cairo
