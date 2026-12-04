# Performance and Execution Environment

## Recorded full-pipeline run

- Command: `python main.py`
- Exit code: `0` (successful)
- Wall-clock runtime: approximately **3.91 seconds**
- Output: 19 Table 2 records, 19 Table 4 records, 19 integrated records, four analysis CSVs, and four PNG figures.
- Environment: Linux x86_64 container, Python 3.13.5.
- Runtime package versions: pandas 2.2.3; NumPy 2.3.5; Matplotlib 3.10.8; openpyxl 3.1.5; pytest 9.0.2; Pillow 12.3.0.

## Recorded automated test run

- Command: `python -m pytest -v`
- Result: **41 passed**
- Runtime: **4.43 seconds**
- Environment: same Linux x86_64 / Python 3.13.5 environment.

## Interpretation

These timings describe the environment used to prepare this submission package. They are not a benchmark for every student laptop. Runtime can vary with CPU, storage, Python version, dependency versions, and background activity. The workload is small: two worksheets with 19 extracted records each, one regional integration, four analytical outputs, and four charts.

## Dependency reproducibility note

The repository's `requirements.txt` pins pandas 2.2.3, NumPy 2.2.2, Matplotlib 3.10.0, openpyxl 3.1.5, pytest 8.3.4, and Pillow 11.1.0. The environment used for the recorded run had newer NumPy, Matplotlib, pytest, and Pillow versions. Re-run the workflow in a clean virtual environment installed from `requirements.txt` if the instructor requires a strict pinned-version reproduction.
