# Iris Dataset Analysis

This notebook performs an exploratory data analysis on the classic Iris dataset.

## Table of Contents

1.  [Dataset Loading and Exploration](#Dataset-Loading-and-Exploration)
2.  [Summary Statistics](#Summary-Statistics)
3.  [Univariate Analysis](#Univariate-Analysis)
4.  [Bivariate Analysis](#Bivariate-Analysis)
5.  [Multivariate Analysis](#Multivariate-Analysis)
6.  [Correlation Analysis](#Correlation-Analysis)
7.  [Summary and Insights](#Summary-and-Insights)

## Dataset Loading and Exploration

The `iris.csv` dataset is loaded into a pandas DataFrame. The first few rows are displayed, missing values are checked, and data types are examined.

## Summary Statistics

Summary statistics for the numerical columns are calculated and displayed.

## Univariate Analysis

The distribution of numerical features is visualized using histograms and boxplots. The distribution of the categorical 'Species' variable is analyzed using a countplot.

## Bivariate Analysis

The relationship between numerical features is explored using scatter plots. Boxplots are used to visualize the distribution of numerical features across different species.

## Multivariate Analysis

A pairplot is used to visualize relationships between all numerical variables, with points colored by species.

## Correlation Analysis

The correlation matrix for numerical features is calculated and visualized using a heatmap.

## Summary and Insights

*   The dataset contains no missing values.
*   The numerical columns (`Sepal.Length`, `Sepal.Width`, `Petal.Length`, and `Petal.Width`) are of type `float64`, and the 'Species' column is of type `object`.
*   The dataset has an equal distribution of the three species: setosa, versicolor, and virginica.
*   Scatter plots indicated a strong positive correlation between `Petal.Length` and `Petal.Width`.
*   Boxplots showed that the distributions of numerical features vary significantly across species, particularly with 'setosa' having smaller petal dimensions.
*   The correlation matrix confirmed the positive correlation between `Petal.Length` and `Petal.Width` (correlation coefficient around 0.96) and other varying degrees of correlation between numerical features.

Based on the distinct distributions of numerical features across species, these features are good predictors for classifying Iris species. The next step could involve building a classification model.
