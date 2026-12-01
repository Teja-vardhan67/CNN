♻️ Garbage Classification Using CNN – Deep Learning Image Classifier
Garbage Classification Using CNN is a deep learning-based image classification project designed to automatically identify and categorize waste images into three categories: Organic, Recyclable, and Hazardous. The project uses a Convolutional Neural Network (CNN) built with TensorFlow and Keras to extract image features and classify waste efficiently.






✨ Key Features

♻️ Three-Class Waste Classification: Classifies waste images into Organic, Recyclable, and Hazardous categories.
🧠 CNN-Based Image Recognition: Uses Convolutional Neural Networks to automatically extract important visual features from images.
🖼️ Image Preprocessing: Resizes input images to 224 × 224 pixels and prepares them for model training.
📊 Model Evaluation: Evaluates classification performance using accuracy, confusion matrix, and classification report.
⚡ EarlyStopping Optimization: Uses EarlyStopping during training to help prevent overfitting and unnecessary training.
🔍 Automated Feature Extraction: Uses convolution and pooling layers to learn patterns and distinguish different types of waste.


🛠️ Tech Stack



Technology
Purpose




Python
Core programming language


TensorFlow
Deep learning framework


Keras
CNN model development


CNN
Image classification architecture


NumPy
Numerical operations


Matplotlib
Visualization and evaluation




🧠 Model Architecture
The project uses a Convolutional Neural Network to learn visual patterns from waste images.
Model workflow:

Input Layer: Receives images resized to 224 × 224 pixels.
Convolutional Layers: Extract visual features such as edges, shapes, and patterns.
ReLU Activation: Introduces non-linearity into the network.
Max Pooling: Reduces feature-map dimensions while retaining important information.
Flatten Layer: Converts extracted feature maps into a one-dimensional vector.
Dense Layers: Learn patterns required for classification.
Output Layer: Predicts one of the three waste categories.


📂 Dataset
The model is trained using a dataset containing images from three waste categories:

Organic: Biodegradable waste.
Recyclable: Materials that can be recycled.
Hazardous: Waste that requires special handling.

The dataset contains approximately 6,000+ images, with around 2,000 images per category.

⚙️ Training and Evaluation

Image Size: 224 × 224 pixels
Training Epochs: Up to 30
Optimization: EarlyStopping
Evaluation Metrics: Accuracy, Confusion Matrix, Classification Report


🚀 Installation and Usage
1. Clone the Repository
git clone https://github.com/Teja-vardhan67/CNN.git
cd CNN

2. Install Dependencies
pip install -r requirements.txt

3. Run the Project
python app.py

Note: Ensure the dataset, trained model, and required dependencies are available before running the project.

👨‍💻 Author
Teja Vardhan

GitHub: Teja-vardhan67


⭐ If you find this project useful, consider giving the repository a star!
