Real-Time Emotion Recognition with YOLOv8 and PyTorch
This project is a real-time emotion recognition system that combines a face detector with an emotion classifier. It uses YOLOv8 for efficient face detection and a custom Convolutional Neural Network (CNN) built with PyTorch for emotion classification. The system processes live video from a webcam, detects faces, and displays the predicted emotion and confidence score for each face.

🚀 Features
Real-Time Performance: Processes live video frames from a webcam.

Accurate Face Detection: Utilizes a pre-trained YOLOv8 model to accurately locate faces in each frame.

Custom CNN for Emotions: Employs a lightweight CNN to classify emotions into one of seven categories: 'angry', 'disgust', 'fear', 'happy', 'sad', 'surprise', and 'neutral'.

PyTorch Backend: The emotion classification model is built and trained using the PyTorch deep learning framework.

Simple & Clean Code: The project is structured with separate modules for detection, classification, and the main demo loop, making it easy to understand and extend.

🛠️ Installation
Prerequisites
Before you begin, ensure you have Python 3.8 or higher installed.

Step 1: Clone the Repository
Bash

git clone <repository_url>
cd <repository_name>
Step 2: Install Dependencies
All required libraries are listed in requirements.txt. Install them using pip:

Bash

pip install -r requirements.txt
torch: The core deep learning library.


ultralytics: Provides the YOLO models for face detection.

opencv-python: Used for video capture and frame manipulation.

numpy: For numerical operations.

scikit-learn: Used for splitting the dataset during training.

Step 3: Download Pre-trained Models
The system requires two pre-trained model files:

Face Detection Model: A pre-trained YOLOv8 model for face detection (yolov8n-face.pt). This is automatically downloaded by the ultralytics library when you first run the detector.py module.

Emotion Classification Model: The custom CNN model (emotion_model.pth). You can train this yourself or download a pre-trained version.

To train the emotion model yourself, run the train.py script:

Bash

python train.py
This will download the FER2013 dataset, train the EmotionCNN model, and save it as 
