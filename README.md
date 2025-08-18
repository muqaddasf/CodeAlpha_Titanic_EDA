[# CodeAlpha_Titanic_EDA
Performed Exploratory Data Analysis (EDA) on the Titanic dataset using Python, Pandas, Seaborn, and Matplotlib. Analyzed data structure, missing values, and survival patterns by gender and class. Visualized insights with bar charts to understand trends and patterns.
# CodeAlpha Internship Project 1: EDA on Titanic Dataset

import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt

# Titanic dataset load from seaborn
df = sns.load_dataset("titanic")

# Dataset overview
print(df.head())
print(df.info())
print(df.describe())

# Missing values
print("Missing values per column:")
print(df.isnull().sum())

# Survival count
sns.countplot(x="survived", data=df)
plt.title("Survival Count")
plt.show()

# Survival by gender
sns.countplot(x="sex", hue="survived", data=df)
plt.title("Survival by Gender")
plt.show()

# Survival by class
sns.countplot(x="class", hue="survived", data=df)
plt.title("Survival by Class")
plt.show()
](https://github.com/muqaddasf/CodeAlpha_Titanic_EDA)
