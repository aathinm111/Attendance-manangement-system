
# 📌 Attendance Management System (Face Recognition)

A **Face Recognition–based Attendance Management System** built using **Python and OpenCV** that automatically identifies individuals through a webcam and records their attendance with date and time.

This system removes the need for manual attendance and improves accuracy using computer vision techniques.

---

## 🚀 Features

* 🎥 Real-time face detection using webcam
* 🧠 Face recognition using **LBPH algorithm**
* 🧾 Automatic attendance marking
* 📅 Records date and time for each entry
* 📊 Attendance stored in CSV format
* 🧩 Modular and menu-driven Python application

---

## 🛠️ Technologies Used

* **Python**
* **OpenCV (opencv-contrib-python)**
* **NumPy**
* **Pandas**
* **Pillow (PIL)**

---

## 📂 Project Structure

```
Attendance-Management-System/
│
├── home.py                  # Main menu
├── check_camera.py          # Camera testing
├── capture_image.py         # Capture face images
├── train_image.py           # Train face recognizer
├── recognize.py             # Attendance recognition
│
├── haarcascade_frontalface_default.xml
│
├── TrainingImage/            # Face image dataset
├── TrainingImageLabel/
│   └── Trainner.yml
│
├── StudentDetails/
│   └── StudentDetails.csv
│
├── Attendance/
│   └── Attendance_YYYY-MM-DD_HH-MM-SS.csv
│
└── README.md
```

---

## ⚙️ Installation

### 1️⃣ Clone the repository

```bash
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
```

### 2️⃣ Install required packages

```bash
pip install opencv-python opencv-contrib-python numpy pandas pillow
```

---

## ▶️ How to Run

Run the main file:

```bash
python home.py
```

### Menu Options:

1. Check Camera
2. Capture Face Images
3. Train Images
4. Recognize Face & Mark Attendance
5. Exit

---

## 📊 Attendance Output

* Attendance is saved automatically in the **Attendance** folder
* File format:

```
Attendance_YYYY-MM-DD_HH-MM-SS.csv
```

* Columns:

  * ID
  * Name
  * Date
  * Time

---

## 🎯 Learning Outcomes

* Hands-on experience with face detection & recognition
* Understanding of LBPH algorithm
* Working with real-time video streams
* Building a complete Python project
* Data handling using CSV files

---

## 🚧 Future Enhancements

* GUI using Tkinter or PyQt
* Database integration (MySQL / SQLite)
* Cloud-based attendance system
* Deep learning–based face recognition

---
