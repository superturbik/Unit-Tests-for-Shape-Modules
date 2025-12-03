# Unit Tests for Shape Modules

## Author
*Kaparov Igor Sergeevich M3107*

## Description
This repository contains unit tests for files `circle.py `, `square.py `and `triangle.py `.  
The tests check the correctness of the area and perimeter calculation functions for various shapes.

## Test plan

### 1. Testing goals and Objectives
- **Goal:** Checking the correctness of calculations of area and perimeter for circles, squares and triangles.  
- **Tasks:**
- Checking the 'area` and `perimeter` functions for correct results at standard and extreme values.
  - Checking the operation with zero values.
  - Verification of working with positive numbers.

### 2. Description of the tested product
- Files: `circle.py `, `square.py `, `triangle.py `.
- Functions:
  - `circle.area(r)` and `circle.perimeter(r)`
  - `square.area(a)` and `square.perimeter(a)`
  - `triangle.area(a, h)` and `triangle.perimeter(a, b, c)`
- All functions return numeric values.

### 3. Testing Area
- Main module: area and perimeter calculation functions.
- Input data: zeros and positive numbers.
- Output data: expected calculation results.

### 4. Testing Strategy
- **Method:** Unit testing using Python `unittest'.
- **Types of testing:** Functional tests to verify mathematical calculations.
- **Approach:** Each test class checks one shape (Circle, Square, Triangle). In each class, several scenarios are tested: zero value, positive numbers.

### 5. Acceptance criteria
- All tests must be run successfully without errors.
- The results of the functions must match the expected mathematical calculations.

### 6. Expected results
- When running tests through unittest` the number of completed and failed tests is displayed.
- In case of an error, detailed information about the discrepancy is displayed.