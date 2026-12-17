# Test with Actions

<img src="https://octodex.github.com/images/Professortocat_v2.png" align="right" height="200px" />

This repository contains a GitHub Skills exercise for testing Python code with GitHub Actions.

## Continuous integration

Pull requests targeting `main` run two workflows:

- **Python package**: lints the project and runs the pytest suite across Python 3.10, 3.11, and 3.13.
- **Python Coverage**: runs pytest with coverage and requires at least 90% coverage for `src`.

The `main` branch is protected by a ruleset that requires the `python-coverage` check to pass.

## Run locally

Create a virtual environment, install dependencies, and run the test suite:

```bash
python -m venv .venv/calculations
source .venv/calculations/bin/activate
pip install -r requirements.txt
pip install pytest coverage pytest-cov
pytest --cov=src --verbose
```

The suite covers circle area calculations and Fibonacci number calculations, including invalid negative inputs.

---

&copy; 2025 GitHub &bull; [Code of Conduct](https://www.contributor-covenant.org/version/2/1/code_of_conduct/code_of_conduct.md) &bull; [MIT License](https://gh.io/mit)

