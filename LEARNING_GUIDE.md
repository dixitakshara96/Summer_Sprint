# Seaborn, Matplotlib & Scikit-Learn Learning Guide

## Overview of the Three Libraries

| Library | Purpose | Primary Use |
|---------|---------|------------|
| **Matplotlib** | Foundation plotting library | Creating basic 2D plots and visualizations |
| **Seaborn** | Statistical visualization (built on Matplotlib) | Beautiful, high-level statistical graphics |
| **Scikit-Learn** | Machine learning library | Preprocessing data, building ML models |

---

## Learning Path (Week-by-Week Progression)

### **WEEK 1: Foundation (Matplotlib Basics)**

#### Step 1.1: Setup & Import (Day 1)
- ✅ Install libraries: `pip install matplotlib seaborn scikit-learn pandas numpy`
- ✅ Create a test notebook with basic imports
- ✅ Verify installations work

**Minimal Code to Test:**
```python
import matplotlib.pyplot as plt
import seaborn as sns
import sklearn
import pandas as pd
import numpy as np

print("All libraries imported successfully!")
```

#### Step 1.2: Create Your First Plot (Day 1-2)
- Learn the basic Matplotlib structure: `fig, ax = plt.subplots()`
- Create simple line plots with sample data
- Understand: title, labels, legends, saving figures

**Practice Task:**
- Plot a simple line chart showing temperature over 7 days
- Add title, axis labels, and legend

#### Step 1.3: Explore Plot Types (Day 3-4)
Learn these Matplotlib plot types:
- Line plots (`plt.plot()`)
- Scatter plots (`plt.scatter()`)
- Bar charts (`plt.bar()`)
- Histograms (`plt.hist()`)

**Practice Task:**
- Create a simple bar chart of 5 categories
- Create a scatter plot with 50 random points

---

### **WEEK 2: Seaborn Visualization**

#### Step 2.1: Seaborn Basics (Day 5-6)
- Understand Seaborn works with pandas DataFrames
- Create sample DataFrames
- Learn why Seaborn is "prettier" than raw Matplotlib

**Key Functions to Learn:**
```python
sns.scatterplot()      # Scatter plot with styling
sns.lineplot()         # Line plot with hue/style
sns.barplot()          # Bar plot with error bars
sns.histplot()         # Histogram with KDE
sns.heatmap()          # Correlation heatmap
```

#### Step 2.2: Statistical Plots (Day 7-8)
- `sns.boxplot()` - Show data distribution
- `sns.violinplot()` - Distribution with density
- `sns.pairplot()` - Relationships between multiple variables
- `sns.jointplot()` - Two-variable relationships

**Practice Task:**
- Load the Iris dataset (built into seaborn)
- Create a boxplot of sepal length by species
- Create a pairplot to explore relationships

#### Step 2.3: Styling & Customization (Day 9-10)
- Color palettes: `sns.set_palette()`
- Figure size and DPI
- Combining Matplotlib and Seaborn customization

---

### **WEEK 3: Data Preparation & Scikit-Learn Basics**

#### Step 3.1: Data Exploration (Day 11-12)
- Load CSV files with pandas
- Explore data: `.head()`, `.describe()`, `.info()`
- Check for missing values: `.isnull()`
- Visualize raw data patterns

**Practice Task:**
- Load a real dataset (Iris, Titanic, or Boston Housing)
- Explore its structure and create summary visualizations

#### Step 3.2: Data Cleaning Fundamentals (Day 13-14)
Learn in sklearn's preprocessing:
- Handling missing values
- Scaling/Normalization: `StandardScaler`, `MinMaxScaler`
- Encoding categorical variables: `LabelEncoder`

**Practice Task:**
```python
from sklearn.preprocessing import StandardScaler
# Normalize numerical features
```

#### Step 3.3: Train-Test Split (Day 15-16)
- Understand train/test principle
- Use `train_test_split()`
- Why we need separate training and testing data

---

### **WEEK 4: Your First ML Model**

#### Step 4.1: Choose a Simple Algorithm (Day 17-18)
Start with **Linear Regression** or **Classification (K-Nearest Neighbors)**

**Example: Predicting House Prices**
```python
from sklearn.linear_model import LinearRegression
from sklearn.model_selection import train_test_split

# 1. Prepare data
X = data[['feature1', 'feature2']]
y = data['price']

# 2. Split data
X_train, X_test, y_train, y_test = train_test_split(X, y)

# 3. Create and train model
model = LinearRegression()
model.fit(X_train, y_train)

# 4. Make predictions
predictions = model.predict(X_test)
```

#### Step 4.2: Evaluate Your Model (Day 19-20)
- Understand metrics: R² (regression), Accuracy (classification)
- Use `sklearn.metrics` for evaluation
- Visualize predictions vs actual

---

## Quick-Reference: 20-Day Sprint

| Days | Focus | Main Task |
|------|-------|-----------|
| 1-4 | Matplotlib | Create 5 different plot types |
| 5-10 | Seaborn | Create statistical plots from Iris dataset |
| 11-16 | Scikit-Learn Prep | Explore a real dataset, clean it, prepare it |
| 17-20 | Your First Model | Build a simple regression/classification model |

---

## Recommended Datasets for Practice

1. **Iris** (built-in) - Perfect for classification
2. **Titanic** (Kaggle) - Realistic, classification with missing data
3. **Boston Housing** (sklearn) - Regression practice
4. **Penguins** (seaborn) - Good for exploratory visualization

---

## Key Principles to Remember

✅ **Start small** - Master one plot type before moving to the next
✅ **Use real data** - Practice with actual datasets as soon as possible
✅ **Visualize everything** - Before building models, understand your data visually
✅ **Iterate quickly** - Try different approaches and see what works
✅ **Document your code** - Add comments explaining what each line does

---

## Resources

- **Matplotlib**: Official tutorial & Pyplot guide
- **Seaborn**: Gallery of examples at seaborn.pydata.org
- **Scikit-Learn**: Getting started guide & user guide
- **Practice**: Kaggle datasets & competitions

---

## Next Action

👉 **Start TODAY**: Open your notebook and complete **Step 1.1** (imports) and **Step 1.2** (first plot)
