# DAY 01 - NumPy Basics: Array Creation & Properties

## Problem 1: Create and Inspect Arrays

**Description:**  
Create a NumPy array from a Python list containing the numbers [10, 20, 30, 40, 50]. Then print the array, its shape, size, data type, and number of dimensions.

**Input:**  
```python
my_list = [10, 20, 30, 40, 50]
```

**Expected Output:**  
```
Array: [10 20 30 40 50]
Shape: (5,)
Size: 5
Data type: int64 (or int32 depending on system)
Dimensions: 1
```

---

## Problem 2: Create Arrays with Different Methods

**Description:**  
Create the following NumPy arrays:
1. An array of zeros with shape (3, 4)
2. An array of ones with shape (2, 5)
3. An array with values from 0 to 9 using `arange()`
4. An array with 5 evenly spaced values between 0 and 1 using `linspace()`

**Expected Output:**  
```
Zeros array:
[[0. 0. 0. 0.]
 [0. 0. 0. 0.]
 [0. 0. 0. 0.]]

Ones array:
[[1. 1. 1. 1. 1.]
 [1. 1. 1. 1. 1.]]

Arange array: [0 1 2 3 4 5 6 7 8 9]

Linspace array: [0.   0.25 0.5  0.75 1.  ]
```

---

## Problem 3: Array Reshaping

**Description:**  
Create a 1D array with values from 1 to 12 using `arange()`. Then reshape it into:
1. A 2D array with shape (3, 4)
2. A 2D array with shape (4, 3)
3. A 3D array with shape (2, 2, 3)

**Input:**  
```python
arr = np.arange(1, 13)
```

**Expected Output:**  
```
Original array: [ 1  2  3  4  5  6  7  8  9 10 11 12]

Reshaped to (3, 4):
[[ 1  2  3  4]
 [ 5  6  7  8]
 [ 9 10 11 12]]

Reshaped to (4, 3):
[[ 1  2  3]
 [ 4  5  6]
 [ 7  8  9]
 [10 11 12]]

Reshaped to (2, 2, 3):
[[[ 1  2  3]
  [ 4  5  6]]

 [[ 7  8  9]
  [10 11 12]]]
```
