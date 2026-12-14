# Project 1 - Mini ETL Pipiline on Real-World Dataset with Pandas

- **Project Title:** ETL Pipeline for Pakistan Used Cars
- **Student Name:** Habil Aris
- **SMIT ID:** MDCE-936367
- **Dataset Title:** Pakistan Used Cars
- **Source:** [opendata.com.pk](https://opendata.com.pk) and [kaggle](https://kaggle.com) (This specific data was listed on both sites.)
- **Source Link:** [Pakistan Used Cars - Kaggle](https://www.kaggle.com/datasets/karimali/used-cars-data-pakistan/data "Click here to see the dataset source")

---

## Extraction

```
df = pd.read_csv("./dataset/OLX_Car_Data_CSV.csv", nrows=2000)
# use 2nd parameter to control row numbers.
# First parameter is for the path of the file
```

```
df.shape
# Output = (24973, 9)
# Means it has 24973 rows and 9 columns.
```

_<b>Note:</b> I can use `pd.read_csv("file.csv", nrows=1500)` but I want want to experiment and play with this data a bit._

```
df.head(2)
# Shows the top two rows
```

```
df.iloc[[0]]
# iloc is used for seeing an individual particular row, I saw it from google.
```

```
df.head(2)
# Shows the top two rows
```

```
df.tail(6)
# Shows the bottom 6 rows
```

```
df.info()
# It prints Column Fields, Non-Null Values Count, and Datatype
Note: Pandas will  automatically promote integer field to float64 if the field contains NaN/empty cells .
```

```
df["Model"].value_counts()
# Counts frequency of a value in a field(column).
# Or how many times the value appeared.
# Use `df["Model"].value_counts().to_string()` to see all values without truncation.
# Use the parameter `.value_counts(dropna=False)` to also have NaN category.
```

_The data is about used cars listed on OLX._

### Important Columns:

1. Brand: Company of the car
2. Condition: Rating of the car is functionally and physically
3. Fuel: What type of fuel it supports (i.e. Diesel, petrol or electric)
4. KMs Driven: How much has the car has driven.
5. Model: Describes the name of the car decided by the company.
6. Price: Describes the price of the car.
7. Registered City: Where the car is registered from.

- These are the most important factors regarding the car which can also influence the price of the car.

---

## Transform

### Step 1: Dropping the empty rows:

- Many of these rows only have price fields, but other fields are empty, so I am dropping them because you can't predict anything on price alone.
- I am dropping based on Model and Brand.

```
# Drops a row ONLY if ALL listed columns are NaN
df_clean = df.dropna(subset=["Brand", "Model"], how="all")
# I am dropping the rows which doesnt have the following fields in these rows
# Because that data is almost useless

df_clean.shape
# We are remained with 22836, which means 24971-22836 = 2135 rows are dropped.
```

### Step 2: Dropping the duplicated rows:

```
df_clean.duplicated().sum()
# Shows all the sum of duplicate values.

df_clean[df_clean.duplicated()]
# Shows all the rows with duplicate values in table form except the first occurence.

df_clean = df_clean.drop_duplicates()
# This will drop all duplicates which match the rows with all columns
```

### Step 3: Dropping the rows when values that doesnt makes sense:

```
df_clean = df_clean[df_clean["Price"] >= 20000]
# Dropping fields where price is less than 20000 pkr because that price is probably wrong.
# This will also remove negative values in price.
```

### Step 4: Rename columns to clear, simple names:

- Renaming "Installement/Leasing" to "EMI" because its short and clear.

```
df_clean["Transaction Type"] = df_clean["Transaction Type"].replace({
    "Installment/Leasing": "EMI"
})
```
