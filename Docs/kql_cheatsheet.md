# KQL (Kusto Query Language) Cheatsheet

A personal reference for KQL operators and patterns used in this project. Useful for anyone learning KQL for Azure Data Explorer, Azure Sentinel, or Microsoft Defender.

---

## Core Structure

Every KQL query follows a pipe (`|`) chain:

```kusto
TableName
| operator1 ...
| operator2 ...
| operator3 ...
```

---

## Filtering — `where`

```kusto
// Single condition
| where attack_detected == 1

// AND condition
| where login_attempts >= 4 and failed_logins >= 2

// OR condition
| where protocol_type == "TCP" or protocol_type == "UDP"

// String contains
| where browser_type contains "Chrome"

// Not equal
| where encryption_used != "AES"

// Null check
| where isnotempty(session_id)
```

---

## Selecting Columns — `project`

```kusto
// Keep only specific columns
| project session_id, protocol_type, attack_detected

// Rename a column
| project SessionID = session_id, Protocol = protocol_type

// Drop columns (keep everything else)
| project-away session_id
```

---

## Aggregation — `summarize`

```kusto
// Count all rows
| summarize count()

// Count rows by group
| summarize Total = count() by protocol_type

// Multiple aggregations
| summarize
    Total   = count(),
    Attacks = countif(attack_detected == 1),
    AvgSize = avg(network_packet_size)
    by protocol_type

// Useful aggregate functions:
// count()         — row count
// countif(expr)   — conditional count
// avg(col)        — average
// min(col)        — minimum
// max(col)        — maximum
// sum(col)        — sum
// stdev(col)      — standard deviation
// percentile(col, 95) — 95th percentile
```

---

## Computed Columns — `extend`

```kusto
// Add a new column
| extend AttackRate = round(100.0 * Attacks / Total, 1)

// Conditional column with iff() — like a ternary
| extend Label = iff(attack_detected == 1, "Attack", "Clean")

// Multi-branch conditional with case()
| extend RiskLevel = case(
    ip_reputation_score >= 0.8, "Critical",
    ip_reputation_score >= 0.6, "High",
    ip_reputation_score >= 0.4, "Medium",
    "Low"
  )
```

---

## Sorting — `order by` / `top`

```kusto
// Sort descending (default)
| order by TotalSessions desc

// Sort ascending
| order by ip_reputation_score asc

// Top N rows
| top 10 by failed_logins desc
```

---

## Scalar Values — `toscalar`

```kusto
// Use toscalar to embed a single value in a calculation
let TotalRows = toscalar(NetworkSessions | count);
NetworkSessions
| summarize Count = count() by protocol_type
| extend Pct = round(100.0 * Count / TotalRows, 1)
```

---

## Variables — `let`

```kusto
// Define a reusable subquery or value
let HighRiskSessions =
    NetworkSessions
    | where ip_reputation_score >= 0.6
    | where failed_logins >= 2;

HighRiskSessions
| summarize count() by attack_detected
```

---

## Rendering Charts

```kusto
// Bar chart
| render barchart
    with (title = "My Chart Title", xcolumn = ColA, ycolumns = ColB)

// Pie chart
| render piechart
    with (title = "My Pie Chart")

// Line / time chart
| render timechart

// Scatter plot
| render scatterchart
```

---

## Binning Numeric Values — `bin()`

```kusto
// Group numeric values into fixed buckets
| extend ScoreBucket = bin(ip_reputation_score, 0.2)
| summarize count() by ScoreBucket
```

---

## String Functions

```kusto
// Uppercase / lowercase
| extend Proto = toupper(protocol_type)

// String contains
| where browser_type contains "fire"

// Starts with
| where session_id startswith "SID_0001"

// Split a string
| extend Parts = split(session_id, "_")
```

---

## Useful Patterns

### Attack rate calculation
```kusto
| summarize Total = count(), Attacks = countif(attack_detected == 1) by SomeColumn
| extend AttackRate = round(100.0 * Attacks / Total, 1)
```

### Precision / recall of a detection rule
```kusto
let Rule = TableName | where <your rule conditions>;
let TP = toscalar(Rule | where attack_detected == 1 | count);
let FP = toscalar(Rule | where attack_detected == 0 | count);
let AllAttacks = toscalar(TableName | where attack_detected == 1 | count);
print Precision = round(100.0 * TP / (TP + FP), 1),
      Recall    = round(100.0 * TP / AllAttacks, 1)
```

### Multi-signal composite risk score
```kusto
| extend Score_A = iff(conditionA, 40, 0)
| extend Score_B = iff(conditionB, 25, 0)
| extend TotalScore = Score_A + Score_B
| extend RiskTier = case(TotalScore >= 60, "Critical", TotalScore >= 40, "High", "Low")
```

---

## Table Management (ADX Admin Commands)

```kusto
// Create a table
.create table TableName (col1: string, col2: int, col3: real)

// Ingest from CSV
.ingest into table TableName 'https://...' with (format='csv', ignoreFirstRecord=true)

// Show table schema
.show table TableName schema

// Show table row count
TableName | count
```

---

## Resources

- [KQL Official Docs](https://learn.microsoft.com/en-us/azure/data-explorer/kusto/query/)
- [Azure Data Explorer Free Cluster](https://dataexplorer.azure.com)
- [KQL Quick Reference](https://learn.microsoft.com/en-us/azure/data-explorer/kql-quick-reference)
- [Microsoft Sentinel KQL for Security](https://learn.microsoft.com/en-us/azure/sentinel/kusto-overview)
