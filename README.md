# Maths Operations Package

A simple Python package that provides basic and advanced arithmetic operations.

## Features

- Addition
- Subtraction
- Multiplication
- Division, with zero-divisor validation
- A package-level welcome function

## Project Structure

```text
packages/
├── RunCalculate.py
└── maths_ops/
    ├── __init__.py
    ├── calculate.py
    ├── basic/
    │   ├── add.py
    │   └── sub.py
    └── advance/
        ├── mul.py
        └── div.py
```

## Requirements

- Python 3

No third-party packages are required.

## Run the Example

From the project directory, run:

```powershell
python RunCalculate.py
```

The example prints the welcome message and the results of addition, subtraction, multiplication, and division.

## Usage

Import operations from `maths_ops`:

```python
from maths_ops import add, sub, mul, div, calculate

calculate()

print(add(5, 3))          # 8
print(sub(10, 4))         # 6
print(mul(4, 2))          # 8
print(div(10, 2))         # 5.0
```

### Division by Zero

`div(a, b)` raises `ValueError` when `b` is zero:

```python
div(10, 0)  # Raises ValueError: cannot divide by zero
```
