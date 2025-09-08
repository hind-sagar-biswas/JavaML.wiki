# Overview

The JML library provides a family of Naive Bayes classifiers for supervised learning:

- `NaiveBayes`: Abstract base class for all Naive Bayes models
- `GaussianNB`: Naive Bayes for continuous features (Gaussian likelihood)
- `MultinomialNB`: Naive Bayes for discrete count data (e.g., text, bag-of-words)
- `BernoulliNB`: Naive Bayes for binary/boolean features

This document covers all features, methods, and usage examples for these classes.

---

# NaiveBayes (Abstract Base Class)

## Description

`NaiveBayes` is an abstract class that defines the common interface and shared logic for all Naive Bayes classifiers in the JML library. It handles class prior computation, dataset information, accuracy scoring, and provides a consistent API for fitting, prediction, and model export.

## Fields

| Field          | Type                 | Description                              |
| -------------- | -------------------- | ---------------------------------------- |
| alpha          | double               | Laplace smoothing parameter (default: 1) |
| fitted         | boolean              | Whether the model has been fitted        |
| features       | int                  | Number of features                       |
| classes        | double[]             | Unique class labels                      |
| classIndices   | Map<Double, Integer> | Mapping from class label to index        |
| logClassPriors | double[]             | Logarithm of class prior probabilities   |

## Core Methods

| Method                         | Description                                      |
| ------------------------------ | ------------------------------------------------ |
| `setAlpha(double alpha)`       | Set Laplace smoothing parameter                  |
| `fit(DataFrame df)`            | Fit the model to a training DataFrame (abstract) |
| `predict(double[] features)`   | Predict class for a feature vector (abstract)    |
| `score(DataFrame df)`          | Compute accuracy on a DataFrame                  |
| `export(Path path)`            | Export model to disk (abstract)                  |
| `setDatasetInfo(DataFrame df)` | Set class/feature info from DataFrame            |

## Example

```java
// Abstract class; use a concrete subclass (see below)
```

---

# GaussianNB (Gaussian Naive Bayes)

## Description

`GaussianNB` implements Naive Bayes for continuous features, modeling each feature as a Gaussian (normal) distribution per class. It is suitable for real-valued data.

## Constructors

| Constructor                     | Description                          |
| ------------------------------- | ------------------------------------ |
| `GaussianNB()`                  | Default constructor                  |
| `GaussianNB(GaussianNBDTO dto)` | Restore from DTO (for import/export) |

## Methods

| Method                          | Description                             |
| ------------------------------- | --------------------------------------- |
| `fit(DataFrame df)`             | Fit model to training data              |
| `predict(double[] features)`    | Predict class for a feature vector      |
| `toDTO()`                       | Convert model to serializable DTO       |
| `toString()`                    | Pretty-printed JSON of model parameters |
| `export(Path path)`             | Export model to disk as JSON            |
| `static importModel(Path path)` | Load model from disk                    |

## Example

```java
// Create and fit a GaussianNB model
GaussianNB gnb = new GaussianNB();
gnb.fit(df); // df: DataFrame with continuous features

// Predict a label
double[] features = {5.1, 3.5, 1.4, 0.2};
double predicted = gnb.predict(features);

// Evaluate accuracy
double acc = gnb.score(dfTest);

// Export and import
gnb.export(Paths.get("gaussian_nb.json"));
GaussianNB loaded = GaussianNB.importModel(Paths.get("gaussian_nb.json"));
```

---

# MultinomialNB (Multinomial Naive Bayes)

## Description

`MultinomialNB` implements Naive Bayes for discrete count data, such as word counts in text classification. It models feature likelihoods using multinomial distributions and applies Laplace smoothing.

## Constructors

| Constructor                           | Description                          |
| ------------------------------------- | ------------------------------------ |
| `MultinomialNB()`                     | Default constructor                  |
| `MultinomialNB(MultinomialNBDTO dto)` | Restore from DTO (for import/export) |

## Methods

| Method                          | Description                             |
| ------------------------------- | --------------------------------------- |
| `fit(DataFrame df)`             | Fit model to training data              |
| `predict(double[] features)`    | Predict class for a feature vector      |
| `toDTO()`                       | Convert model to serializable DTO       |
| `toString()`                    | Pretty-printed JSON of model parameters |
| `export(Path path)`             | Export model to disk as JSON            |
| `static importModel(Path path)` | Load model from disk                    |

## Example

```java
// Create and fit a MultinomialNB model
MultinomialNB mnb = new MultinomialNB();
mnb.fit(df); // df: DataFrame with count features (e.g., bag-of-words)

// Predict a label
double[] features = {2, 0, 1, 3};
double predicted = mnb.predict(features);

// Evaluate accuracy
double acc = mnb.score(dfTest);

// Export and import
mnb.export(Paths.get("multinomial_nb.json"));
MultinomialNB loaded = MultinomialNB.importModel(Paths.get("multinomial_nb.json"));
```

---

# BernoulliNB (Bernoulli Naive Bayes)

## Description

`BernoulliNB` implements Naive Bayes for binary features (0/1), such as word presence/absence in text. It models feature likelihoods using Bernoulli distributions and applies Laplace smoothing.

## Constructors

| Constructor                       | Description                          |
| --------------------------------- | ------------------------------------ |
| `BernoulliNB()`                   | Default constructor                  |
| `BernoulliNB(BernoulliNBDTO dto)` | Restore from DTO (for import/export) |

## Methods

| Method                          | Description                             |
| ------------------------------- | --------------------------------------- |
| `fit(DataFrame df)`             | Fit model to training data              |
| `predict(double[] features)`    | Predict class for a feature vector      |
| `toDTO()`                       | Convert model to serializable DTO       |
| `toString()`                    | Pretty-printed JSON of model parameters |
| `export(Path path)`             | Export model to disk as JSON            |
| `static importModel(Path path)` | Load model from disk                    |

## Example

```java
// Create and fit a BernoulliNB model
BernoulliNB bnb = new BernoulliNB();
bnb.fit(df); // df: DataFrame with binary features (0/1)

// Predict a label
double[] features = {1, 0, 1, 1};
double predicted = bnb.predict(features);

// Evaluate accuracy
double acc = bnb.score(dfTest);

// Export and import
bnb.export(Paths.get("bernoulli_nb.json"));
BernoulliNB loaded = BernoulliNB.importModel(Paths.get("bernoulli_nb.json"));
```

---

# Usage Example: End-to-End

```java
// Example: Text classification with MultinomialNB
DataFrame train = new DataFrame(3);
train.add(new double[]{2, 0, 1}, 0.0)
     .add(new double[]{1, 1, 0}, 1.0)
     .add(new double[]{0, 2, 3}, 0.0);

MultinomialNB mnb = new MultinomialNB();
mnb.fit(train);

double[] testFeatures = {1, 0, 2};
double pred = mnb.predict(testFeatures);
System.out.println("Predicted class: " + pred);

// Evaluate on test set
DataFrame test = new DataFrame(3);
test.add(new double[]{1, 1, 1}, 0.0)
    .add(new double[]{0, 1, 0}, 1.0);
double accuracy = mnb.score(test);
System.out.println("Test accuracy: " + accuracy);
```

---

# Notes

- All methods throw appropriate exceptions for invalid arguments or states.
- For more details, see the source code and Javadoc comments.