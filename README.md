# 🐼 NumPy & Pandas Reference & Practice

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

A concise NumPy and Pandas reference, maintained alongside my practice notebooks.

**Contents:** Repository Files · NumPy · Pandas · Key Differences · Examples · Workflow · Good Practices

---

## 📂 Repository Files

| File | Focus |
|---|---|
| `adv python (Numpy).ipynb` | Arrays, maths, combining and splitting |
| `adv python(Pandas).ipynb` | Series, DataFrames, inspection and cleaning |

## 🔢 NumPy

| Area | Functions |
|---|---|
| 🧱 Creation | `array` `arange` `zeros` `ones` `linspace` |
| 🎲 Random | `rand` `randn` `randint` |
| 📐 Shape | `shape` `reshape` `flatten` `ravel` |
| 📊 Statistics | `mean` `median` `std` `quantile` `argmax` |
| ➗ Maths | `sqrt` `cumsum` broadcasting |
| ✂️ Combine and split | `concatenate` `vstack` `hstack` `split` |

## 🐼 Pandas

| Area | Functions |
|---|---|
| 📥 Loading | `read_csv` `read_excel` |
| 🔍 Inspection | `head` `tail` `info` `describe` `shape` `nunique` |
| 🎯 Selection | `loc` `iloc` boolean filtering |
| 🧹 Cleaning | `isna` `fillna` `dropna` `drop_duplicates` |
| 📈 Analysis | `groupby` `agg` `sort_values` `value_counts` |
| 🔗 Combining | `merge` `concat` |

## ⚖️ Key Differences

| Compare | Difference |
|---|---|
| `copy` vs `view` | `copy` has its own data; `view` shares it |
| `flatten` vs `ravel` | `flatten` returns a copy; `ravel` returns a view when possible |
| `loc` vs `iloc` | `loc` uses labels; `iloc` uses positions |
| `Series` vs `DataFrame` | One-dimensional; two-dimensional |

## 💻 Examples

**NumPy**
```python
import numpy as np

arr = np.arange(6).reshape(2, 3)
print(arr.mean(axis=0))
```

**Pandas**
```python
import pandas as pd

df = pd.DataFrame({"city": ["Bhopal", "Indore", "Bhopal"],
                   "sales": [100, 150, 200]})
print(df.groupby("city")["sales"].sum())
```

## ⚡ Data Analysis Workflow

`Load` → `Inspect` → `Clean` → `Analyze` → `Visualize`

## ✅ Good Practices

- Check `info()` and missing values first
- Keep the raw data unchanged
- Use clear variable names
- Prefer vectorized operations over loops

---

**Author:** Mohammad Umar Khan 🚀
