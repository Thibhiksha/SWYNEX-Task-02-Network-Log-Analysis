# SWYNEX SECURITY ANALYST INTERNSHIP
## Task 02 – Network Log Analysis

### 1. Objective

The objective of this task is to analyze the supplied synthetic network log data, group sample alerts by asset, review alert decisions and identify potential false-positive candidates for further investigation.

### 2. Tools and Technologies Used

- Microsoft Excel
- CSV (Comma-Separated Values) files
- Excel sorting and filtering
- Spreadsheet-based data analysis and validation

### 3. Input Files

The following files were used:

1. `practice-data.csv` – Original synthetic network log dataset containing 24 records.
2. `data-dictionary.csv` – Descriptions of the dataset fields and their meanings.
3. `validation-template.csv` – Template used to record validation test cases.

The dataset contains six fields:

- event_id
- asset
- service
- severity
- event_type
- decision

### 4. Setup and Reproduction Requirements

**Software required:** Microsoft Excel or a compatible spreadsheet application.

**Input:** The supplied synthetic CSV files.

**Output:**
- `Network_Log_Analysis.xlsx`
- `validation-results.xlsx`

No external systems, credentials, production environments or paid tools are required.

### 5. Analysis Methodology

The following steps were performed:

1. Opened the supplied `practice-data.csv` file in Microsoft Excel.
2. Reviewed `data-dictionary.csv` to understand the six data fields.
3. Preserved the original input and used a working copy for analysis.
4. Sorted and filtered the records by asset, severity, event type and decision.
5. Grouped the 24 events according to their assets.
6. Prepared an asset-wise summary showing total alerts, allow, deny, review and high-severity counts.
7. Reviewed potentially inconsistent alerts and identified candidates requiring further investigation.
8. Recorded the results in `Network_Log_Analysis.xlsx`.

### 6. Asset-wise Analysis Summary

A total of 24 events were analyzed.

| Asset | Total Alerts | Allow | Deny | Review | High Severity |
|---|---:|---:|---:|---:|---:|
| LAB-01 | 8 | 1 | 2 | 5 | 3 |
| LAB-02 | 10 | 5 | 1 | 4 | 4 |
| LAB-03 | 6 | 1 | 2 | 3 | 3 |
| **Total** | **24** | **7** | **5** | **12** | **10** |

### 7. Potential False-Positive Investigation

The following events were selected as potential false-positive candidates or alerts requiring further investigation:

**EVENT-0001 and EVENT-0024**
- Event type: `access_denied`
- Decision: `allow`
- Observation: The event type and decision appear inconsistent and require investigation.

**EVENT-0004 and EVENT-0022**
- Severity: `high`
- Decision: `allow`
- Observation: High-severity events with an allow decision were selected for additional review.

These events are not confirmed false positives. Additional network activity, event context and security policy information would be required to establish whether they are genuine false positives.

### 8. Validation and Testing

Three validation cases were prepared and documented in `validation-results.xlsx`.

**T01 – Normal Input Test**
- Expected: 24 records should be processed and grouped by asset.
- Observed: 24 records were present, grouped into LAB-01 (8), LAB-02 (10) and LAB-03 (6).
- Evidence: `01_Asset_Wise_Summary.png`

**T02 – Empty Input Test**
- Expected: The file should contain column headings but no data records.
- Observed: The empty test file contained six column headings and zero data records.
- Evidence: `02_Empty_Input_Test.png`

**T03 – Constraint Violation Test**
- Expected: An invalid severity value should be identified for further review.
- Observed: EVENT-0001 contained the invalid severity value `urgent`.
- Evidence: `03_Invalid_Severity_Test.png`

The validation cases were performed manually using Excel. T03 demonstrates identification of an invalid value; it does not represent automated rejection by a validation system.

### 9. Assumptions and Limitations

**Assumptions**
- The supplied dataset is synthetic practice data.
- Valid severity values are `low`, `medium` and `high`.
- The supplied field names and original event identifiers are preserved.
- The analysis is based only on the information available in the supplied dataset.

**Limitations**
- The dataset does not contain sufficient context to conclusively confirm false positives.
- The analysis was performed manually using Microsoft Excel.
- No live network monitoring or automated detection system was implemented.
- The results are limited to the 24 supplied sample events.

### 10. Security and Submission Hygiene

- Only supplied synthetic practice data was used.
- No real student or customer records were accessed.
- No passwords, API keys or confidential credentials were included.
- Original input files and working files were kept separately.
- Analysis results and validation evidence were organized for review.

### 11. Conclusion

The supplied 24 synthetic network events were successfully organized and analyzed by asset, decision and severity.

Three assets were examined, and four potentially inconsistent events were identified for further investigation. Three validation scenarios were prepared and documented with their expected results, observed results and evidence references.

The completed analysis and validation records are provided in the final submission files.

**End of Report**