# Python Notebooks

Small data and Python experiments, one folder per notebook. Each folder has its own
README that explains the goal, the method and the result.

| Notebook | What it explores |
|---|---|
| [hashing-passwords](hashing-passwords/) | Password hashing with bcrypt, plus file encryption with Fernet and RSA |
| [python-libraries-comparison](python-libraries-comparison/) | Pandas vs Vaex vs Polars on common data analysis tasks |
| [file-system-comparison](file-system-comparison/) | CSV vs Pickle vs Parquet vs Feather: file size and read/write speed |
| [linear-regression](linear-regression/) | Simple linear regression from scratch, checked against SciPy |

## Run

```bash
python -m venv .venv && source .venv/bin/activate
pip install jupyter pandas numpy matplotlib scipy
jupyter notebook
```

Some notebooks need extra packages (bcrypt, cryptography, vaex, polars, pyarrow).
Each folder's README lists them.
