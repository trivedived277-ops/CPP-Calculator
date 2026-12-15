# C++ Calculator

A menu-driven console calculator written in C-style C++. Supports addition, subtraction, multiplication, division, decimal numbers, repeated calculations, invalid numeric menu choice handling, and division-by-zero prevention.

## Run locally

Requires a C++ compiler such as g++.

```bash
g++ CalC.cpp -o calculator
```

On Windows PowerShell, run `./calculator.exe`. On Linux/macOS, run `./calculator`.

Choose 1–4 to calculate or 5 to exit. Enter two numbers separated by a space. Results are displayed to two decimal places.

## Known limitation

The original source does not validate failed `scanf` conversions for non-numeric input.
