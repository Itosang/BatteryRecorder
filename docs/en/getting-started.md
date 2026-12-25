# Getting Started

## 1. Start the Service First

Choose Root or ADB on the home screen or during initial setup. Use App mode only if the privileged service cannot access the required low-level APIs.

- **Root or ADB** records in a separate privileged process. You can close the app. For ADB, use the command with `nohup` when possible.
- **App** starts a foreground service in BatteryRecorder and uses Android system APIs. Allow the app to run in the background.

### Using App mode

1. Choose **App**, grant BatteryRecorder **usage access** in system settings, and return to the app. Revoking access stops recording and saves the record. Start recording again manually after restoring access.
2. Allow notifications to see live power readings. Each App session starts with live notifications enabled. Turning live readings off leaves a basic foreground service notification. Recording works even if you deny notification permission.
3. Optionally enable **Accessibility enhancement** under Recording & sampling in Settings. When connected, it takes priority for foreground app detection and hosts the power overlay. Otherwise, BatteryRecorder uses usage events for detection and needs permission to display the overlay over other apps.

During App recording, Accessibility enhancement also keeps a 0×0 accessibility window to support background operation. It removes the window when recording stops, when Root or ADB takes over, or when accessibility disconnects.

## 2. Confirm Recording on the Home Screen

After the service starts, the home screen displays:

- Current record
- Charging summary or Discharging summary
- Battery life prediction card

> The battery life prediction entry is hidden while the device is charging.

## 3. Required Setup

Open Settings and check these items first:

- Calibration-related options under Battery calibration. See [Calibration](calibration.md).
- Exclude high-load apps under Battery life prediction. See [Excluding High-load Apps](high-load-apps.md).

> The first group determines whether **power readings** are correct, while the second keeps **battery life predictions** accurate.

## 4. Where to Go Next

- To change the discharge sign or the energy unit on discharge record details, use Battery calibration in Settings
- To change the theme, open Theme settings under General
- To exclude games or other high-load apps, read [Excluding High-load Apps](high-load-apps.md)
- To adjust sampling, writing, or segmentation, open Recording & sampling in Settings
- If screen state detection is incorrect, enable screen state polling in Compatibility settings under Recording & sampling. For foreground app detection, enable foreground app polling in Root or ADB mode, or Accessibility enhancement in App mode
- If no notification appears after enabling Realtime notification, open Notifications & alerts. Choose Manage app notifications in App mode or Manage Shell notification in Root or ADB mode
- To adjust log retention or log level, open the Logs section
- To understand prediction results, read [Battery Life Prediction](prediction.md)
- To manage history files, read [History](history.md)
- To learn chart interactions, read [Record Detail Charts](record-detail.md)
