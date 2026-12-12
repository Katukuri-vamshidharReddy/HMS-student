# 🏨 HMS Student – Hostel Management System

A native Android application designed for students residing in a hostel. HMS Student serves as the student portal of a Hostel Management System, allowing users to manage attendance and personal information digitally.

## 📌 Overview

HMS Student provides students with a mobile interface to access their hostel-related services. The application communicates with a remote backend through REST APIs and supports QR-code-based attendance, attendance history, profile management, and password updates.

## ✨ Features

### 🔐 Student Authentication
- Login using registered email and password.
- Authenticate credentials through the backend server.
- Maintain login sessions using SharedPreferences.

### 📷 QR Code Attendance
- Scan QR codes using the device camera.
- Mark attendance as **In** or **Out**.
- Capture room/location information from the QR code.
- Record student ID, scan type, location, and timestamp.
- Submit attendance information to the backend server.

### 📅 Attendance History
- View previous attendance records.
- Select a specific date to view attendance activity.
- Review check-in and check-out records.

### 👤 Profile Management
- View personal information.
- Update name, email, contact number, and address.

### 🔑 Password Management
- Change account passwords through the application.
- Automatically log out after a successful password change.

## 🏗️ How It Works

The application follows a client-server architecture.

1. **Login:** Students enter their registered email and password. The application authenticates the credentials through the backend.
2. **Dashboard:** After successful login, students can access the Scanner and My Attendance modules.
3. **Attendance Scanning:** The student scans a QR code containing room/location and scan-type information.
4. **Attendance Submission:** The application captures the current date and time and sends the attendance information to the backend.
5. **Attendance History:** Students select a date to view their previous attendance records.
6. **Profile and Settings:** Students can update personal information or change their account password.

## 🧰 Technology Stack

| Technology | Purpose |
|---|---|
| Java | Android application development |
| Android | Mobile application platform |
| Gradle | Build and dependency management |
| REST API | Backend communication |
| HttpURLConnection | Network communication |
| JSON | Data exchange |
| AsyncTask | Asynchronous network operations |
| SharedPreferences | Session persistence |
| ZXing Android Embedded | QR code scanning |
| AndroidX | Android UI and compatibility components |
| RecyclerView | Displaying attendance records |
| CardView | UI card layouts |
| Material Components | UI elements |
| Sweet Alert Dialog | Application alerts and dialogs |

## 🏛️ Application Architecture

The application uses a client-server model:

1. The Android application collects user input and QR scan information.
2. It sends HTTP requests to the remote REST API.
3. The backend processes authentication, attendance, and profile operations.
4. JSON responses are returned to the application.
5. The application updates the user interface based on the responses.

## 📂 Project Structure

The application uses a native Android project structure with Java-based application components.

Key implementation areas include:
- Activities for application screens.
- QR code scanning functionality.
- REST API communication.
- JSON response handling.
- Session management using SharedPreferences.

## ⚙️ Setup and Installation

### Prerequisites
- Android Studio
- Java Development Kit (JDK)
- Android SDK
- Android emulator or physical Android device
- Internet connectivity

### 1. Clone the Repository

```bash
git clone https://github.com/Katukuri-vamshidharReddy/HMS-student.git
```

### 2. Open in Android Studio

- Launch Android Studio.
- Select **File → Open**.
- Choose the cloned project directory.

### 3. Sync Gradle

Allow Android Studio to synchronize Gradle files and download the required dependencies.

### 4. Backend Configuration

The application is configured to communicate with the following backend endpoint:

```text
http://ahostel.hostoise.com/Handler1.ashx
```

A working backend connection is required for authentication, attendance, and profile-related operations.

### 5. Build and Run

- Build the project in Android Studio.
- Select an emulator or connected Android device.
- Run the application.

## 🔒 Security Considerations

The existing application communicates with its backend over HTTP. HTTP does not encrypt network traffic. HTTPS should be used in production to protect authentication credentials and personal information.

## 🚀 Future Improvements

- Migrate from AsyncTask to modern Android networking approaches.
- Introduce HTTPS-based backend communication.
- Improve API error handling and network state management.
- Enhance QR scanning feedback and validation.
- Add automated application testing.
- Improve UI accessibility and responsiveness.

## 👨‍💻 Author

**Vamshidhar Reddy Katukuri**

M.Sc. Web Engineering Student at TU Chemnitz, Germany

🔗 [GitHub Profile](https://github.com/Katukuri-vamshidharReddy)

---

If you find this project interesting, feel free to explore the repository!
