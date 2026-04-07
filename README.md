# HMS Student

HMS Student is a native Android application designed for students residing in a hostel. It acts as the student portal for a comprehensive Hostel Management System (HMS), allowing them to manage their attendance and personal information digitally.

## Features

- **Secure Authentication:** Students can log in safely with their registered email and password.
- **QR Code Attendance:** Mark attendance (either "In" or "Out") by scanning QR codes placed in designated areas. The system logs the student ID, location, type of scan, and timestamp.
- **Attendance History:** Review past attendance records. Students can select a specific date to view all their check-in and check-out activities for that day.
- **Profile Management:** View and update personal information, including name, email, contact number, and address.
- **Password Management:** Change account passwords directly from the app. On successful password change, the user is logged out for security.

## How It Works

1.  **Login:** The student enters their email and password to log in. The application authenticates these credentials with the backend server.
2.  **Dashboard:** Upon successful login, the main dashboard provides two main functions: "Scanner" and "My Attendance".
3.  **Marking Attendance:** The student selects "Scanner" to activate the device's camera. They scan a QR code, which contains information about the location (room ID) and the type of scan ("In" or "Out"). The app captures the current date and time and sends this data to the server to log the attendance event.
4.  **Viewing Attendance:** By selecting "My Attendance," the student can view their attendance logs. A date picker allows them to filter and view records for any specific day.
5.  **Profile and Settings:** From the options menu on the dashboard, students can navigate to "My Profile" to view or edit their details, or "Change Password" to update their security credentials.

## Technical Details

- **Platform:** Android
- **Language:** Java
- **Architecture:** The app follows a client-server model, communicating with a backend via a RESTful API.
- **Networking:** Asynchronous network calls are handled using `AsyncTask` to interact with the API endpoint at `http://ahostel.hostoise.com/Handler1.ashx`.
- **Data Format:** Communication with the server is done using the JSON format.
- **Session Management:** User login sessions are persisted using `SharedPreferences`.

### Key Libraries Used
- **ZXing Android Embedded:** For integrating QR code scanning functionality.
- **AndroidX Libraries:** Utilizes `appcompat`, `CardView`, `RecyclerView`, and Material Components for a modern and responsive UI.
- **Sweet Alert Dialog:** For displaying user-friendly and aesthetically pleasing alerts.

## Setup and Installation

1.  **Prerequisites:**
    - Android Studio
    - An Android device or emulator

2.  **Clone the Repository:**
    ```bash
    git clone https://github.com/katukuri-vamshidharreddy/hms-student.git
    ```

3.  **Open in Android Studio:**
    - Open Android Studio.
    - Select `File > Open...` and choose the cloned project directory.

4.  **Build and Run:**
    - Let Android Studio sync the Gradle files.
    - Run the application on a connected device or an emulator.

**Note:** The application requires a network connection to communicate with the backend server.
