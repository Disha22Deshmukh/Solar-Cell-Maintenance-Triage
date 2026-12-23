Solar Cell Maintenance Triage
A deep learning project that analyzes electroluminescence (EL) images of
solar cells and estimates defect annotation scores. The system uses a
MobileNetV2-based regression model to classify images into Low, Medium,
or High Maintenance Priority and provides a Streamlit interface for
single-image and batch inspection.
Features
- Loads and analyzes the ELPV solar cell image dataset.
- Uses a MobileNetV2-based model to estimate defect annotation scores.
- Assigns maintenance priorities:
  - Low Priority: score below 0.30
  - Medium Priority: score from 0.30 to below 0.60
  - High Priority: score of 0.60 or above
- Evaluates model performance using MAE, MSE, RMSE, and R².
- Generates prediction reports and evaluation plots.
- Supports single-image and batch image inspection through a Streamlit
  web app.
- Allows inspection results to be downloaded as a CSV file.
Project Structure
solar_cell_project/
├── app.py
├── requirements.txt
├── models/
│   ├── best_solar_model.keras
│   └── final_solar_cell_model.keras
├── evaluation/
│   ├── actual_vs_predicted.png
│   ├── test_predictions.csv
│   ├── solar_cell_maintenance_report.csv
│   ├── batch_inspection_report.csv
│   └── project_summary.csv
└── plots/
    └── training_performance.png
The exact files in the evaluation/ and plots/ folders may vary
depending on the outputs generated during execution.
Dataset
This project uses the ELPV (Electroluminescence) dataset, which
contains grayscale electroluminescence images of photovoltaic cells and
associated defect annotation probabilities.

The dataset can be loaded in Python using:
from elpv_dataset.utils import load_dataset

images, probabilities, types = load_dataset()
Install the dataset package with:
pip install elpv-dataset
Refer to the ELPV dataset publication and its official distribution for
dataset details and usage terms.
Model
The project uses a MobileNetV2-based regression model:
- Input image size: 224 × 224 pixels
- Input channels: 3 (grayscale images are converted to RGB)
- Pretrained MobileNetV2 feature extractor
- Global average pooling and dropout
- Dense regression layers
- Sigmoid output to estimate a score between 0 and 1
The model is trained using mean squared error (MSE) loss and monitored
with mean absolute error (MAE).
Installation
Clone or download this project, then open a terminal in the project
directory.
pip install -r requirements.txt
If you are running the training notebook in Google Colab, install the
required packages in a notebook cell:
pip install elpv-dataset tensorflow scikit-learn pandas numpy matplotlib seaborn pillow streamlit
Run the Streamlit App
From the project directory, run:
streamlit run app.py
Open the local URL printed in the terminal (usually
http://localhost:8501).

Upload one or more supported image files (.png, .jpg, or .jpeg) to
view estimated scores and maintenance priorities. Batch results can be
downloaded from the app.
Evaluation Outputs
The project can generate:
- test_predictions.csv --- actual and predicted scores for test
  images.
- solar_cell_maintenance_report.csv --- maintenance priority report.
- batch_inspection_report.csv --- results from batch image
  inspection.
- project_summary.csv --- summary of project outputs and evaluation.
- actual_vs_predicted.png --- comparison of actual and predicted
  scores.
- training_performance.png --- model training performance plots.
Important Limitations
- The model estimates ELPV annotation scores. These scores are not
  calibrated probabilities of real-world field failure, physical
  damage, or power loss.
- The maintenance thresholds are illustrative project thresholds, not
  validated operational or safety limits.
- Model performance depends on the dataset, training process, and
  image quality. Real-world deployment should include validation on
  representative images from the intended solar installations.
- If images from the same solar module appear in both training and
  test sets, evaluation results may be optimistic. A module-level
  grouped split is preferable when module identifiers are available.
- The ELPV dataset is distributed under CC BY-NC-SA 4.0. Review
  the dataset license and obtain any permissions required before
  commercial use. The dataset license is separate from the license of
  this project's code.
Technologies Used
- Python
- TensorFlow / Keras
- MobileNetV2
- ELPV dataset
- NumPy and Pandas
- Scikit-learn
- Matplotlib and Seaborn
- Streamlit
- Google Colab
License and Attribution
The ELPV dataset is subject to its own CC BY-NC-SA 4.0 license and
attribution requirements. Check the dataset's official source for the
required citation and current terms.

Unless a separate license is added to this repository, no license is
specified for the project code.
Project: Solar Cell Maintenance Triage
Purpose: Educational machine learning project for solar cell image
analysis and maintenance prioritization.
