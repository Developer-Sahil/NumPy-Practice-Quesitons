# DAY 04 - Array Manipulation

## Problem 1: Concatenation and Stacking

**Description:**  
Create two arrays: `arr1 = [[1, 2], [3, 4]]` and `arr2 = [[5, 6], [7, 8]]`. Perform:
1. Vertical stacking (vstack)
2. Horizontal stacking (hstack)
3. Concatenate along axis 0
4. Concatenate along axis 1

**Expected Output:**  
```
arr1:
[[1 2]
 [3 4]]

arr2:
[[5 6]
 [7 8]]

Vertical stack:
[[1 2]
 [3 4]
 [5 6]
 [7 8]]

Horizontal stack:
[[1 2 5 6]
 [3 4 7 8]]

Concatenate axis=0:
[[1 2]
 [3 4]
 [5 6]
 [7 8]]

Concatenate axis=1:
[[1 2 5 6]
 [3 4 7 8]]
```

---

## Problem 2: Splitting Arrays

**Description:**  
Create an array with values from 1 to 12. Split it into:
1. 3 equal parts using `split()`
2. Split at positions 3 and 7 using `split()`
3. Create a 2D array (3x4) and split it into 3 equal parts along axis 0

**Input:**  
```python
arr = np.arange(1, 13)
```

**Expected Output:**  
```
Original array: [ 1  2  3  4  5  6  7  8  9 10 11 12]

Split into 3 equal parts:
[array([1, 2, 3, 4]), array([5, 6, 7, 8]), array([ 9, 10, 11, 12])]

Split at positions [3, 7]:
[array([1, 2, 3]), array([4, 5, 6, 7]), array([ 8,  9, 10, 11, 12])]

2D array:
[[ 1  2  3  4]
 [ 5  6  7  8]
 [ 9 10 11 12]]

Split along axis 0:
[array([[1, 2, 3, 4]]), array([[5, 6, 7, 8]]), array([[ 9, 10, 11, 12]])]
```

---

## Problem 3: Flattening and Transposing

**Description:**  
Create a 2D array with shape (3, 4) containing values from 1 to 12. Perform:
1. Flatten the array (convert to 1D)
2. Ravel the array
3. Transpose the array
4. Swap axes

**Input:**  
```python
arr = np.arange(1, 13).reshape(3, 4)
```

**Expected Output:**  
```
Original array:
[[ 1  2  3  4]
 [ 5  6  7  8]
 [ 9 10 11 12]]

Flattened: [ 1  2  3  4  5  6  7  8  9 10 11 12]

Raveled: [ 1  2  3  4  5  6  7  8  9 10 11 12]

Transposed:
[[ 1  5  9]
 [ 2  6 10]
 [ 3  7 11]
 [ 4  8 12]]

Swapped axes (same as transpose):
[[ 1  5  9]
 [ 2  6 10]
 [ 3  7 11]
 [ 4  8 12]]
```
