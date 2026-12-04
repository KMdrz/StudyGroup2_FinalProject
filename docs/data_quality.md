# Data Quality and Integration Checks

## Checks implemented in code

The workflow applies checks at acquisition, validation, cleaning, integration, and analysis stages.

### Acquisition

- Confirms that the workbook exists.
- Reads worksheets named `Table 2` and `Table 4`.
- Checks minimum worksheet column counts before extracting records.
- Extracts the national row and regional rows from the workbook's known layout.
- Checks the extracted row width against the expected column list.

### Validation

- Confirms required columns are present.
- Rejects empty tables.
- Rejects missing or blank region names.
- Rejects duplicate regional records.
- Confirms percentage-rate fields are numeric and between 0 and 100.
- Confirms required numeric columns contain numeric, non-missing values.

### Cleaning

- Preserves the original DataFrame by working on a deep copy.
- Normalizes region labels by collapsing whitespace and trimming.
- Converts measurement columns to numeric values.
- Rejects non-numeric text rather than silently coercing it to missing data.
- Rejects duplicate region keys after normalization.
- Recalculates the national-row flag from the region label.

### Integration

- Creates a standardized region key for each worksheet.
- Requires unique keys in each source table.
- Performs an outer merge with one-to-one validation.
- Checks that every record matches in both tables.
- Checks that integration does not add or lose rows.
- Recalculates the national indicator and checks duplicate region labels.

## Observed record counts

The executed pipeline produced:

| Dataset | Records |
|---|---:|
| Table 2 extracted/cleaned | 19 |
| Table 4 extracted/cleaned | 19 |
| Integrated dataset | 19 |
| Regional records used in regional analyses | 18 |
| National aggregate | 1 |

## Integration design

The two tables are joined by a normalized region-name key. The original region label remains in the output for interpretation. The `region_key` exists for matching only. The integration is valid only when each source has one record per region and every region appears in both tables.

## Reproduction notes

The included tests exercise valid data, missing data, duplicate regions, invalid numeric values, unmatched join keys, and visualization outputs. The most recent test run recorded in this package is documented in `results/verification/test_results.txt`.
