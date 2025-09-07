# Linear Regression

## Overview

The JML library provides multiple linear regression implementations:

- `LinearRegressionGD`: Multivariate linear regression using batch gradient descent
- `LinearRegressionOLS`: Simple (univariate) linear regression using ordinary least squares
- `LinearRegressionMultiVar`: Multivariate linear regression using matrix algebra (OLS)
- `LinearRegression`: Factory class for convenient instantiation

This document covers all features, methods, and usage examples for these classes.

---

## LinearRegression (Factory)

### Description

The `LinearRegression` class provides static factory methods to create different regression models.

### Methods

| Method                                              | Description                                   |
| --------------------------------------------------- | --------------------------------------------- |
| `gradient(Double learningRate, Integer iterations)` | Create a `LinearRegressionGD` instance.       |
| `ols()`                                             | Create a `LinearRegressionOLS` instance.      |
| `multi()`                                           | Create a `LinearRegressionMultiVar` instance. |

**Example:**

```java
LinearRegressionGD gd = LinearRegression.gradient(0.01, 1000);
LinearRegressionOLS ols = LinearRegression.ols();
LinearRegressionMultiVar multi = LinearRegression.multi();
```

---

## LinearRegressionGD (Batch Gradient Descent)

### Description

Implements multivariate linear regression using batch gradient descent. Supports fitting, prediction, and parameter retrieval.

### Constructors

| Constructor                                                   | Description                                         |
| ------------------------------------------------------------- | --------------------------------------------------- |
| `LinearRegressionGD()`                                        | Default learning rate (0.01) and iterations (1000). |
| `LinearRegressionGD(Double learningRate, Integer iterations)` | Specify learning rate and iterations.               |

**Example:**

```java
LinearRegressionGD gd = new LinearRegressionGD(0.01, 1000);
```

### Methods

| Method                                                             | Description                               |
| ------------------------------------------------------------------ | ----------------------------------------- |
| `fit(ArrayList<ArrayList<Double>> dataX, ArrayList<Double> dataY)` | Fit model to data using gradient descent. |
| `predict(ArrayList<Double> x)`                                     | Predict target for a feature vector.      |
| `getTheta()`                                                       | Get learned parameter vector.             |
| `toString()`                                                       | Human-readable regression equation.       |

**Examples:**

```java
// Fit model
gd.fit(dataX, dataY);

// Predict
double y = gd.predict(features);

// Get parameters
SimpleMatrix theta = gd.getTheta();

// Print equation
System.out.println(gd);
```

---

## LinearRegressionOLS (Ordinary Least Squares, Univariate)

### Description

Implements simple linear regression (one feature) using ordinary least squares.

### Constructors

| Constructor             | Description          |
| ----------------------- | -------------------- |
| `LinearRegressionOLS()` | Default constructor. |

### Methods

| Method                                                  | Description                         |
| ------------------------------------------------------- | ----------------------------------- |
| `fit(ArrayList<Double> dataX, ArrayList<Double> dataY)` | Fit model to data.                  |
| `predict(Double x)`                                     | Predict target for a value.         |
| `getSlope()`                                            | Get slope coefficient.              |
| `getIntercept()`                                        | Get intercept.                      |
| `toString()`                                            | Human-readable regression equation. |

**Examples:**

```java
// Fit model
ols.fit(dataX, dataY);

// Predict
double y = ols.predict(2.5);

// Get coefficients
double slope = ols.getSlope();
double intercept = ols.getIntercept();

// Print equation
System.out.println(ols);
```

---

## LinearRegressionMultiVar (Matrix OLS, Multivariate)

### Description

Implements multivariate linear regression using matrix algebra (ordinary least squares).

### Constructors

| Constructor                  | Description          |
| ---------------------------- | -------------------- |
| `LinearRegressionMultiVar()` | Default constructor. |

### Methods

| Method                                                             | Description                          |
| ------------------------------------------------------------------ | ------------------------------------ |
| `fit(ArrayList<ArrayList<Double>> dataX, ArrayList<Double> dataY)` | Fit model to data.                   |
| `predict(ArrayList<Double> x)`                                     | Predict target for a feature vector. |
| `getTheta()`                                                       | Get parameter vector.                |
| `toString()`                                                       | Human-readable regression equation.  |

**Examples:**

```java
// Fit model
multi.fit(dataX, dataY);

// Predict
double y = multi.predict(features);

// Get parameters
SimpleMatrix theta = multi.getTheta();

// Print equation
System.out.println(multi);
```

---

## Example: End-to-End Usage

```java
// Multivariate regression with gradient descent
LinearRegressionGD gd = LinearRegression.gradient(0.01, 1000);
gd.fit(dataX, dataY);
double y1 = gd.predict(features);
System.out.println(gd);

// Simple linear regression (OLS)
LinearRegressionOLS ols = LinearRegression.ols();
ols.fit(dataX1, dataY1);
double y2 = ols.predict(2.5);
System.out.println(ols);

// Multivariate regression (matrix OLS)
LinearRegressionMultiVar multi = LinearRegression.multi();
multi.fit(dataX, dataY);
double y3 = multi.predict(features);
System.out.println(multi);
```

---

## Notes

- All methods throw appropriate exceptions for invalid arguments or states.
- For more details, see the source code and Javadoc comments.
