Module 4 – Data Set Repair

This assignment focuses on identifying and fixing data quality issues across two datasets from previous work: Government US Counties COVID and Commercial Yelp Reviews.


Dataset 1: Government US Counties COVID

Issues Identified
1. Missing values in `Fips` column (75 missing entries)
2. Non-standard date format (`DD-MM-YYYY` instead of ISO)

Mitigation Steps
Replaced missing FIPS values with Unknown.
Converted all dates to ISO 8601 (`YYYY-MM-DD`) format for consistency.

Results
| Issue | Before | After |
|--------|---------|--------|
| Missing FIPS | 75 nulls | 0 nulls |
| Date format | `21-01-2020` | `2020-01-21` |


Dataset 2: Commercial Yelp Reviews

Issues Identified
1. Messy text formatting — contained `\r\n` and inconsistent spacing.
2. Non-standard date format (`DD-MM-YYYY`).

Mitigation Steps
Cleaned text by removing newline characters and excessive spaces.
Standardized all dates to ISO 8601 (`YYYY-MM-DD`).

Results
| Issue | Before | After |
|--------|---------|--------|
| Text formatting | The weather was perfect...\r\n\r\nOur waitress...|The weather was perfect... Our waitress...|
| Date format | `26-01-2011` | `2011-01-26` |

---

## ✅ Summary of Fixes

| Dataset | Issue Type | Fix Applied | Status |
|----------|-------------|-------------|--------|
| Government US Counties COVID | Missing Data | Filled with `"Unknown"` | ✅ |
| Government US Counties COVID | Date Format | Standardized to ISO | ✅ |
| Commercial Yelp | Text Cleaning | Removed escape sequences and extra spaces | ✅ |
| Commercial Yelp | Date Format | Standardized to ISO | ✅ |

---

## 📁 Files Included
- `Government_us_counties_covid_FIXED.csv`
- `commercial_yelp_FIXED.csv`
- `README.md` (this document)

---

**Author:** [Your Name]  
**Course:** Data Visualization – Module 4  
**Tool Used:** Python (Pandas)
