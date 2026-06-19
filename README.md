# Explainable-AI-Based-Assistive-Navigation-System-for-Visually-Impaired-People



## An AI-Based Blind Assistance System Using DETR and Real-Time Object Detection

##  Project Overview

This project presents an **AI-powered assistive vision system** designed to help visually impaired individuals understand their surroundings through **real-time object detection and audio feedback**.

The system uses a **Transformer-based object detection model (DETR)** to identify objects from a live camera feed, estimate their relative position and distance, and provide meaningful voice-based guidance to the user.

A smartphone camera is used as a wireless vision sensor, while the AI processing is performed on a laptop using deep learning models.

---

# Objective

The primary goal of this project is to develop an intelligent vision assistant that can:

* Detect objects in real-time
* Identify object categories
* Determine approximate object location (Left / Center / Right)
* Estimate proximity (Near / Far / Very Close)
* Convert detection results into natural language audio feedback

Example:

> "Person very close on the left"
> "Cell phone near on the right"

---

# System Architecture

```
        Smartphone Camera
              |
              |
        Live Video Stream
              |
              ↓
        OpenCV Processing
              |
              ↓
        DETR Object Detection Model
              |
              ↓
     Object Localization & Distance Estimation
              |
              ↓
       Natural Language Generation
              |
              ↓
        Text-to-Speech Conversion
              |
              ↓
          Audio Feedback
```

---

# Technologies Used

## Deep Learning

* DETR (Detection Transformer)
* PyTorch
* Hugging Face Transformers

## Computer Vision

* OpenCV
* Image Processing
* Real-time Video Analysis

## Explainable AI (XAI)

The system provides human-understandable explanations by converting raw detections into meaningful descriptions:

```
Object + Position + Distance
```

Example:

```
person + center + very close
```

becomes:

```
"Person very close on the center"
```

---

# Features

✅ Real-time object detection

✅ Transformer-based detection model

✅ Wireless smartphone camera integration

✅ Bounding box visualization

✅ Confidence score estimation

✅ Object position detection

✅ Distance approximation

✅ Audio-based navigation assistance

✅ Offline model loading capability

---

# Project Workflow

### 1. Video Acquisition

The smartphone camera acts as an IP camera and streams live video to the laptop.

```
Android Camera → WiFi Stream → OpenCV
```

---

### 2. Object Detection

Each video frame is processed using DETR.

The model generates:

* Object label
* Bounding box coordinates
* Detection confidence

Example:

```
Object: Person
Confidence: 0.95
```

---

### 3. Spatial Understanding

The detected bounding box is analyzed to estimate:

### Horizontal Position

```
Left       Center       Right
 |-----------|-----------|
```

### Distance Estimation

Based on bounding box area:

```
Large area   → Very Close
Medium area  → Near
Small area   → Far
```

---

### 4. Audio Generation

The generated description is converted into speech using Text-to-Speech.

Example:

Input:

```
cell phone near on the right
```

Output:

🔊 Spoken audio feedback

---

# Example Output

Visual Output:

```
+----------------+
|                |
|   Person       |
|  [Bounding Box]|
|                |
+----------------+
```

Console:

```
Speaking:
person very close on the center
```

Audio:

🔊 "Person very close on the center"

---

# Applications

* Assistive technology for visually impaired users
* Smart navigation systems
* Indoor obstacle detection
* Human-aware AI assistants
* Accessibility-focused AI solutions

---

# Research Direction

This project explores the combination of:

* Transformer-based computer vision
* Explainable AI
* Human-centered AI systems
* Real-time assistive technologies

with the goal of creating transparent and accessible AI solutions.

---

# Acknowledgement

Built using open-source deep learning frameworks and transformer-based vision models.

---

This README will look suitable for a **final-year AIML project repository** and also aligns well with your **paper/demo explanation**.
