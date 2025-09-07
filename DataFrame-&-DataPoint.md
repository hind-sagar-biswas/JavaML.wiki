# DataFrame & DataPoints

## Overview

This document provides comprehensive documentation for the `DataFrame` and `DataPoint` classes in the JML (Java Machine Learning) library. These classes are designed to facilitate efficient storage, manipulation, and iteration of machine learning datasets in Java.

---

## DataPoint

### Description

`DataPoint` represents a single data sample, containing a feature vector and a label. It is used as the atomic unit for iteration in a `DataFrame`.

#### Fields

| Field    | Type     | Description    |
| -------- | -------- | -------------- |
| features | double[] | Feature vector |
| label    | double   | Label value    |

#### Constructor

```java
public DataPoint(double[] features, double label)
```

**Parameters:**

- `features`: Feature vector (double array)
- `label`: Label value (double)

#### Example

```java
double[] features = {1.0, 2.0, 3.0};
double label = 0.0;
DataPoint dp = new DataPoint(features, label);
```

---

## DataFrame

### Description

`DataFrame` is a 2D structure for storing features and labels for machine learning datasets. It supports efficient row-wise operations, batch processing, shuffling, splitting, and implements `Iterable<DataPoint>` for easy iteration.

### Constructors

| Constructor                                 | Description                                                                |
| ------------------------------------------- | -------------------------------------------------------------------------- |
| `DataFrame(int featureCount)`               | Create a DataFrame with a given number of features and default capacity.   |
| `DataFrame(int featureCount, int capacity)` | Create a DataFrame with a given number of features and specified capacity. |

#### Example

```java
DataFrame df = new DataFrame(3); // 3 features, default capacity
DataFrame df2 = new DataFrame(2, 100); // 2 features, capacity 100
```

---

### Core Methods

#### Adding Data

| Method                                                                 | Description                                               |
| ---------------------------------------------------------------------- | --------------------------------------------------------- |
| `add(double[] features, double label)`                                 | Add a single row.                                         |
| `add(ArrayList<Double> features, double label)`                        | Add a single row from an ArrayList.                       |
| `add(double[][] features, double[] labels)`                            | Add multiple rows from arrays.                            |
| `add(ArrayList<ArrayList<Double>> features, ArrayList<Double> labels)` | Add multiple rows from ArrayLists.                        |
| `add(double[][] dataset, int labelIndex)`                              | Add rows from a 2D array, extracting label from a column. |
| `add(ArrayList<ArrayList<Double>> dataset, int labelIndex)`            | Add rows from ArrayLists, extracting label from a column. |
| `add(DataFrame df)`                                                    | Add all rows from another DataFrame.                      |

**Examples:**

```java
// Add a single row
df.add(new double[]{1.0, 2.0, 3.0}, 0.0);

// Add multiple rows
double[][] feats = {{1,2,3},{4,5,6}};
double[] labs = {0,1};
df.add(feats, labs);

// Add from another DataFrame
df.add(df2);
```

---

#### Removing and Dropping

| Method              | Description                                 |
| ------------------- | ------------------------------------------- |
| `drop(int index)`   | Remove a feature column by index.           |
| `remove(int index)` | Remove a row by index and return its label. |
| `clear()`           | Remove all data.                            |

**Examples:**

```java
df.drop(1); // Drop second feature column
df.remove(0); // Remove first row
df.clear(); // Remove all data
```

---

#### Accessors

| Method                      | Description                                             |
| --------------------------- | ------------------------------------------------------- |
| `size()`                    | Number of rows.                                         |
| `featureCount()`            | Number of features.                                     |
| `shape()`                   | Returns `[rows, cols]` (cols = features + 1 for label). |
| `getFeatures()`             | Get all features as 2D array.                           |
| `getLabels()`               | Get all labels as array.                                |
| `getFeatures(int index)`    | Get features of a row.                                  |
| `getFeaturesRef(int index)` | Get reference to features of a row.                     |
| `getLabel(int index)`       | Get label of a row.                                     |
| `get(int index)`            | Get full row (features + label).                        |

**Examples:**

```java
int n = df.size();
int f = df.featureCount();
int[] shape = df.shape();
double[][] allFeatures = df.getFeatures();
double[] allLabels = df.getLabels();
double[] rowFeatures = df.getFeatures(0);
double label = df.getLabel(0);
double[] row = df.get(0);
```

---

#### Copying and Cloning

| Method       | Description                           |
| ------------ | ------------------------------------- |
| `deepCopy()` | Returns a deep copy of the DataFrame. |
| `clone()`    | Alias for `deepCopy()`.               |

**Example:**

```java
DataFrame copy = df.deepCopy();
DataFrame clone = df.clone();
```

---

#### Batching, Shuffling, and Splitting

| Method                                           | Description                         |
| ------------------------------------------------ | ----------------------------------- |
| `batch(int start, int batchSize)`                | Get a batch of rows.                |
| `shuffle(int seed)`                              | Shuffle rows in-place.              |
| `split(int a, int b)`                            | Split into two DataFrames by ratio. |
| `split(int a, int b, boolean shuffle, int seed)` | Split with optional shuffling.      |
| `iterateBatches(int batchSize)`                  | Iterable over batches.              |
| `iterateBatches(int batchSize, int seed)`        | Iterable over shuffled batches.     |

**Examples:**

```java
DataFrame batch = df.batch(0, 10); // First 10 rows
df.shuffle(42); // Shuffle with seed
DataFrame[] splits = df.split(8, 2); // 80/20 split
for (DataFrame b : df.iterateBatches(5)) {
	// process batch b
}
```

---

#### Trimming and Head/Tail

| Method         | Description                      |
| -------------- | -------------------------------- |
| `trimToSize()` | Reduce capacity to current size. |
| `head()`       | First 5 rows.                    |
| `head(int n)`  | First n rows.                    |
| `tail()`       | Last 5 rows.                     |
| `tail(int n)`  | Last n rows.                     |

**Examples:**

```java
df.trimToSize();
DataFrame first5 = df.head();
DataFrame last3 = df.tail(3);
```

---

#### Statistics and Summary

| Method              | Description                            |
| ------------------- | -------------------------------------- |
| `getUniqueLabels()` | Get unique label values.               |
| `summary()`         | Get a formatted summary of statistics. |

**Examples:**

```java
double[] uniqueLabels = df.getUniqueLabels();
String stats = df.summary();
System.out.println(stats);
```

---

#### Iteration

`DataFrame` implements `Iterable<DataPoint>`, so you can iterate over rows as `DataPoint` objects:

**Example:**

```java
for (DataPoint dp : df) {
	System.out.println(Arrays.toString(dp.features) + " label: " + dp.label);
}
```

---

### Other Methods

| Method             | Description                  |
| ------------------ | ---------------------------- |
| `equals(Object o)` | Deep equality check.         |
| `hashCode()`       | Hash code for DataFrame.     |
| `toString()`       | String preview of DataFrame. |

---

## Usage Example: End-to-End

```java
// Create a DataFrame with 2 features
DataFrame df = new DataFrame(2);
df.add(new double[]{1.0, 2.0}, 0.0)
  .add(new double[]{3.0, 4.0}, 1.0);

// Print summary
System.out.println(df.summary());

// Iterate over DataPoints
for (DataPoint dp : df) {
	System.out.println(Arrays.toString(dp.features) + " label: " + dp.label);
}

// Split into train/test
DataFrame[] split = df.split(8, 2);
DataFrame train = split[0];
DataFrame test = split[1];
```

---

## Notes

- All methods throw appropriate exceptions for invalid arguments (e.g., nulls, out-of-bounds, mismatched shapes).
- `DataFrame` is not thread-safe.
- For more details, see the source code and Javadoc comments.