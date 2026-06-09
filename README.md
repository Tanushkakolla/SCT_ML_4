# Hand Gesture Recognition 🖐️

A Machine Learning project that recognizes and classifies 10 different
hand gestures from images using Random Forest Classifier with PCA.

## Dataset
- Source: Kaggle - Leap Gesture Recognition Dataset
- Total Images: 20,000
- Gestures: 10 classes, 2000 images each

## Gestures Recognized
| Gesture | Description |
|---------|-------------|
| Palm | Open palm |
| L | L shape |
| Fist | Closed fist |
| Fist Moved | Moving fist |
| Thumb | Thumbs up |
| Index | Index finger |
| Ok | Ok sign |
| Palm Moved | Moving palm |
| C | C shape |
| Down | Pointing down |

## Model Performance
- Algorithm: Random Forest Classifier
- Accuracy: 100%
- Precision: 1.00
- Recall: 1.00
- F1 Score: 1.00

## Project Structure
SCT_ML_4/
│
├── data/                   # Dataset and visualizations
├── models/                 # Saved ML model
├── notebooks/              # Jupyter notebooks
├── src/                    # Python scripts
├── README.md               # Project description
└── requirements.txt        # Required libraries

## How to Run
1. Clone the repository
2. Install dependencies: pip install -r requirements.txt
3. Open notebooks/hand_gesture_recognition.ipynb
4. Run all cells