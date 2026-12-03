# 🪖 Helmet Detection System Using Deep Learning

## 📌 About the Project

The Helmet Detection System is a machine learning and deep learning project that uses a **Convolutional Neural Network (CNN)** to identify whether a person is wearing a helmet in an image.

The model processes uploaded images and classifies them into two categories:
- **Helmet:** Person is wearing a helmet.
- **No Helmet:** Person is not wearing a helmet.

The project aims to demonstrate how computer vision and deep learning can be used for safety-related applications.

## 🎯 Objectives

- Detect helmet usage from images.
- Build and train a CNN-based image classification model.
- Understand image preprocessing and model training.
- Predict helmet and non-helmet categories.
- Create a simple interactive interface for image prediction.

## 🛠️ Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- OpenCV
- Matplotlib
- PIL (Pillow)
- Gradio

## 🧠 Model Architecture

The project uses a Convolutional Neural Network (CNN) with the following layers:

1. Convolutional Layer (32 filters)
2. Max Pooling Layer
3. Convolutional Layer (64 filters)
4. Max Pooling Layer
5. Flatten Layer
6. Dense Layer (256 neurons)
7. Dropout Layer
8. Dense Layer (128 neurons)
9. Dropout Layer
10. Output Layer (2 classes)

## ⚙️ Implementation

The project follows these steps:

1. Import the required Python libraries.
2. Load the image dataset and corresponding labels.
3. Resize images to 64 × 64 pixels.
4. Convert images into RGB format.
5. Normalize pixel values between 0 and 1.
6. Split the dataset into training and testing sets.
7. Build and compile the CNN model.
8. Train the model for 40 epochs.
9. Evaluate model performance.
10. Predict helmet detection results for new images.

## 📈 Model Performance

The model was evaluated using the testing dataset.

**Test Accuracy: 74.67%**

The accuracy represents the result from the train-test split used in the notebook. Results may vary with different data splits and training runs.

## 🖥️ User Interface

An interactive image prediction interface was created using Gradio.

Users can:
- Upload an image.
- Run helmet detection.
- View the prediction result.
- See the prediction confidence.

## 📂 Project Structure

```text
Helmet-Detection/
│
├── helmet_detector.ipynb
├── helmet_model.keras
├── README.md
│
└── dataset/
    ├── data.csv
    └── images/
```

*Note: The dataset and trained model should be added separately if you want to share the complete runnable project.*

## ▶️ How to Run

1. Clone this repository:

```bash
git clone https://github.com/your-username/helmet-detection.git
```

2. Open the Jupyter Notebook in Google Colab or Jupyter Notebook.

3. Install the required libraries:

```bash
pip install tensorflow numpy pandas matplotlib opencv-python pillow gradio
```

4. Upload the dataset and update the dataset paths in the notebook.

5. Run the notebook cells to train the model.

6. Run the Gradio interface to test helmet detection on new images.

## 🚀 Future Improvements

- Improve model accuracy using a larger dataset.
- Apply data augmentation techniques.
- Experiment with advanced CNN architectures.
- Extend detection to real-time video streams.
- Explore integration with CCTV-based safety monitoring systems.

## 👩‍💻 Author

**Pranjal Rahane**

B.E. Computer Engineering | 2027

Interested in Software Development, Software Testing, Machine Learning, Data Analytics and Cybersecurity.

---

⭐ If you find this project interesting, consider giving this repository a star!
