
<div align="center">

<sub>PAULA FLORENTINO · SELECTED WORK / 01</sub>

# GreenAxis Energy

### Business Operations & Workflow Management System

*Less scattered information. More clarity, accountability, and control.*

![Google Sheets](https://img.shields.io/badge/Google_Sheets-DCE8D8?style=for-the-badge&logo=googlesheets&logoColor=43594B)
![Apps Script](https://img.shields.io/badge/Apps_Script-DCE5ED?style=for-the-badge&logo=googleappsscript&logoColor=49576B)
![Operations](https://img.shields.io/badge/Business_Operations-E9E4D8?style=for-the-badge&logoColor=49576B)

[![Explore workspace](https://img.shields.io/badge/EXPLORE_THE_WORKSPACE-49576B?style=for-the-badge&logo=googlesheets&logoColor=white)](https://docs.google.com/spreadsheets/d/1SYCM_exF-We3dLR6ql4Oky4aXHipGcwaAVn_unMTmWU/edit?usp=sharing)

<sub>Independent portfolio project · Simulated business environment</sub>

</div>

---

![Overview](https://img.shields.io/badge/01-THE_OVERVIEW-DCE8D8?style=for-the-badge&labelColor=49576B)

## Operations, without the unnecessary complexity.

GreenAxis Energy is a fictional renewable energy business used to demonstrate how a centralized operations system can improve visibility across multiple departments.

The workspace brings together task management, team accountability, milestone tracking, and executive reporting using Google Sheets and Google Apps Script.

<div align="center">

<table>
<tr>
<td align="center" width="25%">

### 48
Task Records

</td>
<td align="center" width="25%">

### 04
Business Divisions

</td>
<td align="center" width="25%">

### 05
Team Members

</td>
<td align="center" width="25%">

### 06
Workspace Modules

</td>
</tr>
</table>

<sub>Figures represent simulated project data, not client results.</sub>

</div>

---

![Problem](https://img.shields.io/badge/02-THE_BUSINESS_PROBLEM-DCE5ED?style=for-the-badge&labelColor=49576B)

## The challenge behind the build

When operational information is scattered across multiple spreadsheets and conversations, teams can struggle with:

- Unclear task ownership and accountability
- Missed deadlines and unresolved blockers
- Limited visibility into departmental progress
- Repetitive manual reporting
- Inconsistent data entry and record management

The objective was to design a centralized, maintainable workspace that addresses these challenges without requiring an expensive project management platform.

---

![Workspace](https://img.shields.io/badge/03-INSIDE_THE_WORKSPACE-DCE8D8?style=for-the-badge&labelColor=49576B)

## A closer look at the system

### 01 / Operations Dashboard

![Executive Reporting](https://img.shields.io/badge/Executive_Reporting-DCE5ED?style=flat-square)
![KPI Monitoring](https://img.shields.io/badge/KPI_Monitoring-DCE8D8?style=flat-square)

A centralized management view displaying total tasks, completion rates, overdue items, blocked tasks, departmental progress, and team workload.

<img src="screenshots/greenaxis-operations-dashboard.png" width="100%" alt="GreenAxis Operations Dashboard">

---

### 02 / Open Items

![Task Management](https://img.shields.io/badge/Task_Management-DCE8D8?style=flat-square)
![Deadline Tracking](https://img.shields.io/badge/Deadline_Tracking-E9E4D8?style=flat-square)

An active task register with structured ownership, priority levels, start dates, deadlines, status updates, dependency references, and operational blockers.

<img src="screenshots/greenaxis-open-items.png" width="100%" alt="GreenAxis Open Items">

---

### 03 / Closed Items

![Record Management](https://img.shields.io/badge/Record_Management-DCE5ED?style=flat-square)
![Historical Tracking](https://img.shields.io/badge/Historical_Tracking-DCE8D8?style=flat-square)

A dedicated register for completed tasks, preserving historical records, completion dates, and ownership information.

<img src="screenshots/greenaxis-closed-items.png" width="100%" alt="GreenAxis Closed Items">

---

### 04 / Team Accountability

![Team Management](https://img.shields.io/badge/Team_Management-E9E4D8?style=flat-square)
![Workload Analysis](https://img.shields.io/badge/Workload_Analysis-DCE5ED?style=flat-square)

A per-assignee breakdown of assigned tasks, completed work, open responsibilities, overdue items, blockers, and completion rates.

<img src="screenshots/greenaxis-accountability.png" width="100%" alt="GreenAxis Accountability">

---

### 05 / Major Deliverable Tracker

![Project Coordination](https://img.shields.io/badge/Project_Coordination-DCE8D8?style=flat-square)
![Milestone Tracking](https://img.shields.io/badge/Milestone_Tracking-E9E4D8?style=flat-square)

A division-level progress tracker covering Solar, Wind, Permitting, and Finance, with completion percentages and milestone health indicators.

<img src="screenshots/greenaxis-major-deliverables.png" width="100%" alt="GreenAxis Major Deliverable Tracker">

---

### 06 / Data Dictionary

![Documentation](https://img.shields.io/badge/Documentation-DCE5ED?style=flat-square)
![Data Governance](https://img.shields.io/badge/Data_Governance-DCE8D8?style=flat-square)

Standardized field definitions and business rules designed to support consistent data entry, onboarding, and long-term system maintenance.

<img src="screenshots/greenaxis-data-dictionary.png" width="100%" alt="GreenAxis Data Dictionary">

---

![Workflow](https://img.shields.io/badge/04-THE_OPERATIONAL_WORKFLOW-DCE5ED?style=for-the-badge&labelColor=49576B)

## How the system is organized

```mermaid
flowchart TD
    A[Task Creation] --> B[Assign Ownership and Priority]
    B --> C[Open Items]
    C --> D{Task Completed?}
    D -->|No| E[Monitor Progress and Blockers]
    E --> C
    D -->|Yes| F[Closed Items]
    C --> G[Operations Dashboard]
    F --> G
    C --> H[Team Accountability]
    F --> H
    C --> I[Major Deliverable Tracker]
    F --> I
    J[Data Dictionary] -. Business Rules .-> C

    style A fill:#DCE8D8,color:#43594B
    style C fill:#DCE5ED,color:#49576B
    style F fill:#DCE8D8,color:#43594B
    style G fill:#E9E4D8,color:#49576B
    style H fill:#E9E4D8,color:#49576B
    style I fill:#E9E4D8,color:#49576B
```

The diagram represents the intended operational workflow and reporting structure.

---

![Features](https://img.shields.io/badge/05-SYSTEM_CAPABILITIES-DCE8D8?style=for-the-badge&labelColor=49576B)

## Features at a glance

| Capability | Description |
|---|---|
| Task management | Structured task records and ownership |
| Priority management | Critical, High, Medium, and Low classifications |
| Status tracking | Not Started, In Progress, Blocked, and Completed |
| Deadline monitoring | Overdue task identification |
| Dependency tracking | Reference-based task dependencies |
| Team accountability | Individual workload and completion reporting |
| Executive reporting | Centralized KPIs and visual summaries |
| Milestone tracking | Departmental progress and health indicators |
| Data standardization | Documented field definitions and business rules |
| Workflow automation | Apps Script integration, pending validation |

---

![Tools](https://img.shields.io/badge/06-BEHIND_THE_BUILD-DCE5ED?style=for-the-badge&labelColor=49576B)

## Tools and skills applied

<table>
<tr>
<td width="50%" valign="top">

### Technical

- Google Sheets
- Google Apps Script
- Spreadsheet formulas
- Conditional formatting
- Data validation
- Dashboard visualization
- Structured data management

</td>
<td width="50%" valign="top">

### Business & Operations

- Business process design
- Project coordination
- Operational reporting
- Task and priority management
- Team accountability
- Process documentation
- Workflow improvement

</td>
</tr>
</table>

---

![Notes](https://img.shields.io/badge/07-PROJECT_NOTES-DCE8D8?style=for-the-badge&labelColor=49576B)

## Scope and limitations

GreenAxis Energy is an independent demonstration project built using simulated business records.

- Task dependencies are reference-based and are not automatically enforced.
- Dashboard figures reflect illustrative data rather than actual business performance.
- Automation behavior requires further validation before production deployment.
- The workspace can be adapted to different industries and operational requirements.

---

<div align="center">

## Explore the workspace

*Good systems make good work easier.*

[![Open workspace](https://img.shields.io/badge/OPEN_GOOGLE_SHEETS_WORKSPACE-49576B?style=for-the-badge&logo=googlesheets&logoColor=white)](https://docs.google.com/spreadsheets/d/1SYCM_exF-We3dLR6ql4Oky4aXHipGcwaAVn_unMTmWU/edit?usp=sharing)

---

**Designed and developed by Paula Florentino**

Business Operations & Systems Specialist

[![GitHub](https://img.shields.io/badge/Portfolio-DCE8D8?style=for-the-badge&logo=github&logoColor=43594B)](https://github.com/paulatraehnikki)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-DCE5ED?style=for-the-badge&logo=linkedin&logoColor=49576B)](https://linkedin.com/in/paulaflorentino)
[![Email](https://img.shields.io/badge/Email-E9E4D8?style=for-the-badge&logo=gmail&logoColor=49576B)](mailto:traehflorentino@gmail.com)

<sub>Built with purpose. Organized with intention.</sub>

</div>
