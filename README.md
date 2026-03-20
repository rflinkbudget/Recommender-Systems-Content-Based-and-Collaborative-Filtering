Executed MovieLens recommender-systems assignment submission, organized as a clean notebook-plus-module project for easier maintenance and GitHub presentation.


- `recommender_systems_assignment_solution.ipynb`: the main notebook with all tasks, outputs, plots, and interpretations.
- `full_dataset_solution.py`: reusable implementation layer that keeps model-building logic out of the notebook.
- `data/`: local storage for the downloaded MovieLens dataset.


The notebook keeps the original assignment scope and walks through:

1. TF-IDF content-based recommendation
2. User-profile content recommendation
3. User-based collaborative filtering
4. Item-based collaborative filtering
5. Manual SVD
6. Surprise SVD
7. Hybrid recommendation
8. Neural recommender
9. Reinforcement-learning recommender
10. Feature-based explanations
11. Neighborhood-based explanations
12. LIME-based neural explanations
13. Final explainability and model comparison

## Dataset Strategy

The workflow loads the full MovieLens `ml-latest` dataset first, then constructs a denser evaluation core for the more expensive models. This keeps the notebook faithful to the assignment context while remaining practical to execute end to end on a normal machine.

The raw downloaded dataset is not committed to Git because of its size. Running the notebook recreates it locally when needed.

## Running The Notebook

Install the required packages:

```bash
pip install -r requirements.txt
```

Then open and run:

```bash
jupyter notebook recommender_systems_assignment_solution.ipynb
```

## GitHub Notes

- The notebook is saved with outputs for review.
- The Python module mirrors the notebook tasks so code changes are easier to track.
- Charts are generated with plain `matplotlib`, so there is one less plotting dependency to manage.
- Large data files are kept out of version control through `.gitignore`.
