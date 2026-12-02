# Advanced Programming using Python: Solved Notebooks

Fully worked, runnable Jupyter notebooks for **25CSA632: Advanced Programming using Python** (MCA). Each question is followed by an explanation, working code and its output.

## Contents

| Notebook | Description | Questions |
|---|---|---|
| [`CT1_Python_Questions_with_Solutions.ipynb`](CT1_Python_Questions_with_Solutions.ipynb) | Class Test 1, Sets 1–10 | 70 (10 sets × 7) |
| [`ExceptionHandling_Assign_3_Solutions.ipynb`](ExceptionHandling_Assign_3_Solutions.ipynb) | Assignment 3, Exception Handling | 3 scenarios |

## Topics covered

**Class Test 1**
- Variables, operators, conditional expressions, `if / elif / else`
- Loops: `for`, `while`, `break`, `continue`, `pass`, `for-else`, nested loops
- Functions: default, `*args`, `**kwargs`, `lambda`, `map`, `filter`, `reduce`
- Recursion and tail recursion, variable scope (local vs global)
- `match-case` statements
- File handling: `open()`, `with`, read/write/append modes, file pointer (`tell`, `read(n)`)
- Modules and packages: `import`, `from ... import`, `__init__.py`, `random`, `statistics`

**Assignment 3: Exception Handling**

| Scenario | Concepts |
|---|---|
| 1. Student Marks Management System | `assert`, `ValueError`, custom exception `InvalidMarksError`, `try / except / finally`, file storage, loop |
| 2. Smart Industrial Monitoring (NumPy) | `isdigit()` validation, `ValueError`, `IndexError`, `np.insert` |
| 3. Precious Metal Loan Management | missing-argument `TypeError`, `ValueError`, `try / except / else / finally` |

## Requirements

- Python **3.10+** (needed for `match-case`)
- Jupyter (JupyterLab, Notebook, VS Code or Google Colab)
- NumPy (only for the Exception Handling notebook)

```bash
pip install notebook numpy
```

## How to run

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
jupyter notebook
```

Open a notebook and choose **Run → Run All Cells**. Outputs are already saved in the files, so you can also read them straight on GitHub without running anything.

## Notes

- **Simulated input:** questions that use `input()` run with sample values so each notebook executes without stopping. The real interactive version is shown in comments, and in the Exception Handling notebook you can call `main()` with no arguments to use the keyboard.
- **Generated files:** running the notebooks creates helper files and folders in the working directory (`result.py`, `data.txt`, `students.txt`, `message.txt`, `student_records.txt`, `marks_result.txt`, `college/`, `university/`, and so on). Add the following to a `.gitignore` to keep them out of the repository:
  ```gitignore
  result.py
  *.txt
  college/
  university/
  __pycache__/
  .ipynb_checkpoints/
  ```
- **Assumed values:** the question papers do not give some numbers, so the solutions assume them and say so in the notebooks:
  - Electricity bill rates (CT1, Set 3 Q6): Domestic ₹3, Commercial ₹6, Heavy Load ₹8.5 per unit above 120 units
  - Salary components (CT1, Set 9 Q7): DA 20%, HRA 10%, GST 18% of gross
  - Metal loan interest rates (Assignment 3, Scenario 3): Gold 12 / 10.5 / 9 %, Silver 14 / 13 / 12 %, Platinum 9.5 / 9 / 8.5 % per annum, using simple interest

  Adjust them to match your course requirements.

## Repository structure

```
.
├── CT1_Python_Questions_with_Solutions.ipynb
├── ExceptionHandling_Assign_3_Solutions.ipynb
├── README.md
└── .gitignore
```

## Disclaimer

These notebooks are for learning and revision. Try each question yourself before reading the solution, and follow your institution's academic integrity rules before reusing any of this work in a submission.
