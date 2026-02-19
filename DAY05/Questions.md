# DAY 05 - Random Numbers & Statistics

## Problem 1: Random Number Generation

**Description:**  
Generate and print:
1. A random float between 0 and 1
2. 5 random integers between 1 and 100
3. A 3x3 array of random floats between 0 and 1
4. A 2x4 array of random integers between 10 and 50
5. Set a random seed to 42 and generate 5 random numbers (for reproducibility)

**Expected Output (values will vary except for seed example):**  
```
Random float: 0.5488135039273248

Random integers: [37 12 72  9 75]

3x3 random array:
[[0.43758721 0.891773   0.96366276]
 [0.38344152 0.79172504 0.52889492]
 [0.56804456 0.92559664 0.07103606]]

2x4 random integers:
[[32 45 19 28]
 [41 33 50 27]]

With seed 42: [37 12 72  9 75]  # Reproducible
```

---

## Problem 2: Statistical Operations

**Description:**  
Create an array with values [15, 22, 18, 30, 12, 25, 20, 28]. Calculate and print:
1. Mean
2. Median
3. Standard deviation
4. Variance
5. 25th percentile
6. 75th percentile

**Input:**  
```python
arr = np.array([15, 22, 18, 30, 12, 25, 20, 28])
```

**Expected Output:**  
```
Array: [15 22 18 30 12 25 20 28]
Mean: 21.25
Median: 21.0
Standard deviation: 5.90
Variance: 34.6875
25th percentile: 17.25
75th percentile: 26.25
```

---

## Problem 3: Sorting and Unique Values

**Description:**  
Create an array with values [45, 12, 67, 23, 12, 89, 45, 34, 67]. Perform:
1. Sort the array in ascending order
2. Sort in descending order
3. Find unique values
4. Count occurrences of each unique value
5. Find the indices that would sort the array

**Input:**  
```python
arr = np.array([45, 12, 67, 23, 12, 89, 45, 34, 67])
```

**Expected Output:**  
```
Original array: [45 12 67 23 12 89 45 34 67]
Sorted (ascending): [12 12 23 34 45 45 67 67 89]
Sorted (descending): [89 67 67 45 45 34 23 12 12]
Unique values: [12 23 34 45 67 89]
Unique with counts: (array([12, 23, 34, 45, 67, 89]), array([2, 1, 1, 2, 2, 1]))
Argsort indices: [1 4 3 7 0 6 2 8 5]
```
