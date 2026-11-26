# Power BI measures (DAX)

Load project_portfolio.csv as table Portfolio (sample data, fictional). Add these measures:

```
Total Budget = SUM(Portfolio[Budget_INR])
Total Actual = SUM(Portfolio[Actual_INR])
Variance % = DIVIDE([Total Actual] - [Total Budget], [Total Budget])
Completion % = DIVIDE(SUM(Portfolio[Done_Tasks]), SUM(Portfolio[Planned_Tasks]))
RAG =
SWITCH(TRUE(),
  [Variance %] > 0.10 || [Completion %] < 0.6, "Red",
  [Variance %] > 0.05 || [Completion %] < 0.8, "Amber",
  "Green")
```

Suggested page: KPI cards (Budget, Actual, Variance %, Completion %), bar chart of Variance % by Program, line chart of Actual by Month, and a Program table with RAG conditional formatting.
