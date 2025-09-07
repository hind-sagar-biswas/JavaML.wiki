# MultiLayerPerceptron

## Overview

The `MultiLayerPerceptron` (MLP) class in the JML library is a flexible, feed-forward neural network implementation for classification tasks. It supports custom architectures, various activation functions, loss functions, and training configurations. This document provides detailed documentation for all features, methods, and usage examples.

---

## Class: MultiLayerPerceptron

### Description

The MLP is a fully-connected neural network supporting multiple hidden layers, custom activations, and manual training loop. It is designed for supervised learning tasks such as classification.

---

## Constructors

| Constructor                                                                                         | Description                                                                                                     |
| --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| `MultiLayerPerceptron(int inputSize, int hiddenLayers, int outputSize)`                             | Create an MLP with given input size, number of hidden layers, and output size. Uses default learning rate 0.01. |
| `MultiLayerPerceptron(int inputSize, int[] perceptrons, String[] activations)`                      | Create an MLP with custom layer sizes and activations.                                                          |
| `MultiLayerPerceptron(int inputSize, int[] perceptrons, String[] activations, double learningRate)` | As above, with custom learning rate.                                                                            |
| `MultiLayerPerceptron(int inputSize, int hiddenLayers, int outputSize, double learningRate)`        | Full constructor.                                                                                               |
| `MultiLayerPerceptron(MLPModelDTO dto)`                                                             | Construct from a DTO (for import/serialization).                                                                |

**Example:**

```java
// 784 input features, 3 hidden layers, 10 output classes
MultiLayerPerceptron mlp = new MultiLayerPerceptron(784, 3, 10);

// Custom architecture
int[] perceptrons = {512, 256, 128, 10};
String[] activations = {"relu", "relu", "relu", "softmax"};
MultiLayerPerceptron mlp2 = new MultiLayerPerceptron(784, perceptrons, activations, 0.01);
```

---

## Layer Configuration

### `layer(int perceptrons, String activation)`

Add a layer to the model. The first call connects from input, subsequent calls connect from previous layer.

**Parameters:**

- `perceptrons`: Number of units in the layer
- `activation`: Activation function name (e.g., "relu", "softmax", etc.)

**Returns:** This model (for chaining)

**Example:**

```java
mlp.layer(512, "relu")
   .layer(256, "relu")
   .layer(10, "softmax");
```

---

## Training Configuration

### `configure(int epochs, int batchSize, double validationSplit)`

Set training hyperparameters.

**Parameters:**

- `epochs`: Number of epochs
- `batchSize`: Mini-batch size
- `validationSplit`: Fraction of data for validation (0.0 - 1.0)

**Returns:** This model (for chaining)

**Example:**

```java
mlp.configure(30, 64, 0.1); // 30 epochs, batch size 64, 10% validation
```

---

## Loss Functions

### `lossGradient(String lossGradient)`

Set the loss gradient function by name (e.g., "softmaxCrossEntropy").

**Returns:** This model (for chaining)

**Example:**

```java
mlp.lossGradient("softmaxCrossEntropy");
```

### `loss(String lossFunction)`

Set the loss function by name (e.g., "mse", "sse").

**Returns:** This model (for chaining)

**Example:**

```java
mlp.loss("mse");
```

---

## Training

### `fit(DataFrame data)`

Train the model on the provided data.

**Parameters:**

- `data`: Training data as a `DataFrame`

**Example:**

```java
mlp.fit(trainData);
```

---

## Prediction & Evaluation

### `predict(double[] features)`

Predict the output for a single feature vector.

**Returns:** Array of output probabilities or values.

**Example:**

```java
double[] prediction = mlp.predict(new double[]{...});
```

### `predict(DataFrame data)`

Predict outputs for all rows in a DataFrame.

**Returns:** 2D array of predictions.

**Example:**

```java
double[][] preds = mlp.predict(testData);
```

### `score(DataFrame data)`

Compute accuracy (or other metric) on a DataFrame.

**Returns:** double (accuracy or score)

**Example:**

```java
double acc = mlp.score(testData);
```

---

## Model Export/Import

### `export(Path path)`

Export the model configuration and weights to a file.

**Example:**

```java
mlp.export(Paths.get("mlp_model.json"));
```

### `static importModel(Path path)`

Import a model from a file.

**Example:**

```java
MultiLayerPerceptron mlp = MultiLayerPerceptron.importModel(Paths.get("mlp_model.json"));
```

---

## DTO Conversion

### `toDTO()`

Convert the model to a DTO for serialization.

**Example:**

```java
MLPModelDTO dto = mlp.toDTO();
```

---

## Example: End-to-End Usage

```java
// Create and configure an MLP
MultiLayerPerceptron mlp = new MultiLayerPerceptron(784, 3, 10)
	.layer(512, "relu")
	.layer(256, "relu")
	.layer(128, "relu")
	.layer(10, "softmax")
	.configure(30, 64, 0.1)
	.lossGradient("softmaxCrossEntropy");

// Train
mlp.fit(trainData);

// Evaluate
double trainAcc = mlp.score(trainData);
double testAcc = mlp.score(testData);
System.out.println("Train accuracy: " + trainAcc);
System.out.println("Test accuracy: " + testAcc);

// Export
mlp.export(Paths.get("mlp_model.json"));

// Import
MultiLayerPerceptron loaded = MultiLayerPerceptron.importModel(Paths.get("mlp_model.json"));
```

---

## Supported Activation Functions

- `relu`
- `sigmoid`
- `tanh`
- `softmax`
- `linear`
- `leakyRelu` (optionally with alpha)
- `elu` (optionally with alpha)

---

## Supported Loss Functions

- `mse` (mean squared error)
- `sse` (sum squared error)
- `softmaxCrossEntropy` (for classification)

---

## Notes

- All methods throw appropriate exceptions for invalid arguments or states.
- The model is not thread-safe.
- For more details, see the source code and Javadoc comments.
