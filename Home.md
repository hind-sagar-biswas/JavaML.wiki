# JavaML Wiki

Welcome to the documentation for the JavaML Library—a lightweight Java library implementing common machine learning models and utilities using core algorithms and the EJML library for matrix operations.

---

## Introduction

JavaML provides a clean, extensible, and easy-to-use set of machine learning models and data structures for Java. It is designed for both educational and practical use, with a focus on clarity, modularity, and minimal dependencies.

---

## Features

- **Linear Regression**
  - Ordinary Least Squares (OLS)
  - Batch Gradient Descent (GD)
  - Multivariate OLS
- **Logistic Regression** (Batch Gradient Descent)
- **Perceptron** (Binary Classification)
- **Multi Layer Perceptron** (Feed-forward Neural Network)
- **Naive Bayes**
  - GaussianNB
  - MultinomialNB
- **Data Structures**
  - DataFrame (tabular data)
  - DataPoint (single sample)

---

## Documentation Contents

- [DataFrame & DataPoint](./DataFrame-&-DataPoint.md)
- [Linear Regression](./Linear-Regression.md)
- [Logistic Regression](./Logistic-Regression.md)
- [Perceptron](./Perceptron.md)
- [MultiLayerPerceptron](./Multi‐Layer-Perceptron.md)

---

## Basic Usage Example

```java
// Example: Train and evaluate a Perceptron
DataFrame train = ...; // Load or create training data
DataFrame test = ...;  // Load or create test data

Perceptron model = new Perceptron(0.01, 1000, 0.0)
		.shuffle(true)
		.verbose(true)
		.randomizeWeights(42);

model.fit(train);
double acc = model.score(test);
System.out.println("Test accuracy: " + acc);
```

---

## Example Use Cases

- Educational demos and assignments
- Prototyping and experimentation
- Small-scale machine learning projects in Java
- Learning and visualizing core ML algorithms

---

## Author

Hind Biswas

GitHub: [hind-sagar-biswas](https://github.com/hind-sagar-biswas)

Portfolio: [hindbiswas.com](https://hindbiswas.com)

Email: me@hindbiswas.com

---

## License


MIT © [Hind Biswas](https://github.com/hind-sagar-biswas) 2025
