♻️ Garbage Classification Using CNN - Deep Learning Image Classifier
Garbage Classification Using CNN is a deep learning-based image classification project designed to automatically identify and categorize waste images into three different classes: Organic, Recyclable, and Hazardous. The project uses a Convolutional Neural Network (CNN) built with TensorFlow and Keras to extract image features and classify waste efficiently.





✨ Key Features

🗑️ Three-Class Waste Classification: Classifies waste images into Organic, Recyclable, and Hazardous categories.
🧠 CNN-Based Image Recognition: Uses Convolutional Neural Networks to automatically extract important visual features from images.
🖼️ Image Preprocessing: Resizes input images to 224 × 224 pixels and prepares them for model training.
📊 Model Evaluation: Evaluates classification performance using accuracy, confusion matrix, and classification report.
⚡ EarlyStopping Optimization: Uses EarlyStopping during training to help prevent overfitting and unnecessary training.
🔍 Automated Feature Extraction: Uses convolution and pooling layers to learn patterns and distinguish different types of waste.


🛠️ Tech Stack

Programming Language: Python
Deep Learning Framework: TensorFlow, Keras
Image Processing: NumPy, PIL / OpenCV (depending on implementation)
Data Visualization: Matplotlib, Seaborn (depending on implementation)
Model Architecture: Convolutional Neural Network (CNN)
Evaluation: Scikit-learn


📁 Project Structure
Garbage-Classification-CNN/
├── dataset/
│   ├── organic/          # Organic waste images
│   ├── recyclable/       # Recyclable waste images
│   └── hazardous/       # Hazardous waste images
├── app.py                # Application / prediction entry point
├── requirements.txt      # Python dependencies
├── balanced_waste_cnn_best.keras  # Trained CNN model
└── README.md             # Project documentation


🚀 Quick Start / How to Run Locally
1. Clone the repository
git clone YOUR_GITHUB_REPOSITORY_URL
cd YOUR_REPOSITORY_NAME

2. Create a virtual environment (Recommended)
python -m venv venv

Activate the environment:
Windows:
venv\Scripts\activate

Linux / macOS:
source venv/bin/activate

3. Install dependencies
pip install -r requirements.txt

4. Run the project
python app.py


🧠 CNN Architecture / Workflow
The model follows a typical CNN-based image classification pipeline:

Input Layer: Accepts images resized to 224 × 224 pixels.
Convolutional Layers: Extract visual features such as edges, textures, and shapes.
ReLU Activation: Introduces non-linearity to help the network learn complex patterns.
Max Pooling: Reduces feature-map dimensions while retaining important information.
Flatten Layer: Converts extracted feature maps into a one-dimensional vector.
Dense Layers: Learn classification patterns from the extracted features.
Output Layer: Predicts one of the three waste categories.


📊 Dataset & Training

Dataset Size: Approximately 6,000+ images (based on the original dataset description).
Image Dimensions: 224 × 224 pixels.
Number of Classes: 3.

Organic
Recyclable
Hazardous


Training Duration: Up to 30 epochs.
Training Optimization: EarlyStopping callback to monitor model performance and reduce overfitting.


🤝 Contributing
Contributions and suggestions for improving the classification model are welcome. Feel free to explore the project and share feedback.

👤 Author
Teja Vardhan

GitHub: @Teja-vardhan67


Developed as a deep learning project to explore image classification and practical waste management applications using Convolutional Neural Networks.
