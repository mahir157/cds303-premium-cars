# Data

This project uses the **Car Features and MSRP** dataset by CooperUnion on Kaggle. The CSV is not stored in this repo.

## How to get it

1. Go to https://www.kaggle.com/datasets/CooperUnion/cardataset and sign in (a free account works).
2. Click **Download**, then unzip the file. It contains `data.csv`.
3. Rename it to `datacopyy.csv` and put it in the same folder as `FinalReport.ipynb`, because the notebook loads `pd.read_csv("datacopyy.csv")`.

## What's in it

- 11,914 rows and 16 columns. Each row is one car model and trim for one model year (1990 to 2017).
- Columns: Make, Model, Year, Engine Fuel Type, Engine HP, Engine Cylinders, Transmission Type, Driven_Wheels, Number of Doors, Market Category, Vehicle Size, Vehicle Style, highway MPG, city mpg, Popularity, MSRP.
- MSRP is the manufacturer's suggested retail (sticker) price in US dollars. It is not adjusted for inflation.

## Cleaning done in the notebook

- Removed 715 exact duplicate rows.
- Fixed one typo: a 2017 Audi A6 listed at 354 highway MPG was changed to 34.
- Dropped 748 cars from 1990 to 2000 with a placeholder MSRP of exactly 2,000 dollars.
- Turned "UNKNOWN" transmission into a missing value and filled blank Market Category with "None".

After cleaning: 10,451 cars, 48 makes, 820 car models. The target `premium` is 1 if MSRP is 50,000 dollars or more (18.9% of cars), else 0.

## Running it

Open `FinalReport.ipynb` and run **Kernel → Restart Kernel and Run All Cells**. Random seeds are fixed (`random_state=303`), and the package versions used are printed in §10 of the report.
