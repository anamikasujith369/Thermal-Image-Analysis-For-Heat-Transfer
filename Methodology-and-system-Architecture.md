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

---

## 2. System Architecture and Project Diagrams

### 2.1 Graphical Abstract

A visual summary of the proposed thermal image analysis framework.

![Graphical Abstract](docs/images/graphical-abstract.png)

### 2.2 Overall Workflow of the Proposed Framework

Illustrates the complete workflow of the thermal monitoring framework, from image input to anomaly analysis and risk assessment.

![Overall Workflow](docs/images/overall-workflow.png)

### 2.3 Physical Heat-Transfer Pathway

Represents the physical heat-transfer pathway in the thermal monitoring context.

![Physical Heat Transfer Pathway](docs/images/heat-transfer-pathway.png)

### 2.4 Thermal Image Preprocessing Sequence

Shows the preprocessing steps applied to thermal images before model analysis.

![Thermal Image Preprocessing](docs/images/thermal-image-preprocessing.png)

### 2.5 Overall ResNet18 Architecture

Illustrates the ResNet18 architecture used as the feature-learning foundation.

![ResNet18 Architecture](docs/images/resnet18-architecture.png)

### 2.6 Basic Residual Block

Shows the basic residual block used in the ResNet18 architecture.

![Basic Residual Block](docs/images/residual-block.png)

### 2.7 ResNet18 Autoencoder Representation

Illustrates the autoencoder architecture and the reconstruction pathway used for thermal image analysis.

![ResNet18 Autoencoder](docs/images/resnet18-autoencoder.png)
