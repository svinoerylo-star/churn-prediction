# Repository Guidelines

## Working With the Student

- Communicate in Russian and explain the reasoning behind technical decisions. Give one concrete task at a time and offer syntax hints in stages. Let the student implement learning exercises.
- Get explicit authorization before editing code or installing dependencies. Treat proposed experiments as discussion items until the student asks to implement them.
- Start by reading `PROJECT.md` and `PROGRESS.md`, then inspect the relevant notebook to confirm the current state. Record durable decisions in `PROJECT.md` and completed work, results, limitations, and next steps in `PROGRESS.md`.

## Project Structure

- `telco_churn.ipynb` is the active notebook for the IBM Telco Customer Churn dataset. It reads `data/Telco_customer_churn.xlsx` from the `Telco_Churn` sheet.
- `data.ipynb` is the completed Kaggle churn analysis and dataset-shift investigation. It reads the training and testing CSVs listed in `README.md` from the repository root.

Keep datasets and notebook checkpoints out of Git. Discuss any expansion into deployment, APIs, Docker, cloud infrastructure, or MLOps before adding it.

## Local Development

From the repository root, create and activate a Python environment, then install the notebook dependencies and launch JupyterLab.

```sh
python -m pip install jupyterlab pandas numpy scikit-learn matplotlib openpyxl
jupyter lab
```

Place the dataset at the path above and open the notebook with the Python 3 kernel.

## Coding Style and Naming

Use four spaces for Python indentation and descriptive `snake_case` names for new variables and helpers. Preserve dataset column spellings when selecting fields. Group imports near the top and use short Markdown headings to explain each analysis step. Keep cells focused so readers can follow them in order.

## Validation

The repository has no automated test suite or coverage target. After changing a notebook, restart the kernel and run all cells from top to bottom. Check the affected outputs, such as dataset shape, missing-value counts, class balance, or model metrics. Keep preprocessing fitted on training rows and record split settings when comparing experiments. Use the Kaggle testing file for diagnostics only, since it already informed feature decisions.

## Commits and Pull Requests

Recent commits use short, descriptive subjects, such as `Churn EDA: train/test shift analysis on Kaggle dataset`. In a pull request, name the affected notebook, explain the change, and report how you validated it. Include changed metrics or plots when they help reviewers and link a tracked issue when one exists.
