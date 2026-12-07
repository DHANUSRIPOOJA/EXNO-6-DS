# EXNO-6-DS-DATA VISUALIZATION USING SEABORN LIBRARY

# Aim:
  To Perform Data Visualization using seaborn python library for the given datas.

# EXPLANATION:
Data visualization is the graphical representation of information and data. By using visual elements like charts, graphs, and maps, data visualization tools provide an accessible way to see and understand trends, outliers, and patterns in data.

# Algorithm:
STEP 1:Include the necessary Library.

STEP 2:Read the given Data.

STEP 3:Apply data visualization techniques to identify the patterns of the data.

STEP 4:Apply the various data visualization tools wherever necessary.

STEP 5:Include Necessary parameters in each functions.

# Coding and Output:
# Cell 1 – Import Libraries and Dataset
```
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt

df = sns.load_dataset('tips')

print("Dataset:")
display(df.head())
```
# OUTPUT

<img width="622" height="272" alt="image" src="https://github.com/user-attachments/assets/b1617e18-1e6a-4a44-ab60-121b7a1bf7d2" />

# Cell 2 – Seaborn Visualizations

```
plt.figure(figsize=(12, 8))

plt.subplot(2, 3, 1)
sns.lineplot(data=df, x='day', y='total_bill')
plt.title("Line Plot")

plt.subplot(2, 3, 2)
sns.barplot(data=df, x='day', y='total_bill')
plt.title("Bar Plot")

plt.subplot(2, 3, 3)
sns.scatterplot(data=df, x='total_bill', y='tip', hue='sex')
plt.title("Scatter Plot")

plt.subplot(2, 3, 4)
sns.histplot(data=df, x='total_bill', kde=True)
plt.title("Histogram")

plt.subplot(2, 3, 5)
sns.boxplot(data=df, x='day', y='total_bill')
plt.title("Box Plot")

plt.subplot(2, 3, 6)
sns.violinplot(data=df, x='day', y='total_bill')
plt.title("Violin Plot")

plt.tight_layout()
plt.show()
```
# OUTPUT

<img width="1507" height="498" alt="image" src="https://github.com/user-attachments/assets/bd31b7e3-2203-4d39-904f-c3b9488659d2" />

<img width="1487" height="503" alt="image" src="https://github.com/user-attachments/assets/89428aac-b22f-4949-ab9e-7da07ea51a68" />

# Cell 3 – Heatmap
```
sns.heatmap(df.select_dtypes(include='number').corr(),
            annot=True, cmap='coolwarm')
plt.title("Correlation Heatmap")
plt.show()

print("Data Visualization using Seaborn Completed Successfully!")
```

# OUTPUT

<img width="711" height="582" alt="image" src="https://github.com/user-attachments/assets/cbbec36f-561d-496e-afc2-6289fd01fd7f" />

# Result:
Data visualization was successfully performed using the Seaborn library on the Tips dataset.

Line plot, bar plot, scatter plot, histogram, box plot, violin plot, and heatmap were generated successfully.

# Summary – EX:06 Data Visualization using Seaborn
1. Library Comparison
- Seaborn: Used for statistical data visualization. Alternative: Matplotlib.
- Pandas: Used for data handling. Alternative: NumPy.
- Matplotlib: Used for displaying and customizing graphs. Alternative: Plotly.
2. Method Comparison
- Line Plot: Shows trends. Alternative: Area Plot.
- Bar Plot: Compares categories. Alternative: Count Plot.
- Scatter Plot: Shows relationships. Alternative: Joint Plot.
- Histogram: Shows data distribution. Alternative: KDE Plot.
- Box Plot: Shows spread and outliers. Alternative: Violin Plot.
- Violin Plot: Shows data distribution and density. Alternative: Box Plot.
- Heatmap: Shows correlations using colours. Alternative: Cluster Map.
3. Function Comparison
Used Function	Alternative Function
lineplot()	relplot()
barplot()	countplot()
scatterplot()	jointplot()
histplot()	kdeplot()
boxplot()	violinplot()
heatmap()	clustermap()
load_dataset()	read_csv()
Conclusion: Seaborn makes statistical data visualization easier by creating attractive graphs to understand patterns, relationships, distributions, and correlations in data.
