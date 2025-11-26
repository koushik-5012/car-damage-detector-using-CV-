# Car Damage Detector using Computer Vision (YOLOv8)

This project detects vehicle damages using deep learning–based object detection.  
It is inspired by real-world insurance use-cases where automated damage inspection can reduce manual verification time and cost.

---

# Problem Overview
Manual inspection of vehicles after accidents is slow, subjective, and error-prone.  
The goal of this project is to **automate the process using Computer Vision**, identifying dents, scratches, cracks, and other damages from images.

---

# Solution
A YOLOv8 model is used to detect potential damage regions in vehicle images.  
The system performs the following steps:

1️⃣ Reads uploaded vehicle image  
2️⃣ Applies preprocessing and resizing  
3️⃣ Runs object detection using the YOLO model  
4️⃣ Outputs a labeled image with bounding boxes around detected damages  

---

# Inference Results

### **Before → After**
| Input Image | Predicted Output |
|-------------|------------------|
| <img src="results/input_0.jpg"![input_0](https://github.com/user-attachments/assets/48830054-a4cd-4825-aa88-e04c652526ac)
 width="320"> | <img src="resu![input_0](https://github.com/user-attachments/assets/a8d10b60-419a-43fd-bb25-3ae01bfdfd47)
lts/output_0.jpg" width="320"> |
| <img src="results/input_1.jpg" ![input_1](https://github.com/user-attachments/assets/c5c08c9e-d48b-4ab4-8f20-d3f4e1c0390c)
width="320"> | <img src=![output_1](https://github.com/user-attachments/assets/47b4a521-ab35-4d01-8c35-31144c1e7ab0)
"results/output_1.jpg" width="320"> |

---

##  Tech Stack
| Component | Tools |
|----------|-------|
| Model | YOLOv8 (Ultralytics) |
| Framework | Python, PyTorch |
| Data Processing | OpenCV |
| Notebook | Google Colab |
| Deployment (Future) | FastAPI / Docker / AWS |

---

## How to Run
```bash
pip install ultralytics opencv-python
from ultralytics import YOLO
model = YOLO("yolov8n.pt")
model.predict("your_image.jpg", save=True)
📌 Next Improvements
Train on insurance-specific damage datasets

Fine-tune transformer-based detection models

Deploy inference API using FastAPI + Docker

Add segmentation mask for damage severity

 Author
Kethan Koushik
🔗 GitHub: https://github.com/koushik-5012

