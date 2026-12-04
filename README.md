# Sleep/Wake State Classification Using Machine Learning and Deep Learning

## Project Overview
This project investigates sleep/wake classification using wrist-worn accelerometer data from the Child Mind Institute Detect Sleep States dataset.

## Models Implemented
- XGBoost
- 1D CNN
- LSTM
- CNN-LSTM-Attention

## Dataset
The project uses accelerometer signals including ENMO and anglez.

The data are sampled at 5-second intervals. Project labels are constructed using annotated sleep onset and wakeup events with 30-minute Awake buffers.

Please obtain the dataset from its original source and follow its terms of use.

## Features
- Data preprocessing
- Sleep/Wake label generation
- Feature engineering
- Class imbalance handling
- Model training and evaluation
- Confusion matrix analysis
- Accuracy, Balanced Accuracy, Macro F1, ROC-AUC and Awake Average Precision

## Results
| Model | Accuracy | Balanced Accuracy | Macro F1 |
|---|---:|---:|---:|
| XGBoost | 95.10% | 81.71% | 84.98% |
| CNN | 95.11% | 80.82% | 84.69% |
| LSTM | 95.37% | 82.65% | 85.85% |
| CNN-LSTM-Attention | 95.33% | 85.76% | 86.70% |

## Technologies
Python, Pandas, NumPy, Scikit-learn, XGBoost, TensorFlow/Keras, Matplotlib

## Limitations
The study includes a limited number of participants and uses event-derived labels rather than independent clinical PSG annotations. The results should be interpreted as an exploratory classification study.

## Author
Gurmeet Kaur  
PhD Research Scholar  
Department of Computer Science and Engineering  
Thapar Institute of Engineering & Technology, Patiala
