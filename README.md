# Enhanced-water-surface-cleaning-robot
Vision-based autonomous robot that detects floating waste using YOLO, navigates to it, and collects it with a conveyor mechanism. Also monitors pH, turbidity &amp; temperature via IoT.

## 🏗️ System Architecture

| Layer | Components |
| :--- | :--- |
| **Perception Layer** | Camera Module, pH Sensor, Turbidity Sensor, Temperature Sensor |
| **Processing & Intelligence Layer** | Raspberry Pi, YOLO Object Detection Model |
| **Navigation & Actuation Layer** | DC Motors, Motor Driver, Propeller Mechanism |
| **Collection Layer** | Conveyor Belt, Storage Container |
| **IoT Monitoring Layer** | Wireless Communication, Cloud Platform, Web Dashboard |

## 🛠️ Tech Stack

**Software:**
- Python
- YOLO (You Only Look Once) - Object Detection
- OpenCV - Image Pre-processing
- CVAT - Data Annotation (Bounding Box Annotation)
- IoT Cloud / Web Dashboard

**Hardware:**
- Raspberry Pi
- Camera Module (USB / Pi Camera)
- pH Sensor
- Turbidity Sensor
- Temperature Sensor
- DC Motors + Motor Driver
- Conveyor Belt Mechanism
- Propeller for Stabilization
- Floating Platform / Boat Base

## 🏷️ Data Annotation

- Custom dataset of floating waste images was created
- Images annotated using **CVAT** with bounding boxes for classes like plastic, bottle, debris
- Annotated dataset used to train / validate YOLO model
- Detection confidence achieved: **70% - 90%** in real environment

## 📊 Results

- Successfully detected multiple floating objects in real pond / lake conditions
- Robot autonomously navigated to target and collected waste
- Worked efficiently despite water reflections, changing illumination & water dynamics
- Conveyor system successfully separated solid waste from water
- Real-time water quality monitoring verified

## 🚀 Future Scope

- Solar-powered operation
- Waste classification (Plastic / Organic / Metal)
- GPS-based autonomous path planning
- Larger storage & swarm robots for rivers


