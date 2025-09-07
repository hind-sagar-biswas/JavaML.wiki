# Perceptron Documentation

## Overview

The `Perceptron` class in the JML library implements the classic perceptron algorithm for binary classification with labels {-1, +1}. It supports configurable hyperparameters, weight initialization, shuffling, verbose logging, and model export/import. This document provides detailed documentation for all features, methods, and usage examples.

---

## Class: Perceptron

### Description

The perceptron is a linear classifier for linearly separable data. It learns a weight vector using the perceptron learning rule and predicts binary labels.

---

## Constructors

| Constructor                                                                                               | Description                                        |
| --------------------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| `Perceptron()`                                                                                            | Default constructor with standard hyperparameters. |
| `Perceptron(Double learningRate, Integer iterations, Double threshold, Boolean shuffle, Boolean verbose)` | Full constructor.                                  |
| `Perceptron(Double learningRate, Integer iterations, Double threshold)`                                   | Specify learning rate, iterations, threshold.      |
| `Perceptron(Double learningRate, Double threshold)`                                                       | Specify learning rate and threshold.               |
| `Perceptron(Double threshold)`                                                                            | Specify only threshold.                            |
| `Perceptron(PerceptronDTO dto)`                                                                           | Construct from DTO (for import/serialization).     |

**Example:**

```java
Perceptron p1 = new Perceptron();
Perceptron p2 = new Perceptron(0.05, 500, 0.0, true, true);
Perceptron p3 = new Perceptron(0.01, 1000, 0.0);
Perceptron p4 = new Perceptron(0.01, 0.0);
Perceptron p5 = new Perceptron(0.0);
```

---

## Hyperparameter Configuration

### `randomizeWeights(int seed)`

Set a seed for random weight initialization. Must be called before `fit()`.

**Returns:** This perceptron (for chaining)

**Example:**

```java
p1.randomizeWeights(42);
```

### `verbose(Boolean verbose)`

Enable or disable verbose logging of weights after each epoch.

**Returns:** This perceptron (for chaining)

**Example:**

```java
p1.verbose(true);
```

### `shuffle(Boolean shuffle)`

Enable or disable shuffling of training data each epoch. Must be called before `fit()`.

**Returns:** This perceptron (for chaining)

**Example:**

```java
p1.shuffle(true);
```

### `withActivation(Activation act)`

Override the default activation function.

**Returns:** This perceptron (for chaining)

**Example:**

```java
p1.withActivation(x -> x > 0 ? 1 : -1);
```

---

## Training

### `fit(DataFrame df)`

Train the perceptron on a labeled dataset.

**Parameters:**

- `df`: DataFrame with features and labels {-1, +1}

**Returns:** This perceptron

**Example:**

```java
p1.fit(trainData);
```

---

## Prediction

### `predict(double[] x)`

Predict the label (+1 or -1) for a feature vector.

**Returns:** Integer label

**Example:**

```java
int label = p1.predict(new double[]{1.0, 2.0, 3.0});
```

### `predict(ArrayList<Double> x)`

Predict the label (+1 or -1) for a feature vector as ArrayList.

**Returns:** Integer label

**Example:**

```java
ArrayList<Double> features = new ArrayList<>(Arrays.asList(1.0, 2.0, 3.0));
int label = p1.predict(features);
```

---

## Evaluation

### `score(DataFrame df)`

Compute classification accuracy on a labeled dataset.

**Returns:** double (accuracy in [0.0, 1.0])

**Example:**

```java
double acc = p1.score(testData);
```

---

## Model Export/Import

### `export(Path path)`

Export the model (as JSON) to a file.

**Returns:** true on success, false on failure

**Example:**

```java
p1.export(Paths.get("perceptron.json"));
```

### `static importModel(Path path)`

Import a model from a file.

**Returns:** Perceptron instance

**Example:**

```java
Perceptron p2 = Perceptron.importModel(Paths.get("perceptron.json"));
```

---

## DTO Conversion

### `toDTO()`

Convert the model to a DTO for serialization.

**Returns:** PerceptronDTO

**Example:**

```java
PerceptronDTO dto = p1.toDTO();
```

---

## String Representation

### `toString()`

Get a human-readable summary of the perceptron, including hyperparameters and weights.

**Example:**

```java
System.out.println(p1);
```

---

## Example: End-to-End Usage

```java
// Create and configure a perceptron
Perceptron p = new Perceptron(0.01, 1000, 0.0)
	.shuffle(true)
	.verbose(true)
	.randomizeWeights(42);

// Train
p.fit(trainData);

// Predict
int label = p.predict(new double[]{1.0, 2.0, 3.0});

// Evaluate
double acc = p.score(testData);
System.out.println("Test accuracy: " + acc);

// Export
p.export(Paths.get("perceptron.json"));

// Import
Perceptron loaded = Perceptron.importModel(Paths.get("perceptron.json"));
```

---

## Notes

- All methods throw appropriate exceptions for invalid arguments or states.
- The model is not thread-safe.
- Labels must be -1 or +1.
- For more details, see the source code and Javadoc comments.
