# Data

The raw dataset is **not stored in this repository**. The file is about 127 MB, which exceeds GitHub's 100 MB per-file limit, and it is freely available from its original source.

## Dataset

**Individual Household Electric Power Consumption**, UCI Machine Learning Repository

- Creators: Georges Hebrail and Alice Berard (EDF R&D, France)
- DOI: https://doi.org/10.24432/C58K54
- Page: https://archive.ics.uci.edu/dataset/235/individual+household+electric+power+consumption
- License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may reuse the data if you credit the creators.

It contains minute-level measurements from one house in Sceaux, France, from December 2006 to November 2010:

- 2,075,259 rows and 9 columns;
- `;` as separator;
- `?` for missing values.

## How to get it

1. Open the dataset page linked above and click **Download**.
2. Unzip the archive. It contains `household_power_consumption.txt`.
3. Place the file here:

```
electricity-consumption-analysis/
└── data/
    ├── README.md
    └── household_power_consumption.txt   <- put the file here
```

The notebook reads it with:

```python
pd.read_csv("../data/household_power_consumption.txt", sep=";", na_values=["?"], low_memory=False)
```

The repository `.gitignore` excludes everything in `data/` except this README, so the dataset cannot be committed by mistake.

## Citation

> Hebrail, G. & Berard, A. (2006). *Individual Household Electric Power Consumption* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C58K54
