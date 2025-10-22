## Table of Contents
1. [Introduction](#1-introduction)
2. [Requirements](#2-requirements)
3. [Installation](#3-installation)
4. [Connecting to the TEF Receiver](#4-connecting-to-the-tef-receiver)
5. [Menu Options](#5-menu-options)
6. [Map and GPS Features](#6-map-and-gps-features)
7. [Logging Functions](#7-logging-functions)
8. [Remote Control](#8-remote-control)
9. [Upload and Data Management](#9-upload-and-data-management)
10. [Station Logo Control](#10-station-logo-control)
11. [Station Identification](#11-station-identification)
12. [URDS Mapviewer](#12-urds-mapviewer)
13. [Performance Tips](#13-performance-tips)
14. [Troubleshooting](#14-troubleshooting)
15. [Credits](#15-credits)

---

## 1. Introduction
The **TEF Logger App** visualizes, records, and manages FM reception data from TEF6686-based receivers with ESP32 based Firmware from PE5PVB.  
It connects wirelessly to the receiver, displays live information (frequency, PI, RDS, GPS and more), and stores data in URDS-compatible CSV logs.  
The app also includes a map viewer with transmitter locations and FMLIST live stream links.

---

## 2. Requirements
- A TEF receiver with recent PE5PVB ESP32 firmware → [GitHub Releases](https://github.com/PE5PVB/TEF6686_ESP32/releases)
- A Wi‑Fi network or hotspot for phone–receiver connection  
- Android 8.0 or higher  
- *(Optional)* FMLIST OMID & email for [URDS uploads](https://www.fmlist.org/urds/urds_panel.php)

---

## 3. Installation
1. Install the firmware → [PE5PVB GitHub](https://github.com/PE5PVB/TEF6686_ESP32/releases)  
2. Download the TEF Logger App (.apk) → [TEFLoggerApp GitHub](https://github.com/Highpoint2000/TEFLoggerApp)  
3. Install and open the APK  
4. Allow installation from unknown sources  
5. Grant GPS and file permissions  
6. Disable battery optimization  

---

## 4. Connecting to the TEF Receiver
Ensure the receiver and smartphone are on the same Wi‑Fi network.  
Launch the app — it will automatically detect available TEF devices.  
If multiple receivers are found, select via **Menu → TEF Source**.  
Live frequency, PI, and RDS data will appear immediately.

<img width="230" height="498" alt="image" src="https://github.com/user-attachments/assets/2fd08971-9706-4a90-a1ca-b002cc25671f" />


---

## 5. Menu Options

| Menu Item | Description |
|------------|-------------|
| **Log Vibration** | Adds vibration feedback when logging |
| **Log Sound** | Adds audio feedback when logging |
| **Show RT** | Displays Radio Text information |
| **Show AF** | Displays Alternative Frequencies |
| **Show PTY** | Displays program type (PTY) information |
| **Show ID** | Displays Station ID |
| **Show Logo** | Enables or disables logo display |
| **TEF Remote** | Enables or disables TEF remote control functions |
| **Show GPS** | Enables or disables GPS information |
| **Log Ident** | Use of the log file for identification |
| **Switch Theme** | Switches between light and dark theme |
| **Map Radius** | Sets the map display radius |
| **TEF Source** | Selects the TEF receiver |
| **TEF Rename** | Assigns a custom name to the current TEF receiver |
| **URDS Options** | Accesses upload and file management functions |
| **Recreate Cache** | Downloads station database for offline use |
| **About** | Displays app information and version details |
| **Exit** | Closes the application |

---

## 6. Map and GPS Features

### 6.1 Map View
- **TX MAP:** Opens transmitter map  
- **GPS DATA:** Returns to main display  
- The map shows your current position, logged coordinates, and identified stations
- Solid lines → Fully identified stations (with Station ID)  
- Dashed lines → PI-identified stations  
- Tap any marker to list all stations at that location.  
- Selecting a program opens its detailed data and, if available, the live stream

<img width="494" height="232" alt="image" src="https://github.com/user-attachments/assets/a2621ccc-51d6-437c-b4e6-9142556d7347" />

**The Live Map (TX MAP) user guide can be downloaded here:** [Download PDF](https://github.com/Highpoint2000/TEFLoggerApp/blob/main/Tutorials/TEF_Logger_tutorial_for_LIVE_MAP_function_english.pdf)  

### 6.2 GPS Display
- GPS coordinates and altitude are displayed on the main screen  
- You can hide GPS data via **Menu → Show GPS** to make room for other information

<img width="269" height="148" alt="image" src="https://github.com/user-attachments/assets/ceb8dfbe-cbec-4730-9b18-04d162a4bf3e" />

---

## 7. Logging Functions

- **Manual Logging:** Tap *MAN LOG* to record the current station data
- **Auto‑Logging:** Long‑press *MAN LOG* to start automatic logging
- Logs can be copied to **/Download/URDS/**

---

## 8. Remote Control
Activate via **Menu → TEF Remote** to control the receiver:
- Frequency up / down  
- Search up / down  
- Auto Scan on / off  
- Manual Frequency Entry (long press Auto Scan, then enter 99.1 or 99100)

<img width="200" height="48" alt="image" src="https://github.com/user-attachments/assets/99c80916-fe07-48e9-bd0b-479497eb24dc" />


---

## 9. Upload and Data Management
- Access upload functions via **Menu → URDS Options** 
- Enter your OMID and email to enable upload to FMLIST 
- Copied and merged CSV files are saved in **/Download/URDS/**  

<img width="219" height="474" alt="image" src="https://github.com/user-attachments/assets/fac9936a-2d17-41a4-b0d9-16fd9dbe6051" />

## 10. Station Logo Control
- **Hold the logo** → Edit mode (wiggle)  
- **+ / –** → Zoom in / out  
- **Drag** → Move logo on the screen  
- **Single tap** → Restore normal size  
- **Double tap** → Reset position  
- **Hold again** → Exit edit mode  


<img width="484" height="243" alt="image" src="https://github.com/user-attachments/assets/c152b832-4c3f-42ab-bc56-521ffde09608" />


Station logos are cached locally for faster loading and offline access.

---

## 11. Station Identification
- If multiple stations share the same PI code, a “+N” indicator appears
- Tap it to choose the correct one  
- Once selected, the station name, location, and ID update immediately
- A pencil icon allows direct editing of the Station ID

<img width="484" height="243" alt="image" src="https://github.com/user-attachments/assets/d94fe1a0-d58c-48a8-80ac-4b009d13b672" />
<img width="300" height="117" alt="image" src="https://github.com/user-attachments/assets/19550d1f-060a-4fd0-b70f-0cc1426aa40c" />

---

## 12. URDS Mapviewer
- Provides a detailed visualization of all logged stations
- Displays transmitter locations, distances, and frequency allocations
- Supports direct uploads and validation with FMLIST data

<img width="580" height="269" alt="image" src="https://github.com/user-attachments/assets/0e0b0d9e-67ea-4597-918c-d9c769d91427" />

- **URDS Mapviewer Guide:** [Download PDF](https://github.com/Highpoint2000/TEFLoggerApp/blob/main/Tutorials/TEF_Logger_tutorial_for_URDS_MAP_function_english.pdf)
---

## 13. Performance Tips
- Keep your TEF firmware and app up to date  
- Disable battery optimization for stable background logging  
- Always allow Wi‑Fi and GPS access  
- Use Recreate Cache before operating offline  

---

## 14. Troubleshooting

| Problem | Possible Cause | Solution |
|----------|----------------|-----------|
| No data from TEF | Wrong network or IP | Check Wi‑Fi, reselect TEF Source |
| GPS not showing | Location permission disabled | Enable location access |
| Log files missing | Storage permission denied | Allow file access in Android settings |
| Upload fails | Invalid OMID or email | Verify FMLIST credentials |
| App stops logging | Battery optimization active | Disable battery optimization for this app |

---

## 15. Credits
**App Developer:** [Highpoint2000](https://github.com/highpoint2000)   
**Firmware Project:** [PE5PVB – TEF6686_ESP32](https://github.com/PE5PVB/TEF6686_ESP32)  
**Database Integration:** fmlist.org / maps.fmdx.org  
Developed in collaboration with the international [FM‑DX community](https://fmdx.org/).

