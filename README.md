# PM Tools Workflow Kit

Ready-to-import setup files and reporting definitions for the project and BI tools used in business operations and program management: **Jira, Asana, Trello, Notion, Power BI, Tableau**.

All data is fictional sample data.

| Folder | What it holds |
|---|---|
| `jira/` | `jira_import.csv`: 12 issues across 4 epics and 4 sprints (stories, tasks, a bug, story points) for CSV import |
| `asana/` | `asana_import.csv`: 10-task vendor and event plan with sections and due dates |
| `trello/` | `trello_cards.csv`: the same work laid out on a Backlog / To Do / In Progress / Blocked / Done board |
| `notion/` | Project tracker database design with board, table, calendar and "this week" views |
| `bi/` | `project_portfolio.csv` (6 programs x 5 months: budget, actual, tasks, risks) plus Power BI DAX measures and Tableau calculated fields for budget variance, completion % and RAG status |

## How to use
1. Import the CSV into Jira, Asana or Trello (each tool's CSV import).
2. Load `bi/project_portfolio.csv` in Power BI or Tableau and add the measures from `bi/`.
3. Compare the same work in each tool's board, list and dashboard views.

RAG rule: Red if variance above 10% or completion below 60%; Amber if variance above 5% or completion below 80%; otherwise Green.
