## Face Detection Based Attendance Monitoring System (2021)

**Academic Project | B.Tech | Computer Vision & Image Processing**

---

### Project Overview
This project focuses on building an automated attendance monitoring system using face detection and face recognition techniques. The system eliminates manual attendance processes by identifying individuals from live video streams and recording attendance automatically.

The project was developed as part of a Computer Vision laboratory course during my B.Tech program and demonstrates the application of image processing and machine learning concepts in a real-world academic setting.

---

###  Problem Statement
Traditional attendance systems are time-consuming, prone to proxy attendance, and require manual effort. The objective of this project is to design an efficient, automated, and contactless attendance system using facial recognition to improve accuracy and efficiency.

---

### Approach & Methodology
The system follows a structured pipeline:

1. **Dataset Creation**
   - Facial images captured using a webcam
   - Images stored with unique identifiers for each individual

2. **Face Detection**
   - Haar Cascade Classifier used to detect faces from live video frames
   - Efficient real-time face localization

3. **Face Recognition**
   - Local Binary Pattern Histogram (LBPH) algorithm used for face recognition
   - Model trained using labeled facial datasets

4. **Attendance Management**
   - Recognized faces mapped to stored identities
   - Attendance recorded automatically with date and time
   - Data stored in CSV / Excel format

---

###  Key Features
- Real-time face detection from live video feed
- Automated attendance marking
- Reduced human intervention and errors
- Secure and efficient attendance logging
- GUI-based interaction for ease of use

---

### Technologies & Tools Used
- Python  
- OpenCV  
- Haar Cascade Classifier  
- LBPH Face Recognizer  
- Tkinter (GUI)  
- CSV / Excel for attendance storage  

---

###  Outcome & Learnings
- Successfully implemented a working prototype for automated attendance
- Gained hands-on experience in computer vision and image processing
- Understood practical challenges in real-time face recognition systems
- Strengthened concepts related to data preprocessing, model training, and evaluation

---

### Code Availability
The implementation code is included within the project report (PDF) as part of the academic submission.  
The original source files were not maintained separately; hence, this repository contains the project documentation and report for reference.

---

### 📎 Repository Contents
- Project report (PDF)
- Project documentation

---

### ℹ️ Note
This is an academic project completed during my B.Tech program. The repository is intended to showcase conceptual understanding, system design, and problem-solving approach rather than production-level deployment.
