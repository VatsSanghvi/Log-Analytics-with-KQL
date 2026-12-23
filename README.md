# 🛡️ Log Analytics with KQL

A collection of **KQL (Kusto Query Language)** queries for cybersecurity threat detection and analysis, built on a real-world-style network intrusion dataset. This project demonstrates practical SOC (Security Operations Center) skills using Azure Data Explorer.

---

## 📋 Table of Contents

- [About the Dataset](#about-the-dataset)
- [Project Goals](#project-goals)
- [How to Run These Queries](#how-to-run-these-queries)
- [Query Index](#query-index)
- [Key Findings](#key-findings)
- [Technologies Used](#technologies-used)

---

## 📊 About the Dataset

The dataset (`Data/cybersecurity_intrusion_data.csv`) contains **9,537 simulated network sessions** with the following fields:

| Column | Type | Description |
|---|---|---|
| `session_id` | string | Unique session identifier |
| `network_packet_size` | int | Size of network packets (bytes) |
| `protocol_type` | string | Network protocol — TCP, UDP, ICMP |
| `login_attempts` | int | Total login attempts in the session |
| `session_duration` | float | Session duration in seconds |
| `encryption_used` | string | Encryption method — AES, DES or None |
| `ip_reputation_score` | float | IP reputation score, 0 to 1 (higher = more suspicious) |
| `failed_logins` | int | Count of failed login attempts |
| `browser_type` | string | Browser used — Chrome, Firefox, Edge, Safari, Unknown |
| `unusual_time_access` | int | Flag: 1 = accessed at unusual hours |
| `attack_detected` | int | Label: 1 = attack detected, 0 = clean |

**Dataset stats:**
- Total sessions: 9,537
- Attack sessions: 4,264 (~44.7%)
- Clean sessions: 5,273 (~55.3%)
- Protocol split: TCP 69% / UDP 25% / ICMP 5%

---

## 🎯 Project Goals

1. Practice writing real KQL queries for security analytics use cases
2. Simulate how a SOC analyst would investigate network intrusion data
3. Demonstrate threat hunting patterns: brute-force detection, protocol anomalies, IP reputation scoring, encryption risk
4. Build reusable query templates for Azure Sentinel / Microsoft Defender scenarios

---

## 🚀 How to Run These Queries

### Step 1 — Get a Free Azure Data Explorer Cluster

1. Go to [dataexplorer.azure.com](https://dataexplorer.azure.com)
2. Sign in with a free Microsoft account
3. Open **My Cluster** and click **Create cluster** (free, no credit card needed)

### Step 2 — Create a Database and Ingest the Data

Run this in the query window to create the table:

```kusto
.create table NetworkSessions (
    session_id: string,
    network_packet_size: int,
    protocol_type: string,
    login_attempts: int,
    session_duration: real,
    encryption_used: string,
    ip_reputation_score: real,
    failed_logins: int,
    browser_type: string,
    unusual_time_access: int,
    attack_detected: int
)
```

Then ingest the CSV:

```kusto
.ingest into table NetworkSessions
  'https://raw.githubusercontent.com/VatsSanghvi/Log-Analytics-with-KQL/main/Data/cybersecurity_intrusion_data.csv'
  with (format='csv', ignoreFirstRecord=true)
```

### Step 3 — Run the Queries

Copy any `.kql` file from the `Queries/` folder into your query window and run it.

---

## 📁 Query Index

| File | Use Case | Key KQL Operators |
|---|---|---|
| `01_basic_exploration.kql` | Dataset overview and profiling | `count`, `summarize`, `extend` |
| `02_attack_detection.kql` | Core attack filtering and breakdown | `where`, `project`, `order by` |
| `03_protocol_analysis.kql` | Risk analysis by protocol type | `summarize`, `render piechart` |
| `04_brute_force_detection.kql` | Brute-force and credential stuffing | `where`, `let`, `toscalar()` |
| `05_encryption_risk.kql` | Weak encryption (DES) risk flagging | `case()`, `summarize`, `extend` |
| `06_time_based_anomalies.kql` | Off-hours access anomalies | `iff()`, `summarize`, `render barchart` |
| `07_ip_reputation_scoring.kql` | IP reputation bucketing and alerting | `case()`, `iff()`, `summarize` |

---

## 🔍 Key Findings

| Signal | Attack rate | Without the signal |
|---|---|---|
| 3 or more failed logins | **100%** (1,584 of 1,584) | 34% |
| 7 or more login attempts | **100%** (1,041 of 1,041) | 38% |
| IP reputation score of 0.6 or higher | **100%** (793 of 793) | 40% |
| "Unknown" browser | **73%** (367 of 502) | 43% |

- The first three signals together catch **71% of all attacks** (3,042 of 4,264) with no false alarms
- **Encryption, protocol and time of day** barely matter: every group has an attack rate between 41% and 46%
- The data is simulated, so real traffic will not split this cleanly

Check the 71% yourself:

```kusto
NetworkSessions
| where failed_logins >= 3 or login_attempts >= 7 or ip_reputation_score >= 0.6
| summarize Flagged = count(), Attacks = countif(attack_detected == 1)
```

---

## 🛠️ Technologies Used

- **Kusto Query Language (KQL)** — Microsoft's query language for Azure Data Explorer, Azure Sentinel, and Microsoft Defender
- **Azure Data Explorer (ADX)** — Free cluster for running and testing queries
- **Dataset** — Simulated cybersecurity intrusion data (CSV format)

---

## 📬 Connect

If you found this helpful or have suggestions, feel free to open an issue or connect on [LinkedIn](https://www.linkedin.com/in/vats-sanghvi).
