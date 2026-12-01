# Methodology and System Architecture

## 1. Methodology

The project follows a structured approach to analyse thermal images and identify abnormal heat patterns in server components.

### 1.1 Thermal Image Input
Thermal images of the server are used as input for the analysis process.

### 1.2 Image Preprocessing
The input images are prepared and processed to make them suitable for feature extraction and model analysis.

### 1.3 Feature Extraction
A ResNet18-based convolutional autoencoder is used to learn important visual patterns and features from thermal images.

### 1.4 Anomaly Detection
The Elliptic Envelope algorithm is used to identify unusual patterns based on the extracted features.

### 1.5 Hotspot Detection
Potential thermal hotspots are identified from the analysed images.

### 1.6 Severity Assessment
Detected thermal anomalies are evaluated to estimate their severity and associated risk.

### 1.7 Model Explainability
EigenCAM is used to provide visual explanations of the regions influencing the model's predictions.
