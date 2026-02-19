# DAY 10 - Advanced Applications & Integration

## Problem 1: Structured Arrays

**Description:**  
Create a structured array to store employee data with fields: name (string), age (int), salary (float). Store data for 4 employees and perform:
1. Access all names
2. Access all salaries
3. Find employees with salary > 60000
4. Calculate average age

**Input:**  
```python
employees = [
    ('Alice', 28, 55000.0),
    ('Bob', 35, 72000.0),
    ('Charlie', 42, 68000.0),
    ('Diana', 31, 58000.0)
]
```

**Expected Output:**  
```
Structured array:
[('Alice', 28, 55000.) ('Bob', 35, 72000.) ('Charlie', 42, 68000.)
 ('Diana', 31, 58000.)]

All names: ['Alice' 'Bob' 'Charlie' 'Diana']
All salaries: [55000. 72000. 68000. 58000.]

Employees with salary > 60000:
[('Bob', 35, 72000.) ('Charlie', 42, 68000.)]

Average age: 34.0
```

---

## Problem 2: Image Processing Simulation

**Description:**  
Create a 5x5 grayscale "image" (2D array) with random values between 0 and 255. Perform:
1. Apply a simple averaging filter (3x3 blur) to the center pixel
2. Normalize the image to range [0, 1]
3. Threshold the image (values > 0.5 become 1, others become 0)
4. Calculate histogram bins for intensity values

**Expected Output:**  
```
Original image (5x5):
[[123. 214.  87. 156. 198.]
 [ 45. 189. 234. 112.  67.]
 [178. 145. 167. 203.  91.]
 [ 98. 221.  76. 138. 185.]
 [156.  82. 194. 129. 147.]]

Center pixel (2,2) value: 167.0
Average of 3x3 neighborhood: 167.89

Normalized image (0-1):
[[0.48 0.84 0.34 0.61 0.78]
 [0.18 0.74 0.92 0.44 0.26]
 [0.70 0.57 0.65 0.80 0.36]
 [0.38 0.87 0.30 0.54 0.73]
 [0.61 0.32 0.76 0.51 0.58]]

Thresholded image:
[[0 1 0 1 1]
 [0 1 1 0 0]
 [1 1 1 1 0]
 [0 1 0 1 1]
 [1 0 1 1 1]]

Histogram (4 bins):
Bins: [  0.  64. 128. 192. 256.]
Counts: [ 3  6  9  7]
```

---

## Problem 3: Time Series Data Analysis

**Description:**  
Create a time series of 30 days of temperature data with some random variation. Perform:
1. Calculate 7-day moving average
2. Find dates where temperature exceeds mean + 1 standard deviation
3. Calculate day-over-day change
4. Detect anomalies (values beyond 2 standard deviations)

**Input:**  
```python
# Base temperature with random variation
np.random.seed(42)
base_temp = 20
temperatures = base_temp + np.random.normal(0, 3, 30)
```

**Expected Output:**  
```
Temperature data (30 days):
[21.49 19.62 22.65 24.27 18.27 16.73 21.28 20.39 18.67 22.30 
 19.96 21.86 20.18 23.03 19.85 22.44 18.42 21.27 19.81 23.11
 20.74 19.32 22.88 18.95 21.48 19.67 20.83 22.15 19.28 21.72]

7-day moving average:
[  nan   nan   nan   nan   nan   nan 20.66 20.59 20.74 20.50
 20.36 20.38 20.66 20.81 20.96 21.12 20.70 20.90 20.58 20.87
 20.72 20.95 20.76 20.90 20.47 20.43 20.45 20.60 20.31 20.56]

Mean temperature: 20.62
Std deviation: 1.82
Days exceeding mean + 1*std: [3, 9, 13, 15, 19, 22, 27]

Day-over-day change:
[-1.87  3.03  1.62 -5.99 -1.54  4.55 -0.88 -1.72  3.63 -2.34
  1.90 -1.68  2.85 -3.18  2.59 -4.02  2.85 -1.46  3.30 -2.36
 -1.42  3.56 -3.93  2.53 -1.81  1.16  1.32 -2.87  2.44]

Anomalies detected at days: []
(All values within 2 standard deviations)
```
