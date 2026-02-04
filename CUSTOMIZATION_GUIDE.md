# EVCam Project Analysis & Customization Guide

This document provides a technical analysis of the EVCam project and a guide for developers wishing to customize it for their own vehicles.

## Part 1: Project Analysis

### 1. Architecture & Scalability
*   **Scalability Rating: High**
    *   The project uses a data-driven approach for vehicle configuration located in `app/src/main/java/com/kooo/evcam/AppConfig.java`.
    *   Adding a new vehicle model is straightforward: it involves defining a new `CAR_MODEL` constant and adding the corresponding camera ID mapping logic.
    *   The `MultiCameraManager` class is designed to handle a variable number of cameras (1 to 4) dynamically, making it adaptable to different hardware configurations (e.g., Lynk & Co 07 vs Galaxy E5).
    *   A "Custom" mode is already implemented, allowing end-users to input camera IDs without code changes, which serves as an excellent prototyping tool.

### 2. Robustness & Code Quality
*   **Robustness Rating: Mixed**
    *   **Resilience:** The app implements strong resilience patterns, including Foreground Services, WorkManager, and a "Watchdog" mechanism to restart recordings if they fail. This is crucial for an automotive app that must run continuously in the background.
    *   **Error Handling:** There is extensive error handling for Camera2 API failures and automatic retries (`checkAndRepairCameras`).
    *   **Testing:** **Critical Gap.** The project lacks automated unit or integration tests (only an empty `ExampleUnitTest` exists). Quality assurance relies entirely on manual testing on actual hardware.
    *   **Security:** The project uses AOSP test keys for signing, which is suitable for personal use but not for secure distribution.

### 3. Potential Issues & Risks
*   **Hardware Dependency:** The app relies heavily on the specific implementation of the Android Camera2 API on the car's head unit. Car manufacturers often have non-standard camera implementations that may cause crashes or preview failures (e.g., specific resolution requirements, color formats).
*   **Performance:** Simultaneous encoding of 4 video streams (especially H.264) places a significant load on the CPU. While the app supports both MediaRecorder (Hardware) and MediaCodec (Software/OpenGL) paths, users with older head units may experience overheating or dropped frames.

---

## Part 2: Customization Guide (How to Add Your Car)

If you want to adapt EVCam for your vehicle, follow these steps.

### Prerequisites: Knowledge & Tools

To effectively develop for this project, you need:

1.  **Hardware**
    *   A laptop (Windows/Mac/Linux).
    *   A USB A-to-A cable (or whatever connects your laptop to your car's USB debug port).
    *   Your car.

2.  **Software & Tools**
    *   **JDK 17 or higher**: Required to build the project.
    *   **Android SDK Platform-Tools**: specifically `adb` (Android Debug Bridge).
    *   **IDE**: Android Studio (recommended) or VS Code (configuration provided).
    *   **Scrcpy**: Highly recommended tool to view and control your car's screen from your laptop.
    *   **Git**: For version control.

3.  **Knowledge**
    *   **Java**: The project is written in Java.
    *   **Android Camera2 API**: Understanding how Android handles camera IDs and surfaces is helpful.
    *   **ADB Commands**: You must be comfortable using the command line to install apps and view logs.

### Step-by-Step: Adding a New Vehicle Model

#### 1. Identify Camera IDs
Before writing code, you need to know which Camera IDs correspond to which physical camera (Front, Back, Left, Right) on your car.

1.  Install the app (Debug version).
2.  Connect your laptop to the car via ADB.
3.  Open the app and select **"Software Settings" -> "Car Model" -> "Custom"**.
4.  Run the following command to see available cameras:
    ```bash
    adb shell dumpsys media.camera
    ```
    *Or simply look at the app logs:*
    ```bash
    adb logcat -s "MultiCameraManager" "CameraService"
    ```
5.  Try different IDs in the "Custom" settings until you identify the correct mapping.

#### 2. Modify `AppConfig.java`
Once you have the IDs, make them permanent in the code.

1.  Open `app/src/main/java/com/kooo/evcam/AppConfig.java`.
2.  Add a new constant for your car:
    ```java
    public static final String CAR_MODEL_MY_CAR = "my_awesome_car";
    ```
3.  Update the `getEnabledRecordingCameras()` or `getCameraId()` logic. Look for the `getCameraId(String position)` method and add a case for your car:

    ```java
    // Inside getCameraId(String position)
    if (CAR_MODEL_MY_CAR.equals(carModel)) {
        switch (position) {
            case "front": return "10"; // Replace with your Front ID
            case "back":  return "11"; // Replace with your Back ID
            case "left":  return "12"; // Replace with your Left ID
            case "right": return "13"; // Replace with your Right ID
            default: return "-1";
        }
    }
    ```
4.  (Optional) Add your model to the Settings UI so you can select it from the menu (requires modifying `SettingsFragment.java` or `AppConfig.java` logic depending on how the list is populated).

#### 3. Build and Install
1.  Connect your laptop to the car.
2.  Build and install the debug version:
    *   **VS Code / Terminal**:
        ```bash
        ./gradlew installDebug
        ```
    *   **Android Studio**: Click the "Run" (Green Arrow) button.

#### 4. Troubleshooting
If the app crashes or shows a black screen:
*   **Check Logs**:
    ```bash
    adb logcat -v time | grep -iE "evcam|Camera"
    ```
*   **Common Errors**:
    *   `Fail to connect to camera service`: The ID might be wrong, or another app is holding the camera.
    *   `configure streams: ... failed`: The resolution might be unsupported. Check `AppConfig.java` resolution settings.

### Useful ADB Commands

*   **Install App**: `adb install -r app-debug.apk`
*   **Uninstall**: `adb uninstall com.kooo.evcam`
*   **Pull Videos**: `adb pull /sdcard/DCIM/EVCam_Video/ .`
*   **Reboot Car OS**: `adb reboot` (Use with caution!)
