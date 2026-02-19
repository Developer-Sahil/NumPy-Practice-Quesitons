# DAY 07 - Linear Algebra

## Problem 1: Matrix Operations

**Description:**  
Create two 2x2 matrices:  
`A = [[1, 2], [3, 4]]` and `B = [[5, 6], [7, 8]]`  
Perform:
1. Element-wise multiplication
2. Matrix multiplication (dot product)
3. Matrix multiplication using @ operator
4. Transpose of matrix A

**Expected Output:**  
```
Matrix A:
[[1 2]
 [3 4]]

Matrix B:
[[5 6]
 [7 8]]

Element-wise multiplication:
[[ 5 12]
 [21 32]]

Matrix multiplication (dot):
[[19 22]
 [43 50]]

Matrix multiplication (@):
[[19 22]
 [43 50]]

Transpose of A:
[[1 3]
 [2 4]]
```

---

## Problem 2: Determinant and Inverse

**Description:**  
Create a 3x3 matrix:  
`matrix = [[1, 2, 3], [0, 1, 4], [5, 6, 0]]`  
Calculate and print:
1. Determinant of the matrix
2. Inverse of the matrix
3. Verify that matrix × inverse = Identity matrix

**Input:**  
```python
matrix = np.array([[1, 2, 3], [0, 1, 4], [5, 6, 0]])
```

**Expected Output:**  
```
Matrix:
[[1 2 3]
 [0 1 4]
 [5 6 0]]

Determinant: 1.0

Inverse:
[[-24.  18.   5.]
 [ 20. -15.  -4.]
 [ -5.   4.   1.]]

Matrix × Inverse (Identity):
[[1. 0. 0.]
 [0. 1. 0.]
 [0. 0. 1.]]
```

---

## Problem 3: Eigenvalues and Eigenvectors

**Description:**  
Create a symmetric matrix:  
`matrix = [[4, 2], [2, 3]]`  
Calculate and print:
1. Eigenvalues
2. Eigenvectors
3. Verify that A × v = λ × v for the first eigenvalue/eigenvector pair

**Input:**  
```python
matrix = np.array([[4, 2], [2, 3]])
```

**Expected Output:**  
```
Matrix:
[[4 2]
 [2 3]]

Eigenvalues: [5.37228132 1.62771868]

Eigenvectors:
[[ 0.81741556 -0.57604844]
 [ 0.57604844  0.81741556]]

Verification for first eigen-pair:
A × v1 = [ 4.39230485  3.09506815]
λ1 × v1 = [ 4.39230485  3.09506815]
Match: True
```
