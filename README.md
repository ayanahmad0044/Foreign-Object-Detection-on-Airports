

# ✈️ Foreign Object Debris (FOD) Detection Using YOLO

##  Project Overview

Foreign Object Debris (FOD) on airport runways poses a significant threat to aircraft safety, potentially causing engine damage, tire failures, and other operational hazards.

This project focuses on developing an AI-powered object detection system using **YOLO (You Only Look Once)** to identify and detect Foreign Object Debris in images.

The model uses a custom FOD dataset sourced from **Roboflow**, prepared in YOLO-compatible format, and trained using Google Colab.

##  Objectives

- Detect foreign objects present on airport runways and surrounding surfaces.
- Leverage deep learning for automated object detection.
- Train a YOLO-based object detection model on a custom dataset.
- Evaluate model performance using standard object detection metrics.
- Explore the potential of AI-powered systems for improving airport runway safety.

##  Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| YOLO | Object detection model |
| Roboflow | Dataset sourcing and preparation |
| Google Colab | Model training environment |
| Google Drive | Dataset and model storage |
| OpenCV | Image processing |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |

## 📂 Dataset

The project uses a custom **Foreign Object Debris (FOD) dataset obtained from Roboflow**.

The dataset contains images and corresponding object annotations in a YOLO-compatible format.

Dataset splits:
- Training set
- Validation set
- Testing set

The annotations provide bounding box coordinates and class information required for supervised object detection.

## ⚙️ Project Workflow

1. **Dataset Collection:** Obtained the FOD detection dataset from Roboflow.
2. **Data Preparation:** Prepared the dataset in YOLO-compatible format.
3. **Dataset Configuration:** Configured the dataset YAML file with image paths and class information.
4. **Model Training:** Trained the YOLO object detection model using Google Colab.
5. **Model Validation:** Evaluated predictions on validation and testing images.
6. **Inference:** Tested the trained model on unseen images to identify potential foreign objects.

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/FOD-Detection.git
cd FOD-Detection
```

### 2. Install Dependencies

```bash
pip install ultralytics roboflow opencv-python matplotlib numpy
```

### 3. Dataset Configuration

Download or export the dataset from Roboflow in the appropriate YOLO format.

Configure the `data.yaml` file with the dataset directory, training, validation, testing paths, and class names.

### 4. Train the Model

Example using Ultralytics:

```python
from ultralytics import YOLO

model = YOLO("yolo11n.pt")

model.train(
    data="data.yaml",
    epochs=100,
    imgsz=640,
    batch=16
)
```

*Note: Adjust the model checkpoint and training parameters according to your actual configuration and hardware.*

### 5. Run Inference

```python
from ultralytics import YOLO

model = YOLO("best.pt")

results = model.predict(
    source="test_image.jpg",
    conf=0.25,
    save=True
)
```

## 📊 Model Evaluation

The model can be evaluated using the following object detection metrics:

- **Precision:** Measures how many predicted detections are correct.
- **Recall:** Measures how many actual objects are successfully detected.
- **mAP@50:** Mean Average Precision at an IoU threshold of 0.50.
- **mAP@50-95:** Mean Average Precision across multiple IoU thresholds.
- **Confusion Matrix:** Helps analyze classification performance.

## 🔮 Future Improvements

- Real-time FOD detection using live camera feeds.
- Integration with airport surveillance systems.
- Optimization for edge devices and low-latency inference.
- Deployment through a web-based monitoring dashboard.
- Experimentation with different YOLO architectures for improved detection accuracy.

## 👨‍💻 Author

**Ayan Ahmad**

Final-Year B.Tech | Computer Science Engineering (Data Science)

Interested in Artificial Intelligence, Machine Learning, Deep Learning, and Computer Vision.

GitHub: [@ayanahmad0044](https://github.com/ayanahmad0044)

LinkedIn: [Connect with me](https://www.linkedin.com/)

---

⭐ If you find this project interesting, consider giving the repository a star!
