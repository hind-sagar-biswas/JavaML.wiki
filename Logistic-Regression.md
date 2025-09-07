# Logistic Regression

## Overview

The `LogisticRegression` class in the JML library implements binary logistic regression using batch gradient descent. It supports configurable learning rate, number of iterations, probability prediction, and class label prediction. This document provides detailed documentation for all features, methods, and usage examples.

---

## Class: LogisticRegression

### Description

Logistic regression is a linear model for binary classification. It learns a weight vector using gradient descent and predicts probabilities via the sigmoid function. Classifications are made using a 0.5 threshold.

---

## Constructors

| Constructor                                                   | Description                                         |
| ------------------------------------------------------------- | --------------------------------------------------- |
| `LogisticRegression()`                                        | Default learning rate (0.01) and iterations (1000). |
| `LogisticRegression(Double learningRate, Integer iterations)` | Specify learning rate and iterations.               |

**Example:**

```java
LogisticRegression lr1 = new LogisticRegression();
LogisticRegression lr2 = new LogisticRegression(0.05, 500);
```

---

## Training

### `fit(ArrayList<ArrayList<Double>> dataX, ArrayList<Double> dataY)`

Train the logistic regression model on a dataset.

**Parameters:**

- `dataX`: List of feature vectors (each inner list is one example)
- `dataY`: List of binary labels (0 or 1)

**Returns:** This instance (for chaining)

**Example:**

```java
lr1.fit(dataX, dataY);
```

---

## Prediction

### `predict(ArrayList<Double> x)`

Compute the probability estimate for a single feature vector.

**Returns:** Probability in [0, 1]

**Example:**

```java
double prob = lr1.predict(features);
```

### `classify(ArrayList<Double> x)`

Classify a single feature vector using 0.5 threshold.

**Returns:** Predicted class label (0 or 1)

**Example:**

```java
int label = lr1.classify(features);
```

---

## Model Parameters

### `getTheta()`

Get the learned parameter vector (including intercept term).

**Returns:** `SimpleMatrix` of parameters

**Example:**

```java
SimpleMatrix theta = lr1.getTheta();
```

---

## String Representation

### `toString()`

Get a human-readable summary of the model and parameters.

**Example:**

```java
System.out.println(lr1);
```

---

## Example: End-to-End Usage

```java
// Create and configure logistic regression
LogisticRegression lr = new LogisticRegression(0.01, 1000);

// Train
lr.fit(dataX, dataY);

// Predict probability
double prob = lr.predict(features);

// Classify
int label = lr.classify(features);

// Get parameters
SimpleMatrix theta = lr.getTheta();

// Print model
System.out.println(lr);
```

---

## Notes

- All methods throw appropriate exceptions for invalid arguments or states.
- Labels must be 0 or 1.
- The model is not thread-safe.
- For more details, see the source code and Javadoc comments.
