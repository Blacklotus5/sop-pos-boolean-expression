# SOP and POS Boolean Expression Solver

This is a small Python script that reads 4-variable Boolean expressions in minterm or maxterm form from a CSV file, computes both their Sum of Products (SOP) and Product of Sums (POS) forms with SymPy, and writes the results to a new CSV file.

## Contents

- `boolean-csv-csv.py` - Parses each expression, finds the complementary terms across 16 values (`A`, `B`, `C`, `D`), calls `SOPform` and `POSform` from `sympy.logic.boolalg`, and writes the output CSV.
- `problems.csv` - Sample input file containing Boolean expressions in the first column.
- `solved_expressions.csv` - Output CSV with added `SOP` and `POS` columns.
- `solved_expressions.xlsx` - Spreadsheet copy of the solved expressions.

## How It Works

1. Reads `problems.csv` using `pandas`.
2. Extracts integer indices inside the expression string with a regular expression.
3. Treats inputs containing `m` or `Σ` as minterms and computes the remaining indices as maxterms (and vice versa for inputs containing `M` or `Π`).
4. Uses `SOPform` and `POSform` to generate both simplified forms for four variables (`A`, `B`, `C`, `D`).
5. Saves the resulting table to `solved_expressions.csv` and prints it to the terminal.

## Requirements

- Python 3
- `pandas`
- `sympy`

```bash
pip install pandas sympy
```

## How to Run

Keep `problems.csv` in the same folder as the script and run:

```bash
python3 boolean-csv-csv.py
```

The output is written to `solved_expressions.csv`. To change the input or output filenames, edit `input_csv_filename` and `output_csv_filename` inside `main()`.
