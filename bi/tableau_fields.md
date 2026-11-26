# Tableau calculated fields

Connect project_portfolio.csv (sample data, fictional).

```
Variance % : (SUM([Actual_INR]) - SUM([Budget_INR])) / SUM([Budget_INR])
Completion % : SUM([Done_Tasks]) / SUM([Planned_Tasks])
RAG : IF [Variance %] > 0.10 OR [Completion %] < 0.6 THEN "Red"
      ELSEIF [Variance %] > 0.05 OR [Completion %] < 0.8 THEN "Amber"
      ELSE "Green" END
```

Sheets: Budget vs Actual by Program (bars), Monthly trend (line), Risk heatmap (Program x Month, colour = Open_Risks). Combine into one dashboard with a Month filter.
