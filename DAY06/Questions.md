# DAY 06 - Broadcasting & Advanced Indexing

## Problem 1: Broadcasting Basics

**Description:**  
Create a 2D array with shape (3, 4) containing values from 1 to 12. Perform:
1. Add a 1D array [10, 20, 30, 40] to each row
2. Multiply each column by a 1D array [2, 3, 4] (reshape needed)
3. Add 100 to the entire array (scalar broadcasting)

**Input:**  
```python
arr = np.arange(1, 13).reshape(3, 4)
add_arr = np.array([10, 20, 30, 40])
mult_arr = np.array([2, 3, 4])
```

**Expected Output:**  
```
Original array:
[[ 1  2  3  4]
 [ 5  6  7  8]
 [ 9 10 11 12]]

Add [10, 20, 30, 40] to each row:
[[11 22 33 44]
 [15 26 37 48]
 [19 30 41 52]]

Multiply columns by [2, 3, 4]:
[[ 2  4  6  8]
 [15 18 21 24]
 [36 40 44 48]]

Add 100 to all:
[[101 102 103 104]
 [105 106 107 108]
 [109 110 111 112]]
```

---

## Problem 2: Fancy Indexing

**Description:**  
Create an array with values [10, 20, 30, 40, 50, 60, 70, 80]. Use fancy indexing to:
1. Access elements at indices [1, 3, 5]
2. Access elements at indices [7, 2, 0, 4]
3. Create a 2D index array [[0, 1], [2, 3]] and access those positions

**Input:**  
```python
arr = np.array([10, 20, 30, 40, 50, 60, 70, 80])
```

**Expected Output:**  
```
Original array: [10 20 30 40 50 60 70 80]
Elements at [1, 3, 5]: [20 40 60]
Elements at [7, 2, 0, 4]: [80 30 10 50]
2D fancy indexing: [[10 20] [30 40]]
```

---

## Problem 3: Where and Select

**Description:**  
Create an array with values [-5, 3, -2, 8, -1, 7, 0, 4]. Use NumPy functions to:
1. Use `np.where()` to replace negative values with 0
2. Use `np.where()` to create labels: 'negative', 'zero', 'positive'
3. Use `np.select()` to categorize numbers: '<0' as 'Negative', '0' as 'Zero', '>0' as 'Positive'

**Input:**  
```python
arr = np.array([-5, 3, -2, 8, -1, 7, 0, 4])
```

**Expected Output:**  
```
Original array: [-5  3 -2  8 -1  7  0  4]

Replace negatives with 0: [0 3 0 8 0 7 0 4]

Labels: ['negative' 'positive' 'negative' 'positive' 'negative' 'positive' 'zero' 'positive']

Categories: ['Negative' 'Positive' 'Negative' 'Positive' 'Negative' 'Positive' 'Zero' 'Positive']
```
