# DAY 03 - Basic Array Operations

## Problem 1: Arithmetic Operations

**Description:**  
Create two 1D arrays: `arr1 = [1, 2, 3, 4, 5]` and `arr2 = [10, 20, 30, 40, 50]`. Perform and print the results of:
1. Element-wise addition
2. Element-wise subtraction (arr2 - arr1)
3. Element-wise multiplication
4. Element-wise division (arr2 / arr1)
5. Add 100 to all elements of arr1

**Expected Output:**  
```
arr1: [1 2 3 4 5]
arr2: [10 20 30 40 50]
Addition: [11 22 33 44 55]
Subtraction: [ 9 18 27 36 45]
Multiplication: [ 10  40  90 160 250]
Division: [10. 10. 10. 10. 10.]
arr1 + 100: [101 102 103 104 105]
```

---

## Problem 2: Mathematical Functions

**Description:**  
Create an array with values [1, 4, 9, 16, 25]. Calculate and print:
1. Square root of all elements
2. Square of all elements
3. Exponential (e^x) of all elements
4. Natural logarithm of all elements

**Input:**  
```python
arr = np.array([1, 4, 9, 16, 25])
```

**Expected Output:**  
```
Original array: [ 1  4  9 16 25]
Square root: [1. 2. 3. 4. 5.]
Square: [  1  16  81 256 625]
Exponential: [2.71828183e+00 5.45981500e+01 8.10308393e+03 8.88611052e+06 7.20048993e+10]
Natural log: [0.         1.38629436 2.19722458 2.77258872 3.21887582]
```

---

## Problem 3: Array Aggregations

**Description:**  
Create a 2D array with shape (3, 4) containing values from 1 to 12. Calculate and print:
1. Sum of all elements
2. Mean of all elements
3. Maximum value and its index
4. Minimum value and its index
5. Sum along rows (axis=1)
6. Sum along columns (axis=0)

**Input:**  
```python
arr = np.arange(1, 13).reshape(3, 4)
```

**Expected Output:**  
```
Array:
[[ 1  2  3  4]
 [ 5  6  7  8]
 [ 9 10 11 12]]

Sum of all elements: 78
Mean: 6.5
Maximum value: 12
Index of maximum: 11
Minimum value: 1
Index of minimum: 0
Sum along rows: [10 26 42]
Sum along columns: [15 18 21 24]
```
