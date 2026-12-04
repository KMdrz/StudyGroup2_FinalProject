# Debugging Example: Rejecting an Invalid Percentage Rate

## Purpose

This is a reproducible, controlled validation example based on the existing automated test `test_rate_above_100_fails` in `tests/test_validation.py`. It demonstrates how the project detects an invalid percentage; it is not a claim that this exact defect appeared in the original PSA workbook.

## Scenario

The validation function requires every configured rate field to fall within the inclusive range 0–100. A test data frame is deliberately modified so one regional rate equals 101.

```python
df.loc[1, "rate"] = 101
validate_table(
    df,
    required_columns=["region", "rate", "population"],
    rate_columns=["rate"],
    table_name="sample",
)
```

## Expected behavior

The function raises a `ValueError` with a message indicating that the rate contains values outside 0–100. The automated test uses `pytest.raises(...)` to confirm that the invalid value is rejected.

## Why this matters

Without this check, an invalid percentage could flow into ranking, correlation, or visualization steps and distort interpretation. The validation check fails early and makes the problem explicit rather than silently accepting it.

## Verification

The relevant automated test is `tests/test_validation.py::test_rate_above_100_fails`. It passed in the recorded full test run (`results/verification/test_results.txt`).
