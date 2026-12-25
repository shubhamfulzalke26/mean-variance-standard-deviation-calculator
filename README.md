
# Mean-Variance-Standard Deviation Calculator

A Python project that uses NumPy to perform statistical calculations on a 3×3 matrix.

## Project Overview

This project accepts a list of nine numbers, converts it into a 3×3 NumPy array, and calculates statistical measures across rows, columns, and all elements.

## Features

The calculator performs the following operations:

- Mean
- Variance
- Standard Deviation
- Maximum
- Minimum
- Sum

Each calculation is performed along:
- Columns (axis 0)
- Rows (axis 1)
- Flattened matrix

## Technologies Used

- Python 3
- NumPy

## Project Structure

```text
mean-variance-standard-deviation-calculator/
│
├── mean_var_std.py
├── main.py
└── README.md
```

## Installation

Install NumPy:

```bash
pip install numpy
```

## Usage

Import the calculate function:

```python
from mean_var_std import calculate

result = calculate([0, 1, 2, 3, 4, 5, 6, 7, 8])

print(result)
```

## Example Input

```python
[0, 1, 2, 3, 4, 5, 6, 7, 8]
```

## Error Handling

If the input list contains fewer or more than nine numbers, the function raises:

```text
ValueError: List must contain nine numbers.
```

## Learning Outcomes

- Working with NumPy arrays
- Understanding array reshaping
- Understanding NumPy axes
- Performing statistical operations
- Converting NumPy arrays into Python lists

## Author

**Shubham Fulzalke**

GitHub: [@shubhamfulzalke26](https://github.com/shubhamfulzalke26)

---

Developed as part of the FreeCodeCamp Scientific Computing with Python curriculum.
