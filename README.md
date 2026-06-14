# Task 2: Exploratory Data Analysis (EDA) and Data Visualization

## Problem Statement

Perform Exploratory Data Analysis (EDA) on the Iris dataset using various visualization techniques to identify patterns, distributions, relationships, and correlations among features.

---

## Dataset Details

### Dataset Name
Iris Dataset

### Description
The Iris dataset contains measurements of iris flowers belonging to three different species: Iris Setosa, Iris Versicolor, and Iris Virginica. It is widely used for data visualization and machine learning tasks.

### Features
- SepalLengthCm
- SepalWidthCm
- PetalLengthCm
- PetalWidthCm
- Species

---

## Approach

### 1. Data Loading
- Imported the dataset using Pandas.
- Loaded the Iris dataset into a DataFrame.

### 2. Bar Chart Visualization
- Created a count plot to visualize the number of samples in each species.
- Compared the distribution of Iris species.

### 3. Histogram Analysis
- Plotted a histogram of Sepal Length.
- Analyzed the distribution and frequency of sepal lengths.

### 4. Scatter Plot Analysis
- Created a scatter plot between Sepal Length and Petal Length.
- Used species-wise coloring to identify patterns and relationships.

### 5. Pair Plot Visualization
- Generated pair plots for all numerical features.
- Compared multiple feature combinations simultaneously.

### 6. Correlation Heatmap
- Selected numerical columns.
- Computed the correlation matrix.
- Visualized feature correlations using a heatmap.

---

## Results

### Bar Chart
- All three Iris species contain 50 samples each.
- The dataset is balanced across species.

### Histogram
- Most flowers have a sepal length around 5.5 cm.
- The distribution of sepal lengths can be clearly observed.

### Scatter Plot
- Iris Setosa forms a distinct cluster.
- Iris Virginica generally has larger petal lengths compared to other species.

### Pair Plot
- Iris Setosa is clearly separated from the other species.
- Several features show positive correlations.

### Correlation Heatmap
- Strong correlations exist between some flower measurements.
- Heatmap helps identify relationships between numerical features.

---

## Tools & Libraries Used

- Python
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Conclusion

Successfully performed Exploratory Data Analysis (EDA) on the Iris dataset using multiple visualization techniques. The analysis helped identify species distributions, feature relationships, data patterns, and correlations, providing valuable insights into the dataset.
