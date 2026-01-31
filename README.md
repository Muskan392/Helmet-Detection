# Helmet Detection for Two-Wheelers with Automatic Number Plate Recognition and Warning System

## 📌 Project Overview
Road accidents caused due to non-helmet usage are increasing rapidly. Manual traffic monitoring is inefficient and cannot scale for real-time enforcement.  
This project proposes an **automated computer vision–based system** that detects helmet violations for two-wheelers, extracts the vehicle number plate, and sends warnings to the concerned authorities.

The system integrates **Deep Learning (YOLO)** for helmet detection and **OCR** for number plate recognition to enable intelligent traffic monitoring.

---

## 🎯 Objectives
- Detect two-wheelers without helmets in real time  
- Identify violating vehicles using number plate recognition  
- Extract number plate digits using OCR  
- Send warning alerts to vehicle owners and traffic police  
- Build a scalable and automated traffic enforcement solution  

---

## 🧠 Technologies Used
- **Python** – Core programming language  
- **OpenCV** – Image and video processing  
- **YOLOv8 / YOLOv11** – Helmet and vehicle detection  
- **EasyOCR / Tesseract OCR** – Number plate text extraction  
- **NumPy, Pandas** – Data handling  
- **Flask / FastAPI** (optional) – Backend services  
- **GitHub** – Version control and collaboration  

---

## 🏗️ System Architecture
1. Capture video/image from CCTV camera  
2. Preprocess input frames  
3. Detect two-wheeler and helmet using YOLO  
4. If helmet is not detected, mark it as a violation  
5. Crop number plate region  
6. Extract number plate digits using OCR  
7. Store violation details  
8. Send alert to vehicle owner and traffic police  

---


