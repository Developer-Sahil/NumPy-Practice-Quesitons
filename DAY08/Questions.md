# DAY 08 - File I/O & Data Handling

## Problem 1: Saving and Loading Arrays

**Description:**  
Create an array with values from 1 to 20 reshaped to (4, 5). Perform:
1. Save the array to a binary file using `np.save()`
2. Load the array back from the file
3. Save the array to a text file using `np.savetxt()`
4. Load from the text file using `np.loadtxt()`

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

Saved to 'array.npy'
Loaded from binary file:
[[ 1  2  3  4  5]
 [ 6  7  8  9 10]
 [11 12 13 14 15]
 [16 17 18 19 20]]

Saved to 'array.txt'
Loaded from text file:
[[ 1.  2.  3.  4.  5.]
 [ 6.  7.  8.  9. 10.]
 [11. 12. 13. 14. 15.]
 [16. 17. 18. 19. 20.]]
```

---

## Problem 2: Working with CSV Files

**Description:**  
Create a 2D array representing student data with columns [ID, Math_Score, Science_Score]:
```
[[101, 85, 90],
 [102, 78, 88],
 [103, 92, 85],
 [104, 88, 95]]
```
Perform:
1. Save to CSV with custom delimiter ','
2. Load from CSV
3. Calculate average score for each student
4. Find the student with the highest total score

**Expected Output:**  
```
Student data:
[[101  85  90]
 [102  78  88]
 [103  92  85]
 [104  88  95]]

Saved to 'students.csv'
Loaded from CSV:
[[101.  85.  90.]
 [102.  78.  88.]
 [103.  92.  85.]
 [104.  88.  95.]]

Student with highest total: ID=104, Total=183
```

---

## Problem 3: Multiple Arrays Storage

**Description:**  
Create three arrays:
- `temperatures = [22.5, 23.1, 21.8, 24.3, 22.9]`
- `humidity = [65, 70, 68, 72, 69]`
- `wind_speed = [10.5, 12.3, 9.8, 11.2, 10.8]`

Perform:
1. Save all three arrays to a single `.npz` file
2. Load the file and access each array by name
3. Calculate the mean of each measurement

**Expected Output:**  
```
Temperatures: [22.5 23.1 21.8 24.3 22.9]
Humidity: [65 70 68 72 69]
Wind Speed: [10.5 12.3  9.8 11.2 10.8]

Saved to 'weather_data.npz'

Loaded arrays:
Temperatures: [22.5 23.1 21.8 24.3 22.9]
Humidity: [65 70 68 72 69]
Wind Speed: [10.5 12.3  9.8 11.2 10.8]

Means:
Average Temperature: 22.92
Average Humidity: 68.8
Average Wind Speed: 10.92
```
