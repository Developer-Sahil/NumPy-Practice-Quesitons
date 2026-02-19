# DAY 02 - Array Indexing & Slicing

## Problem 1: Basic Indexing

**Description:**  
Create a 1D array with values [5, 10, 15, 20, 25, 30, 35, 40]. Access and print:
1. The first element
2. The last element
3. The element at index 4
4. Elements from index 2 to 5 (inclusive of 2, exclusive of 5)

**Input:**  
```python
arr = np.array([5, 10, 15, 20, 25, 30, 35, 40])
```

**Expected Output:**  
```
First element: 5
Last element: 40
Element at index 4: 25
Elements from index 2 to 5: [15 20 25]
```

---

## Problem 2: 2D Array Slicing

**Description:**  
Create a 2D array with shape (4, 5) containing numbers from 1 to 20. Extract and print:
1. The entire second row
2. The entire third column
3. A 2x2 sub-array from rows 1-2 and columns 2-3
4. All elements in the first two rows and last two columns

**Input:**  
```python
arr = np.arange(1, 21).reshape(4, 5)
```

**Expected Output:**  
```
Original array:
[[ 1  2  3  4  5]
 [ 6  7  8  9 10]
 [11 12 13 14 15]
 [16 17 18 19 20]]

Second row: [ 6  7  8  9 10]

Third column: [ 3  8 13 18]

2x2 sub-array:
[[ 8  9]
 [13 14]]

First two rows, last two columns:
[[ 4  5]
 [ 9 10]]
```

---

## Problem 3: Boolean Indexing

**Description:**  
Create an array with values [12, 5, 18, 3, 25, 9, 30, 7]. Use boolean indexing to:
1. Extract all elements greater than 10
2. Extract all even numbers
3. Replace all values less than 10 with -1

**Input:**  
```python
arr = np.array([12, 5, 18, 3, 25, 9, 30, 7])
```

**Expected Output:**  
```
Original array: [12  5 18  3 25  9 30  7]
Elements > 10: [12 18 25 30]
Even numbers: [12 18 30]
After replacing values < 10 with -1: [12 -1 18 -1 25 -1 30 -1]
```
