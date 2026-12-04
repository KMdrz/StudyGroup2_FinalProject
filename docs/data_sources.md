# Data Sources and Access Record

## Primary source

- **Publisher:** Philippine Statistics Authority (PSA)
- **Survey:** 2024 Functional Literacy, Education, and Mass Media Survey (FLEMMS)
- **Official statistical tables landing page:** https://psa.gov.ph/statistics/education-mass-media/stat-tables
- **Local workbook:** `data/raw/2024 FLEMMS Statistical Tables.xlsx`
- **Worksheets extracted:** `Table 2` and `Table 4`
- **Source-page checked for this documentation:** 2026-12-04
- **Actual workbook download/receipt date:** 2026-10-02

The PSA's public statistical-tables page provides 2024 FLEMMS statistical-table releases. The project retains the exact workbook supplied with the source project ZIP as its raw-data snapshot. The project does not fetch data automatically from the PSA website.

## How to access the source

1. Open the PSA statistical tables page above.
2. Locate the 2024 FLEMMS statistical-table release corresponding to the workbook used by the group.
3. Download the Excel attachment.
4. Confirm that the workbook has worksheets named `Table 2` and `Table 4`.
5. Save the workbook as `data/raw/2024 FLEMMS Statistical Tables.xlsx`.


## Why these tables were integrated

- **Table 2:** Literacy categories (illiterate, low literate, basic literate), with total and sex-disaggregated counts and rates. The table's population is age 5 years and over.
- **Table 4:** Basic and functional literacy, with total and sex-disaggregated counts and rates. The table's population is age 10–64.

Both tables are published components of the 2024 FLEMMS statistical workbook. The join key is the region name after whitespace normalization and case-folding. Prefixes in the integrated dataset retain the source table and age-population distinction.

## Citation

Philippine Statistics Authority. (2025). *2024 Functional Literacy, Education, and Mass Media Survey: Statistical Tables*. https://psa.gov.ph/statistics/education-mass-media/stat-tables

For definitions and age-group scope, consult the PSA's 2024 FLEMMS technical notes and release documentation linked from the PSA site.
