# Team members 

Eshwar B D, Yashwanth Gowda H K, Ali Akbar, Devraj Lambani.

# 🏙️ Invisible Infrastructure Problem Detector

An AI/ML-powered application designed to detect, identify, and classify public infrastructure problems such as potholes, damaged roads, overflowing drainage systems, leaking pipelines, and broken streetlights using computer vision.

## 📌 About the Project

Many public infrastructure problems remain unnoticed or unreported for long periods, creating safety risks and inconvenience for citizens.

The **Invisible Infrastructure Problem Detector** aims to address this issue by using Artificial Intelligence and Machine Learning to identify infrastructure-related problems from uploaded images.

The system analyzes images, identifies the type of infrastructure issue, estimates its severity, and generates a report that can help concerned authorities take necessary action.

## 🎯 Objectives

- Detect public infrastructure problems using AI.
- Classify detected issues into different categories.
- Estimate the severity of identified problems.
- Make infrastructure reporting easier for citizens.
- Support faster identification and maintenance of public infrastructure.

## ✨ Key Features

- 📸 Image Upload: Upload images of damaged infrastructure.
- 🤖 AI-Based Detection: Identify infrastructure problems using computer vision.
- 🏷️ Issue Classification: Categorize detected problems.
- ⚠️ Severity Estimation: Classify issues based on their severity.
- 📍 Location Tracking: Associate reports with geographical locations.
- 📄 Report Generation: Generate reports containing detected issues and their details.

## 🛠️ Technologies Used

- Python
- Machine Learning
- Computer Vision
- OpenCV
- CNN (Convolutional Neural Networks)
- Streamlit
- NumPy
- Pandas

## ⚙️ How It Works

1. The user uploads an image of public infrastructure.
2. The system processes the uploaded image.
3. The trained AI model analyzes the image.
4. The infrastructure problem is detected and classified.
5. The system estimates the severity of the issue.
6. A report is generated with the detection results.

## 🏗️ Project Structure

```text
Invisible-Infrastructure-Detector/
│
├── app.py
├── requirements.txt
├── README.md
│
├── dataset/
│   ├── potholes/
│   ├── damaged_roads/
│   ├── overflowing_drains/
│   └── broken_streetlights/
│
├── models/
│   └── trained_model/
│
├── modules/
│   ├── image_processing.py
│   ├── detection.py
│   └── severity.py
│
└── outputs/
    └── reports/
```

## 🚀 Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/Invisible-Infrastructure-Detector.git
```

### 2. Navigate to the project directory

```bash
cd Invisible-Infrastructure-Detector
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the application

```bash
streamlit run app.py
```

## 📊 Expected Output

The application is expected to display:

- Uploaded infrastructure image.
- Detected infrastructure problem.
- Problem category.
- Estimated severity level.
- Location details (when available).
- Generated issue report.

## 🌍 Real-World Impact

This project aims to support smarter infrastructure monitoring by making it easier to identify and report public infrastructure problems.

Potential applications include:

- Municipal corporations
- Smart city initiatives
- Public road maintenance departments
- Local government authorities
- Citizen reporting platforms

## 🔮 Future Enhancements

- Real-time infrastructure detection through mobile cameras.
- GPS-based automatic location identification.
- Multilingual reporting support.
- Interactive infrastructure issue maps.
- Duplicate complaint detection.
- Integration with municipal complaint systems.
- Dashboard for monitoring reported issues.

## 👨‍💻 Project Status

🚧 Currently under development.

This project is being developed as an academic AI/ML project with the goal of exploring practical applications of computer vision for public infrastructure monitoring.

## 🤝 Contributions

Suggestions, feedback, and contributions are welcome!

## 📜 License

This project is intended for educational and research purposes.
