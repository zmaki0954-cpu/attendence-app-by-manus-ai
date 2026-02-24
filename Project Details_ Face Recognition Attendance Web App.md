# Project Details: Face Recognition Attendance Web App

This document provides a comprehensive overview of the Face Recognition Attendance Web App, including its architecture, technology stack, features, and instructions for setup and usage.

## 1. Project Overview
The **Face Recognition Attendance Web App** is a Python-based web application designed to automate attendance marking using facial recognition. It is built to be fully offline, ensuring data privacy and local processing.

## 2. Technology Stack
The application leverages modern web and AI frameworks:
*   **Backend Framework**: [Flask](https://flask.palletsprojects.com/) (Python)
*   **Database**: [SQLite](https://www.sqlite.org/) with [SQLAlchemy ORM](https://www.sqlalchemy.org/)
*   **Computer Vision**: [OpenCV](https://opencv.org/) for image processing and camera handling
*   **Face Detection**: [MediaPipe](https://mediapipe.dev/) (with a fallback to OpenCV Haar Cascades)
*   **Feature Extraction**: [ResNet50](https://keras.io/api/applications/resnet/#resnet50-function) (Deep Learning model via TensorFlow/Keras)
*   **Similarity Matching**: [Cosine Similarity](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.pairwise.cosine_similarity.html) via Scikit-Learn
*   **Frontend**: HTML5, CSS3, and JavaScript (Fetch API for asynchronous communication)

## 3. Core Features
*   **Student Registration**: 
    *   Capture a student's face via the webcam.
    *   Input student details (Name and Roll Number).
    *   Extract a 2048-dimensional feature embedding using ResNet50.
    *   Store the embedding and student info in the local SQLite database.
*   **Mark Attendance**: 
    *   Capture a live image from the webcam.
    *   Detect and crop the face.
    *   Extract the face embedding.
    *   Compare the current embedding against all stored embeddings in the database using cosine similarity.
    *   Mark attendance if the similarity score exceeds a predefined threshold (default: 0.6).
    *   Prevent duplicate attendance for the same student on the same day.
*   **Attendance Report**: 
    *   View a list of students who have marked their attendance.
    *   Filter attendance records by date.
*   **Fully Offline**: 
    *   Once the ResNet50 weights are downloaded (automatically on the first run), the app requires no internet connection.

## 4. Database Schema
### Students Table
| Column | Type | Description |
| :--- | :--- | :--- |
| `id` | Integer | Primary Key |
| `name` | String | Full name of the student |
| `roll_number` | String | Unique identifier for the student |
| `face_embedding` | PickleType | Serialized 2048-d vector (NumPy array) |

### Attendance Table
| Column | Type | Description |
| :--- | :--- | :--- |
| `id` | Integer | Primary Key |
| `student_id` | Integer | Foreign Key referencing `Student.id` |
| `timestamp` | DateTime | Date and time of attendance |

## 5. Setup and Execution
### Prerequisites
*   Python 3.8 or higher
*   A working webcam

### Installation
1.  **Extract the project files** into a directory named `attendance_app`.
2.  **Install the required Python libraries**:
    ```bash
    pip install -r requirements.txt
    ```

### Running the App
1.  **Start the server**:
    ```bash
    python app.py
    ```
2.  **Access the interface**: Open a web browser and navigate to `http://127.0.0.1:5000`.

## 6. Project Structure
```text
attendance_app/
├── app.py              # Main Flask application and AI logic
├── requirements.txt    # List of dependencies
├── README.md           # Quick start guide
├── PROJECT_DETAILS.md  # Comprehensive project documentation
├── static/
│   └── css/
│       └── style.css   # Application styling
└── templates/
    ├── index.html      # Home page
    ├── register.html   # Student registration page
    ├── attendance.html # Attendance marking page
    └── report.html     # Attendance report page
```

## 7. Notes on AI Performance
*   **Accuracy**: The system uses ResNet50, a powerful deep learning model. For best results, ensure good lighting and a clear front-facing view of the face during registration and attendance marking.
*   **Threshold**: The similarity threshold is set to `0.6` in `app.py`. This can be adjusted based on the environment to balance between security and ease of recognition.
