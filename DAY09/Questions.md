# DAY 09 - Performance & Memory Optimization

## Problem 1: View vs Copy

**Description:**  
Create an array with values from 1 to 10. Perform:
1. Create a view of the array using slicing
2. Create a copy of the array using `.copy()`
3. Modify the view and observe changes in original
4. Modify the copy and observe no changes in original
5. Check if arrays share memory using `np.shares_memory()`

**Input:**  
```python
arr = np.arange(1, 11)
```

**Expected Output:**  
```
Original array: [ 1  2  3  4  5  6  7  8  9 10]

View created: [ 1  2  3  4  5  6  7  8  9 10]
After modifying view (view[0] = 999):
View: [999   2   3   4   5   6   7   8   9  10]
Original: [999   2   3   4   5   6   7   8   9  10]

Copy created: [999   2   3   4   5   6   7   8   9  10]
After modifying copy (copy[0] = 111):
Copy: [111   2   3   4   5   6   7   8   9  10]
Original: [999   2   3   4   5   6   7   8   9  10]

Shares memory (view): True
Shares memory (copy): False
```

---

## Problem 2: Memory Layout and Strides

**Description:**  
Create a 2D array with shape (3, 4) containing values from 1 to 12. Investigate:
1. Check if array is C-contiguous
2. Check if array is F-contiguous (Fortran-style)
3. Print the strides
4. Create a Fortran-ordered array and compare strides
5. Print memory size in bytes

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

C-contiguous: True
F-contiguous: False
Strides: (32, 8)
Memory size: 96 bytes

Fortran-ordered array:
[[ 1  2  3  4]
 [ 5  6  7  8]
 [ 9 10 11 12]]
F-contiguous: True
Strides: (8, 24)
```

---

## Problem 3: Vectorization Performance

**Description:**  
Create an array of 1 million random integers between 1 and 100. Compare the performance of:
1. Python loop to square all elements
2. NumPy vectorized operation to square all elements
3. Measure and compare execution time for both methods

**Pseudocode for timing:**  
```python
import time
arr = np.random.randint(1, 100, size=1000000)

# Method 1: Python loop
start = time.time()
result1 = [x**2 for x in arr]
loop_time = time.time() - start

# Method 2: NumPy vectorized
start = time.time()
result2 = arr**2
vector_time = time.time() - start
```

**Expected Output:**  
```
Array size: 1000000

Python loop time: 0.234 seconds
NumPy vectorized time: 0.003 seconds

Speedup: 78.0x faster with NumPy

First 5 elements (loop): [4, 3025, 1764, 3721, 289]
First 5 elements (vectorized): [4, 3025, 1764, 3721, 289]
Results match: True
```
