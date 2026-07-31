# Ocular Disease Prediction Model

An AI-powered deep learning project that predicts ocular diseases from retinal (fundus) images using a Convolutional Neural Network (CNN). The objective of this project is to assist in the early detection and classification of eye diseases through automated image analysis.

---

## Features

- Predicts ocular diseases from retinal images.
- Built using TensorFlow/Keras.
- Image preprocessing and data augmentation.
- Generates predictions with confidence scores.
- Modular and easy-to-understand project structure.
- Easily extendable for additional disease classes.

---

## Technologies Used

- Python 3.x
- TensorFlow / Keras
- NumPy
- Pandas
- OpenCV
- Matplotlib
- Scikit-learn
- Jupyter Notebook

---

## Project Structure

```text
Ocular-Disease-Prediction-Model/
│
├── dataset/                 # Dataset (not included)
├── models/                  # Saved trained models
├── notebooks/               # Jupyter notebooks
├── images/                  # Sample images
├── train.py                 # Model training script
├── predict.py               # Prediction script
├── requirements.txt         # Project dependencies
├── README.md
└── LICENSE
```

---

## Dataset

The model is trained using retinal fundus images for ocular disease classification.

Example classes include:

- Normal
- Cataract
- Diabetic Retinopathy
- Glaucoma

**Note:** The dataset is not included in this repository because of its size. Public datasets such as ODIR or Kaggle retinal image datasets can be used.

---

## Installation

Clone the repository:

```bash
git clone https://github.com/JennaSanks/Ocular-Disease-Prediction-Model.git
cd Ocular-Disease-Prediction-Model
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

---

## Training

Run the training script:

```bash
python train.py
```

---

## Prediction

To predict the disease from an input image:

```bash
python predict.py --image path/to/image.jpg
```

Example output:

```text
Prediction : Glaucoma
Confidence : 97.3%
```

---

## Model Workflow

1. Load the dataset.
2. Preprocess retinal images.
3. Apply data augmentation.
4. Train the CNN model.
5. Evaluate model performance.
6. Save the trained model.
7. Predict diseases on new images.

---

## Future Improvements

- Improve classification accuracy.
- Support additional ocular diseases.
- Deploy using Flask or FastAPI.
- Develop a web-based interface.
- Add Grad-CAM for model explainability.
- Optimize the model for real-time inference.

---

## Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a new feature branch.
3. Commit your changes.
4. Push the branch.
5. Open a Pull Request.

---

## License

This project is licensed under the MIT License.

---

## Disclaimer

This project is intended for educational and research purposes only. It should not be used as a replacement for professional medical diagnosis or treatment.

---

## Acknowledgements

- TensorFlow
- Keras
- OpenCV
- Scikit-learn
- Public retinal image datasets such as ODIR and Kaggle.
