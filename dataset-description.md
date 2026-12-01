# Dataset Description

## 1. Dataset Overview

This project uses thermal images of a Dell PowerEdge R720 server to study heat distribution, identify abnormal thermal patterns and support server fault diagnosis.

The dataset was originally collected by Hang Liu et al. at Dalian University of Technology. It contains thermal images captured under different server operating conditions, along with corresponding frame-wise temperature data stored in CSV files.

The data was acquired in a controlled data-center environment using a FLIR E8 1.0 MSX thermal camera. The camera was maintained at a fixed position to capture thermal variations across the server under different operating states.

The dataset provides an experimental foundation for analysing thermal behaviour, detecting potential hotspots and evaluating abnormal heat patterns in server components.

## 2. Dataset and Acquisition Characteristics

| Attribute | Description |
|---|---|
| Dataset Source | Hang Liu et al., Dalian University of Technology |
| Collection Period | September 2017 |
| Target System | Dell PowerEdge R720 Server |
| Processor | Dual Intel Xeon E5520 |
| Number of Cores | 16 |
| RAM | 16 GB |
| Storage | 600 GB SAS HDD |
| Thermal Camera | FLIR E8 1.0 MSX Thermal Camera |
| Image Resolution | 320 × 240 pixels |
| Image Mode | MSX (Multi-Spectral Dynamic Fusion) |
| Data Type | Thermal images and corresponding CSV temperature data |
| Colour Representation | Rainbow colour map |
| Operating Environment | Controlled data-center environment with fixed camera position |
| Temporal Resolution | Approximately 30–60 seconds per frame |
| Dataset Contents | Thermal image files (.jpg/.png) and frame-wise temperature CSV files |

## 3. Server Operating Conditions

The dataset contains five operating states representing normal operation and different abnormal server conditions.

| Class | Operating Condition | Description |
|---|---|---|
| SX | Normal | Normal server operating condition |
| OH | High Load | Server operating under high computational load |
| MF | Main Fan Failure | Main cooling fan failure condition |
| CF | CPU Fan Failure | CPU cooling fan failure condition |
| EB | Air Vent Blocked | Restricted airflow due to a blocked air vent |

These operating conditions provide different thermal patterns that can be studied to understand the relationship between server operating states and heat distribution.

## 4. Dataset Components

The dataset consists of two primary types of information:

**4.1 Thermal Images**

Thermal images captured using the FLIR E8 camera provide visual representations of temperature distribution across the server. These images are used as input for image preprocessing, feature extraction, anomaly detection and hotspot analysis.

**4.2 Temperature CSV Data**

Frame-wise temperature measurements are stored in corresponding CSV files. These measurements provide additional temperature-related information that can support thermal analysis and interpretation.

## 5. Role of the Dataset in the Proposed Framework

The dataset is used as the primary experimental input for developing and evaluating the proposed thermal image analysis framework.

The thermal images support the following stages:

- Thermal image preprocessing and preparation.
- Feature extraction using a ResNet18-based convolutional autoencoder.
- Learning and reconstruction of thermal image representations.
- Identification of unusual thermal patterns using anomaly detection techniques.
- Detection and analysis of potential thermal hotspots.
- Severity assessment of detected thermal anomalies.
- Visual interpretation using EigenCAM-based explainability.

The different server operating conditions provide useful thermal variations for studying normal and abnormal heat distribution patterns.

## 6. Dataset Limitations

The dataset represents thermal observations from a specific server model under controlled data-center conditions. Therefore, the thermal patterns and experimental findings may not directly generalise to all server configurations, hardware architectures or environmental conditions.

The fixed camera position and controlled acquisition environment should also be considered when interpreting the results.

Further evaluation using thermal images from different server models, camera positions and operating environments would help assess the generalisability of the proposed framework.

## 7. Dataset Reference

Liu et al., "Research on the intelligent diagnosis method of the server based on thermal image technology," *Infrared Physics & Technology*, Volume 96, 2019, pp. 390–396.

## 8. Summary

The dataset provides thermal observations of a Dell PowerEdge R720 server under five different operating conditions. By combining thermal images with frame-wise temperature measurements, it offers a useful basis for studying server heat distribution, identifying abnormal thermal patterns and investigating potential thermal faults using image analysis and machine learning techniques.
