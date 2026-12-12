# Step-Assignments

A set of Java programs that apply searching and sorting techniques to account, audit, client-risk, trade, portfolio, and risk-threshold data.

| File | What it does | Main concept |
|---|---|---|
| `StepPracticeProblems/src/AccountID.java` | Searches account IDs linearly and by binary search, reporting matches, counts, comparisons, and complexity. | Linear and binary search; arrays; sorting |
| `StepPracticeProblems/src/AuditCompliance.java` | Sorts transaction records by fee, reports high-fee outliers, and selects a sorting path based on input size. | Bubble sort; insertion sort; `ArrayList`; object records |
| `StepPracticeProblems/src/ClientRisk.java` | Sorts clients by risk score and balance, then displays the top risk-ranked clients. | Bubble sort; insertion sort; arrays; ranking |
| `StepPracticeProblems/src/HistoricalTrade.java` | Sorts trade volumes with merge sort and quicksort, merges two sorted sessions, and totals volume. | Divide-and-conquer sorting; merging arrays |
| `StepPracticeProblems/src/Portfolio.java` | Sorts assets by return and volatility using merge sort and a quicksort/insertion-sort hybrid. | Merge sort; quicksort; median-of-three pivot; insertion sort |
| `StepPracticeProblems/src/RiskThreshold.java` | Searches risk values and reports the threshold’s insertion point, floor, and ceiling. | Linear and binary search; arrays |

## Compile and run

From the repository root with a JDK installed:

```sh
mkdir -p /tmp/step-assignment-classes
javac -d /tmp/step-assignment-classes StepPracticeProblems/src/RiskThreshold.java
printf '5\n10 20 30 40 50\n30\n' | java -cp /tmp/step-assignment-classes RiskThreshold
```
