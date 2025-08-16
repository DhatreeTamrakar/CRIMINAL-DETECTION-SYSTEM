# CRIMINAL-DETECTION-SYSTEM
# Criminal Detection System 🕵️‍♂️

## Project Overview
This project is a **Criminal Detection System** built using **Python, Tkinter, and OpenCV**.  
It allows capturing face images, training a face recognition model, and detecting faces in real-time via webcam.  

The system also logs detections in a CSV file for attendance or record-keeping.  
A simple **login screen** restricts access to authorized users.

---

## Technologies Used
- Python 3.x  
- Tkinter (GUI)  
- OpenCV & OpenCV-Contrib (Face Detection + Recognition)  
- Pillow (Image handling in Tkinter)  
- Pandas + CSV (Data storage)

---

## How It Works
1. **Login** with username/password  
   - Username: `admin`  
   - Password: `password` (or `admin123` in Demo.py)  

2. **Take Images**  
   - Captures 100 face images for a given ID + Name  
   - Stores them in `TrainingImage/`  

3. **Train Images**  
   - Generates a recognition model (`Trainner.yml`) in `TrainingImageLabel/`  
   - ⚠This file is **not included** in GitHub because it exceeds 100 MB.  
   - You can regenerate it easily after cloning.  

4. **Track Images**  
   - Opens webcam and detects faces  
   - Matches faces against trained model  
   - Logs results in `Attendance/Attendance_<date>.csv`  

5. **Quit**  
   - Exits the program completely  

---

## 📂 Project Structure
