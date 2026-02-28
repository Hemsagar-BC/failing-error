# Calculator

A simple Python calculator with validation and utility helpers.

## Project Structure

```
src/
  calculator.py   - Core arithmetic operations
  validator.py    - Input validation
  utils.py        - Formatting and parsing helpers
tests/
  test_calculator.py - Unit tests
```

## Usage

```python
from src.calculator import add, subtract, multiply, divide

add(2, 3)       # 5
divide(10, 3)   # 3.333...
```

## Running Tests

```bash
pip install -r requirements.txt
pytest
```
