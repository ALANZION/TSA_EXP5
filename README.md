# Ex.No: 05  IMPLEMENTATION OF TIME SERIES ANALYSIS AND DECOMPOSITION
### Date: 5/12/26


### AIM:
To Illustrates how to perform time series analysis and decomposition on the monthly average temperature of a city/country and for airline passengers.

### ALGORITHM:
1. Import the required packages like pandas and numpy
2. Read the data using the pandas
3. Perform the decomposition process for the required data.
4. Plot the data according to need, either seasonal_decomposition or trend plot.
5. Display the overall results.

### PROGRAM:

```
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
from statsmodels.tsa.seasonal import seasonal_decompose

# 1. Read the dataset (comma-separated)
data = pd.read_csv("cardekho.csv")

# Convert year column to datetime format
data['year'] = pd.to_datetime(
    data['year'], format='%Y'
)

# Convert selling_price into numeric format
data['selling_price'] = pd.to_numeric(data['selling_price'])

# Aggregate mean selling price by year to create a valid time series
ts_data = data.groupby('year')['selling_price'].mean().sort_index()

# --------------------------------
# FIRST FIVE ROWS
# --------------------------------

print("FIRST FIVE ROWS (YEARLY AVERAGE SELLING PRICE):")
print(ts_data.head())

# --------------------------------
# PLOTTING THE DATA
# --------------------------------

plt.figure(figsize=(12, 5))
plt.plot(ts_data, marker='o')

plt.title("AVERAGE SELLING PRICE BY MANUFACTURING YEAR")
plt.xlabel("Manufacturing Year")
plt.ylabel("Average Selling Price")
plt.grid(True)
plt.show()

# --------------------------------
# SEASONAL DECOMPOSITION
# --------------------------------

result = seasonal_decompose(
    ts_data,
    model='additive',
    period=3
)

# --------------------------------
# SEASONAL PLOT REPRESENTATION
# --------------------------------

plt.figure(figsize=(12, 5))
plt.plot(result.seasonal)

plt.title("SEASONAL PLOT REPRESENTATION")
plt.xlabel("Manufacturing Year")
plt.ylabel("Seasonality")
plt.grid(True)
plt.show()

# --------------------------------
# TREND PLOT REPRESENTATION
# --------------------------------

plt.figure(figsize=(12, 5))
plt.plot(result.trend)

plt.title("TREND PLOT REPRESENTATION")
plt.xlabel("Manufacturing Year")
plt.ylabel("Trend")
plt.grid(True)
plt.show()

# --------------------------------
# OVERALL REPRESENTATION
# --------------------------------

result.plot()
plt.suptitle("OVERALL TIME SERIES DECOMPOSITION")
plt.tight_layout()
plt.show()
​

```















### OUTPUT:
FIRST FIVE ROWS:

<img width="961" height="565" alt="image" src="https://github.com/user-attachments/assets/17ea9873-c60f-4b5f-92b2-aab771c487f9" />



SEASONAL PLOT REPRESENTATION :
<img width="752" height="335" alt="image" src="https://github.com/user-attachments/assets/031435dd-b8b0-478d-abf8-a7e7068a20b5" />


TREND PLOT REPRESENTATION :
<img width="761" height="362" alt="image" src="https://github.com/user-attachments/assets/66b7593b-dcc1-4150-84f0-dda636296eaf" />


OVERAL REPRESENTATION:

<img width="582" height="447" alt="image" src="https://github.com/user-attachments/assets/dd785224-d14f-4c52-9e87-5375a118a765" />





### RESULT:
Thus we have created the python code for the time series analysis and decomposition.
