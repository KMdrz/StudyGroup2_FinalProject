# Data Dictionary

## General conventions

- `region`: Published geographic label. One national record (`Philippines`) and 18 regional records are extracted.
- `is_national`: Boolean indicator set to `True` for the Philippines national aggregate and `False` for regional records.
- `region_key`: Internal standardized join key created by trimming/collapsing whitespace and applying case-folding. It is used for matching the two worksheets and is not a substantive measure.
- Fields ending in `_number_thousands`: estimated number of people, expressed in thousands as represented in the source table.
- Fields ending in `_rate`: percentage rate, on a 0–100 scale.
- `both`: total population of both sexes.
- `male` / `female`: sex-disaggregated values.


## Table 2 fields 

The following measure names occur after the prefix:

| Measure name | Meaning |
|---|---|
| `illiterate_both_number_thousands` | Estimated number (thousands) of illiterate individuals, both sexes |
| `illiterate_both_rate` | Illiterate rate, both sexes (%) |
| `illiterate_male_number_thousands` | Estimated number (thousands) of illiterate males |
| `illiterate_male_rate` | Illiterate rate among males (%) |
| `illiterate_female_number_thousands` | Estimated number (thousands) of illiterate females |
| `illiterate_female_rate` | Illiterate rate among females (%) |
| `low_literate_both_number_thousands` | Estimated number (thousands) of low-literate individuals, both sexes |
| `low_literate_both_rate` | Low-literate rate, both sexes (%) |
| `low_literate_male_number_thousands` | Estimated number (thousands) of low-literate males |
| `low_literate_male_rate` | Low-literate rate among males (%) |
| `low_literate_female_number_thousands` | Estimated number (thousands) of low-literate females |
| `low_literate_female_rate` | Low-literate rate among females (%) |
| `basic_both_number_thousands` | Estimated number (thousands) of basic-literate individuals, both sexes |
| `basic_both_rate` | Basic literacy rate, both sexes (%) |
| `basic_male_number_thousands` | Estimated number (thousands) of basic-literate males |
| `basic_male_rate` | Basic literacy rate among males (%) |
| `basic_female_number_thousands` | Estimated number (thousands) of basic-literate females |
| `basic_female_rate` | Basic literacy rate among females (%) |

## Table 4 fields 

| Measure name | Meaning |
|---|---|
| `basic_both_number_thousands` | Estimated number (thousands) with basic literacy, both sexes |
| `basic_both_rate` | Basic literacy rate, both sexes (%) |
| `basic_male_number_thousands` | Estimated number (thousands) of males with basic literacy |
| `basic_male_rate` | Basic literacy rate among males (%) |
| `basic_female_number_thousands` | Estimated number (thousands) of females with basic literacy |
| `basic_female_rate` | Basic literacy rate among females (%) |
| `functional_both_number_thousands` | Estimated number (thousands) with functional literacy, both sexes |
| `functional_both_rate` | Functional literacy rate, both sexes (%) |
| `functional_male_number_thousands` | Estimated number (thousands) of males with functional literacy |
| `functional_male_rate` | Functional literacy rate among males (%) |
| `functional_female_number_thousands` | Estimated number (thousands) of females with functional literacy |
| `functional_female_rate` | Functional literacy rate among females (%) |

## Analysis output fields

| File | Field | Meaning |
|---|---|---|
| `regional_rankings.csv` | `region` | Region label |
|  | `literacy_rate` | Rate being ranked (%) |
|  | `literacy_type` | Basic Literacy or Functional Literacy |
|  | `rank` | Descending rank within literacy type; ties receive the minimum rank |
| `gender_comparison.csv` | `basic_male_rate`, `basic_female_rate` | Table 4 basic literacy rates by sex (%) |
|  | `functional_male_rate`, `functional_female_rate` | Table 4 functional literacy rates by sex (%) |
|  | `basic_gender_gap` | Male rate minus female rate for basic literacy (percentage points) |
|  | `functional_gender_gap` | Male rate minus female rate for functional literacy (percentage points) |
| `literacy_relationship.csv` | `basic_literacy_rate` | Table 4 basic literacy rate, both sexes (%) |
|  | `functional_literacy_rate` | Table 4 functional literacy rate, both sexes (%) |
| `national_literacy_distribution.csv` | `literacy_category` | Illiterate, Low Literate, or Basic Literate |
|  | `percentage` | National Table 2 percentage for the category (%) |

The integrated CSV retains all source measurement columns, the region key, and the national indicator. The cleaned source CSVs retain source-table column names without the age prefix; the prefix is added during integration.
