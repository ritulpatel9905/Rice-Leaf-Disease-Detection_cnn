# Rice Leaf Disease Detection — PRCP-1001

## Project overview
This project explores rice leaf disease classification using image preprocessing, exploratory data analysis, classical machine-learning models, and a small CNN with data augmentation.

## Dataset
The supplied dataset is organized into three classes:
- Bacterial leaf blight
- Brown spot
- Leaf smut

The supplied archive contains 119 readable images (40, 40, and 39 respectively). The problem statement refers to 120 images / 40 per class and mentions Leaf Blast in its task description; the actual supplied image folders use Leaf smut. The notebook documents this discrepancy and follows the labels in the supplied dataset.

## Project files
- `Rice_Leaf_Disease_PRCP1001_Submission.ipynb` — main notebook with saved outputs and embedded visualizations.
- `Data/` — supplied image dataset, organized by class.
- `submission_outputs/` — saved model and evaluation summaries generated during the project.
- `requirements.txt` — Python package requirements.

## Run locally
1. Extract this project folder.
2. Open a terminal in this folder and install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Launch Jupyter:
   ```bash
   jupyter notebook
   ```
4. Open `Rice_Leaf_Disease_PRCP1001_Submission.ipynb`.

The notebook contains saved outputs for review. Re-running all training cells may take longer and will regenerate model artifacts. The CNN implementation uses PyTorch; classical models use scikit-learn.

## Evaluation note
The dataset is small, so reported test scores should be interpreted cautiously. They are not a guarantee of performance on new farms, cameras, or field conditions.
