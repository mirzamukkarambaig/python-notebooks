# Python Notebooks

Small data and Python experiments, one folder per notebook. Each folder has its own
README that explains the goal, the method and the result.

| Notebook | What it explores |
|---|---|
| [hashing-passwords](hashing-passwords/) | Password hashing with bcrypt, and encrypting a config file with Fernet (key derived with PBKDF2) |
| [python-libraries-comparison](python-libraries-comparison/) | Pandas vs Vaex vs Polars on common data analysis tasks |
| [file-system-comparison](file-system-comparison/) | CSV vs Pickle vs Parquet vs Feather: file size and read/write speed |
| [linear-regression](linear-regression/) | Linear regression with scikit-learn, and by hand from the correlation coefficient |

## Run

```bash
python -m venv .venv && source .venv/bin/activate
pip install jupyter pandas numpy matplotlib scipy
jupyter notebook
```

Some notebooks need extra packages (bcrypt, cryptography, scikit-learn, vaex, polars, pyarrow).
Each folder's README lists them.
