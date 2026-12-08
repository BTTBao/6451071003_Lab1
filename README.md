# LAB1 - L? Th?i B?o (6451071003)

## Deliverables

- `6451071003_LAB1_BaoCao_final.docx`: filled report template with measured summaries and six real desktop screenshots showing the taskbar.
- `notebooks/`: six executed notebooks covering the assignment groups.
- `screenshots/`: original full-screen captures from the rendered, executed notebooks; no password or LMS page is included.
- `requirements.txt`: dependencies for reproducing the notebook results.

## Run the notebooks

Install the listed packages with `python -m pip install -r requirements.txt`. Open Jupyter from the project folder, then run each notebook from top to bottom. The notebooks search the project tree for the datasets.

The handout's Grocery support wording (0.01% to 0.1%) is ambiguous when passed to `mlxtend`: those literal values are fractions 0.0001 to 0.001. Apriori at 0.01% ran for over 18 minutes without finishing on this computer. The completed comparison uses support fractions 0.01, 0.02, 0.04, 0.06, 0.08 and 0.10 (1% to 10%). Confirm the intended units with the instructor.

The template asks for a separate notebook for each question. This draft groups the six questions under each major exercise into one notebook per exercise; split the cells into individual files if the instructor enforces one notebook per question.
