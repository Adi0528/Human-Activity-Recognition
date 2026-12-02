
# Human Activity Recognition Using Machine Learning

## Project Overview

This project develops a machine learning framework to classify human physical activities using smartphone accelerometer and gyroscope data. Four supervised learning algorithms are evaluated to identify their effectiveness in recognizing activities across previously unseen participants.

Developed as part of my Master of Science in Data Science capstone at the University at Buffalo.

## Dataset

The project uses the UCI Human Activity Recognition Using Smartphones dataset.

- 10,299 observations
- 561 engineered features
- 30 participants
- 7,352 training samples
- 2,947 independent testing samples

### Activity Classes

- Walking
- Walking Upstairs
- Walking Downstairs
- Sitting
- Standing
- Laying

[Dataset Source](https://archive.ics.uci.edu/dataset/240/human+activity+recognition+using+smartphones)

## Technologies Used

- Python
- NumPy
- Pandas
- Scikit-learn
- XGBoost
- Matplotlib
- Jupyter Notebook
- Google Colab

## Project Methodology

1. Data loading and quality validation
2. Exploratory data analysis
3. Feature standardization
4. Principal Component Analysis (PCA)
5. Machine learning model development
6. Five-fold participant-based cross-validation
7. Logistic Regression hyperparameter optimization
8. Independent test evaluation
9. Confusion matrix and misclassification analysis
10. Participant-level performance analysis

## Model Performance

| Model | Test Accuracy | Macro F1 Score |
|---|---:|---:|
| Support Vector Machine | 95.49% | 95.40% |
| Logistic Regression | 94.98% | 95.00% |
| XGBoost | 94.47% | 94.39% |
| Random Forest | 92.57% | 92.38% |

## Key Findings

- SVM achieved the highest independent test accuracy of 95.49%, correctly classifying 2,814 out of 2,947 observations.
- XGBoost achieved the highest cross-validation macro F1 score of 93.64%.
- PCA demonstrated that 102 principal components retained 95% of the original variance, representing an 81.82% potential reduction in dimensionality.
- Participant-based cross-validation prevented participant overlap between training and validation folds.
- Sitting and standing were the most frequently confused activities.
- Logistic Regression demonstrated competitive performance despite its comparatively simple architecture.

## Repository Contents

- `Human_Activity_Recognition_Capstone.ipynb`: Complete machine learning implementation, analysis, visualizations and experimental results.
- `README.md`: Project documentation.

## Getting Started

1. Download or clone this repository.
2. Download the dataset from the UCI Machine Learning Repository.
3. Install the required Python libraries.
4. Open the notebook using Jupyter Notebook or Google Colab.
5. Update the dataset paths and execute the notebook.

## Potential Applications

- Wearable technology
- Fitness and activity tracking
- Healthcare monitoring
- Human-computer interaction
- Smart environments

## Future Improvements

- Deep learning approaches using CNNs and LSTMs
- Real-time activity classification
- Evaluation using additional participants and devices
- Model deployment and inference optimization

## Author

Aditya More

Master of Science in Data Science  
University at Buffalo

[GitHub Profile](https://github.com/Adi0528)
