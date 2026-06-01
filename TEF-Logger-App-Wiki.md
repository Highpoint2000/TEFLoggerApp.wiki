## 1. Introduction
The **TEF Logger App** visualizes, records, and manages FM reception data from TEF668x-based receivers with ESP32 based Firmware from PE5PVB. It connects wirelessly to the receiver, displays live information (frequency, PI, RDS, GPS and more), and stores data in URDS-compatible CSV logs. The app also includes a map viewer with transmitter locations and FMLIST live stream links. Various performance improvements have been integrated to optimize UI rendering and background processing loops.

---

## 2. Requirements
- TEF 668x receiver with recent PE5PVB ESP32 firmware
- Wi-Fi network or hotspot for phone–receiver connection  
- Smartphone with **Android 8.0 or higher**
- *(Optional)* FMLIST OMID & email for [URDS uploads](https://www.fmlist.org/urds/urds_panel.php)

> **The TEF Logger App is currently available **only for the Android operating system**. A port to iOS is not feasible at this time, as both platforms use fundamentally different runtime environments and UI frameworks.*

---

## 3. Installation
1. Install the firmware (from 2.20) on your TEF Receiver → [PE5PVB GitHub](https://github.com/PE5PVB/TEF6686_ESP32/releases)  
2. Download the TEF Logger App (.apk) → [TEFLoggerApp GitHub](https://github.com/Highpoint2000/TEFLoggerApp)  
3. Open the APK and install with package manager 
4. Allow installation from unknown sources  
5. Grant GPS and file permissions  
6. Disable battery optimization  

---

## 4. Connecting to the TEF Receiver

- Make sure that the receiver and smartphone are on the same Wi-Fi network or that the TEF receiver is connected to the smartphone's hotspot 
- Launch the app — it will automatically detect available TEF devices  
- If multiple receivers are found, select via **Menu → TEF Source** 

<img width="230" height="498" alt="image" src="https://github.com/user-attachments/assets/2fd08971-9706-4a90-a1ca-b002cc25671f" />

After startup and a successful connection with the receiver, the app displays the following information on its interface:

- Frequency  
- PI code  
- Signal strength  
- PS (Program Service) information. *(**Tip:** Tapping the PS value displays a popup showing all PS entries stored in the FMDX database and your local AI database)*
- Radio Text (optional)  
- Alternative Frequencies (optional)  
- PTY (optional)
- Station ID (optional)
- Comment (optional)

All displayed values are transmitted in real time from the TEF receiver to the app using the **UDP protocol**.  
In addition, the following **position data** are shown when GPS reception is available:

- Longitude  
- Latitude  
- Altitude  
- Date and UTC time  
- Accuracy (ACC)  

Using this positional data together with the PI code and PS information, the app determines the transmitter site, displays polarization and transmission power data, and calculates both **distance and azimuth**. 

> *The required **TX data** are retrieved via the API from [maps.fmdx.org](https://maps.fmdx.org), which is synchronized weekly with the **FMLIST** database.*

---

## 5. Menu Options

| Menu Item | Description |
|------------|-------------|
| **Lock Screen** | Locks the screen to prevent accidental touches. This new function is highly recommended for devices running Android 14 and below when logging in your pocket. |
| **Log Vibration** | Adds vibration feedback when logging |
| **Log Sound** | Adds audio feedback when logging |
| **Show RT** | Displays Radio Text information |
| **Show AF** | Displays Alternative Frequencies |
| **Show PTY** | Displays program type (PTY) information |
| **Show ID** | Displays station ID |
| **Show Comment** | Displays comment input field |
| **Show Logo** | Enables or disables logo display |
| **TEF Remote** | Enables or disables TEF remote control functions |
| **RDS AI Prediction** | Enables or disables RDS AI Prediction |
| **Show GPS** | Enables or disables GPS information |
| **Log Ident** | Use of the log file for identification |
| **Beta Update** | Information and direct download of beta versions |
| **Switch Theme** | Switches between light and dark theme |
| **Map Radius** | Sets the map display radius |
| **TEF Source** | Selects the TEF receiver |
| **TEF Rename** | Assigns a custom name to the current TEF receiver |
| **URDS Options** | Accesses upload and file management functions |
| **Offline Caching** | Downloads the complete station database for offline use |
| **Map License** | Displays the current license status |
| **About** | Displays app information and version details |
| **Exit** | Closes the application |

---

## 6. Satellite view

To activate the satellite view for position data, tap on the GPS data. An overview of all available satellites will open. The currently received systems are displayed on the left side:

* GPS: GPS
* SBAS: SBAS
* GLO: GLONASS
* QZSS: QZSS
* BDS: BEIDOU
* GAL: GALILEO
* IRNSS: IRNSS

A statistic on the right shows the number of satellites. To close the view, simply tap the satellite display again. 

> *Satellites are only displayed if the device has the necessary reception technology (GPS module). Many tablets without a built-in cellular modem do not have integrated GPS receivers. In these cases, location is determined via network localization.*

<img width="230" height="498" alt="image" src="https://github.com/user-attachments/assets/97af937b-de7e-4ef8-a8f8-38f9ec6115ca" />

---

## 7. Live Map (TX MAP)

- **TX MAP:** Opens the transmitter map  
- **GPS DATA:** Returns to the main display  

The map provides the following functions and visual features:

- Displays **all programs on the current frequency**, sorted by distance  
- Shows your **current position as a red dot**, and, if available, **movement paths as blue dots** - Marks **PI code–identified stations with dashed lines** and **fully identified stations with solid lines**, including additional transmitter data  
- Allows you to **tap any map marker** to open a list of all programs at that location with **direct frequency lookup** - Provides **live streaming functionality** for manual audio synchronization (A/B comparison)  
- Supports **editing of already identified transmitter locations** and **linking of unidentified stations** using the **Log Ident** function
- All displayed map tiles are cached locally and will then be displayed even without an internet connection  

<img width="494" height="232" alt="image" src="https://github.com/user-attachments/assets/a2621ccc-51d6-437c-b4e6-9142556d7347" />

> *Note: To reduce mobile data consumption and network traffic, the WebView and its associated map data are only loaded from the server when the map view is actively displayed.*

**The Live Map (TX MAP) user guide can be downloaded here:** [Download PDF](https://github.com/Highpoint2000/TEFLoggerApp/blob/main/Tutorials/TEF_Logger_tutorial_for_LIVE_MAP_function_english.pdf)

> *Due to an outdated WebView driver on Android 9, map display issues may occur (the map remains white). The only solution is an external APK update (not via Google Play) of Google Chrome (e.g. version 81.0.4044.117 or higher). If only a white map is displayed on other devices/versions, simply restart the app.*

### Map License

After the 14-day trial period, a service fee of €10 per device per year is payable for using the map service. Information on the current license status and activation options can be viewed at any time under the "Map License" menu item. 

<img width="230" height="498" alt="image" src="https://github.com/user-attachments/assets/c7ac7119-5674-4bc5-9d4a-17cc7ed1b2ee" />
<img width="230" height="498" alt="image" src="https://github.com/user-attachments/assets/df0faa32-e92e-4951-a9e0-4881c63cae6f" />

> *Users who do not require the map data can, of course, continue to use the app free of charge. Activation is only valid for using the map display of TX MAP or URDS MAP!*

---

## 8. Logging Functions

At the bottom left of the display, there is a button labeled **MAN LOG**. Pressing this button records all current metadata into a URDS-compliant CSV file. When pressed for the first time, the app asks whether to append the log entries to the last used file or to create a new logbook file. Once a valid GPS signal is available, the button changes its color from **black (NO GPS)** to **green**, indicating that logging is available. When this function is activated, each log entry is confirmed with a vibration or short sound. If the signal is lost for more than 10 seconds in AUTO LOG mode, three signals will be emitted. This repeats every 10 seconds until a new TEF data record is received.

- **Manual Logging:** Tap *MAN LOG* to record the current station data  
- **Auto-Logging:** Long-press *MAN LOG* to start/stop automatic logging  

**Background Logging & CSV Updates:**
- The background logging engine has been significantly revised to support modern foreground service restrictions on **Android 15 & 16**.
- For devices running Android 14 and below, you can utilize the new **Lock Screen** function available in the main menu to prevent accidental touches while logging in your pocket.

- **URDS CSV File Additions:**
  - **Column 45:** Identifies if the log entry was successfully processed by the RDS AI Predictor (1 = Enabled, 0 = Disabled).
  - **Column 46:** Saves the AI predicted PI code (left empty if the AI Predictor is disabled).
  - **Column 47:** Saves the 8-character AI predicted PS data (left empty if the AI Predictor is disabled).
  - **Column 48:** Saves custom user comments input into the UI.
  
*(Note: The raw, unmodified PI and PS data directly from the receiver are logged in the standard URDS columns in the middle of the CSV file).*

> *Logs can be copied to **/Download/URDS/** via the menu function "URDS Options" for further use (see e.g. [Log File Analysis](#17-log-file-analysis)).*

---

## 9. Remote Control

The **TEF Remote Control** is available via **Menu → TEF Remote**. When this option is activated, an additional control panel appears at the bottom of the screen in **portrait mode** and at the **lower left side** in **landscape mode**.  

<img width="200" height="48" alt="image" src="https://github.com/user-attachments/assets/99c80916-fe07-48e9-bd0b-479497eb24dc" />

This panel allows direct control of the currently selected TEF receiver’s core functions:

- Frequency up / down  
- Search up / down  
- Auto Scan on / off  
- Manual Frequency Entry (long press Auto Scan, then enter values like 991, 99.1, 99100 or 99.100). *Manual input is fully supported for the extended range from 68.8 to 108.0 MHz, covering the OIRT band.*

The **“SCAN OFF”** button activates the Auto Scan mode embedded in the TEF firmware.  To indicate an active scan process, the button changes color to **orange** and the label changes to **“SCAN ON.”** Pressing it again stops the scan.  A **long press** on the “SCAN ON/OFF” button opens a dialog for manual frequency entry.

### Configuring Auto Scan Mode

Before using Auto Scan, you must define two frequency limits in the TEF menu **“FM DX Options.”** For example:  
- **MEM 01 → 87.50 MHz** *(or lower, e.g. 68.80 MHz for OIRT band scanning)* - **MEM 02 → 108.00 MHz**

If you want to scan only specific frequencies, save them to additional **MEM** slots and enable the option **“Scan Memory Slots”** in the menu.  

Once Auto Scan is activated in the TEF Logger App, the receiver scans through the defined frequency range.  
Whenever a signal is detected, it pauses for a preset **waiting time** to capture and decode the RDS data.  

To ensure continuous scanning, set the **Auto Scan End** option to **OFF**.  
The **Scan Sensitivity** can be configured separately under **FM Settings** — available values (1–30) define thresholds for signals above 20 kHz.  
A higher number increases the receiver’s sensitivity.

> *The “waiting time” option defines how long the scanner remains on a signal to allow full RDS decoding.  
> A longer time increases the chance of complete station identification (PS and RT), but also lengthens the overall scanning duration.*

---

## 10. Upload and Data Management

Through **URDS Options**, you can access an additional management page where CSV log files can be **copied, deleted, exported and imported**.  

For uploading, several metadata entries must be provided in the input form — for example, the **OMID** and a valid **email address**. Additional information entered here will later be visible in the URDS system and determine the **publication status** of your uploaded log data.  

### **UPLOAD**

Files can be viewed, managed, and integrated into your personal logbook within the **URDS Portal***. During the upload process, a **progress bar** indicates the current transfer status.  

### **DELETE**

This button removes the selected files.  
> *Tip: **Long-pressing** the selection box in front of a file name will **select all entries** at once.* ### **EXPORT**

This function allows you to copy selected log files from the app's working directory to the **/Download/URDS/** folder or share them with another app.

### **IMPORT** This function allows you to copy log files from the local file directory to the working folder, e.g., for URDS upload or map display.
> *Tip: CSV files can also be transferred directly to the app via "Send/Share" without having to import them separately.* \* The URL of the URDS Portal is:  
[https://www.fmlist.org/urds/urds_panel.php](https://www.fmlist.org/urds/urds_panel.php)

---

## 11. Station Logo Control

- **Hold the logo** → Edit mode (wiggle)  
- **+ / –** → Zoom in / out  
- **Drag** → Move logo on the screen  
- **Single tap** → Restore normal size  
- **Double tap** → Reset position  
- **Hold again** → Exit edit mode  

<img width="484" height="243" alt="image" src="https://github.com/user-attachments/assets/c152b832-4c3f-42ab-bc56-521ffde09608" />

> *Station logos are cached locally for faster loading and offline access.*

---

## 12. Station Identification

- If multiple stations share the same PI code, a “+N” indicator appears (e.g., "+3"). *Note: To save space, frequencies with an excessive amount of additional locations (e.g., in Italy) will display this badge as "99+".*
- Tap it to choose the correct one  
- Once selected, the station name, location, and ID update immediately
- A pencil icon allows direct editing of the Station ID

<img width="484" height="243" alt="image" src="https://github.com/user-attachments/assets/d94fe1a0-d58c-48a8-80ac-4b009d13b672" />
<img width="300" height="117" alt="image" src="https://github.com/user-attachments/assets/19550d1f-060a-4fd0-b70f-0cc1426aa40c" />

---

## 13. FMDX Connector

- [FMDX Webserver](https://servers.fmdx.org/) can be directly connected to the TEF Logger app 
- Unlimited number of web server profiles can be added
- Profile selection via swipe function or left/right buttons
- Integrated system logging function
- Optional control of the autoscan function via admin password and scanner plugin available from version 3.9 (https://github.com/Highpoint2000/webserver-scanner) 

<img width="230" height="498" alt="image" src="https://github.com/user-attachments/assets/876f5d28-0819-44e5-a60a-ffb328efa2b6" />

- **FMDX Connector App:** [Download](https://github.com/Highpoint2000/FMDXConnector)

---

## 14. URDS Mapviewer

- Provides a detailed visualization of all logged stations
- Displays transmitter locations, distances, and frequency allocations
- Supports direct uploads and validation with FMLIST data
- All displayed map tiles are cached locally and will then be displayed even without an internet connection  

<img width="580" height="269" alt="image" src="https://github.com/user-attachments/assets/0e0b0d9e-67ea-4597-918c-d9c769d91427" />

- **URDS Mapviewer Guide:** [Download PDF](https://github.com/Highpoint2000/TEFLoggerApp/blob/main/Tutorials/TEF_Logger_tutorial_for_URDS_MAP_function_english.pdf)

### Map License

see capitel 7. Live Map (TX MAP)! 

---

## 15. URDS Log Validator

The **URDS Log Validator** is a powerful integrated tool designed to cross-reference and validate your URDS CSV log files against the live fmdx.org transmitter database. By reading your logs, it assigns a confidence score to each reception, helping you identify which stations you truly received while filtering out incorrect data.

- **Auto & Manual Fixing:** Quickly resolve incomplete or corrupted station metadata (like missing PI codes or fragmented PS names) directly in the app.
- **Deep Integration:** When launched from the TEF Logger App, you can edit comments inline and use the **Save to App** button to sync your enriched, validated log directly back to local storage without manual file handling.
- **Advanced Filtering:** Filter logs by distance, confidence score, country, or specific PI codes.

<img width="580" height="269" alt="image" src="https://github.com/user-attachments/assets/bd4001dc-0cfa-4855-af20-7334ef46f1de" />

👉 **[Read the complete URDS Log Validator Documentation here](https://highpoint.fmdx.org/manuals/urds-log-validator-Documentation.html)**

---

## 16. RDS AI Predictor

The **RDS AI Predictor** enhances the TEF Logger App by acting as an intelligent layer between the receiver hardware and the user interface. Traditional RDS decoders struggle with weak DX signals, often displaying flickering or corrupted text. The AI Predictor solves this by intercepting raw UDP packets and applying a real-time statistical voting engine.

- **Character-Level Voting:** Evaluates incoming fragments character-by-character to mathematically assemble a rock-solid, flicker-free station name, even during severe fading.
- **Garbage Protection & Match:** Validates data against a locally cached, offline FMDX database to instantly reject noise-induced false characters.
- **Hardware Lag Filtering:** Features a 200ms time window filter to prevent stale data from mixing into your new station's display during rapid frequency tuning. 
- **Optimized Processing:** Memory usage and the Anti-Ghost PI filter have been deeply optimized for faster UI rendering.
- **PI Regional Codes:** Fully implements the display and logic for predicting stations utilizing PI Regional Codes (`piReg`).
- **Database Management:** You can now instantly delete your locally learned AI database by tapping the **AI Icon** on the main screen.
- **PS Database Viewer:** By clicking on the **PS value** in the main interface, you can see a detailed popup displaying all PS variants stored in both the FMDX JSON database and your local learned AI database.

<img width="387" height="271" alt="image" src="https://github.com/user-attachments/assets/dc96cc05-9bac-4a20-850a-01362f8ba4da" />

👉 **[Read the complete RDS AI Predictor Technical Documentation here](https://highpoint.fmdx.org/manuals/RDS-AI-Predictor-Documentation.html)**

---

## 17. Log File Analysis

You can analyze your URDS log files from the app using the **web-based URDS Map Viewer**,  
which visualizes your reception results in a clear and interactive map interface:

👉 [Open URDS Map Viewer](https://highpoint.fmdx.org/webtools/URDSMapViewer.html)

<img width="580" height="286" alt="image" src="https://github.com/user-attachments/assets/236a60cd-0fea-47ad-8f32-2f6e4e19a210" />

If you prefer to convert your log files into an **HTML report** with extensive filter and sorting options, you can use the **URDStoHTML Converter** tool. The converter can also correct incorrectly assigned station IDs and thus transmit locations:

👉 [Open URDStoHTML Converter](https://highpoint.fmdx.org/webtools/URDStoHTML.html)

<img width="580" height="290" alt="image" src="https://github.com/user-attachments/assets/97856a96-c698-4db0-95ed-2456fe6ce406" />

---

## 18. Performance Tips
- Keep your TEF firmware and app up to date  
- Disable battery optimization for stable background logging  
- Always allow Wi‑Fi and GPS access  
- Use Offline Caching before operating offline  

---

## 19. Troubleshooting

| Problem | Possible Cause | Solution |
|----------|----------------|-----------|
| No data from TEF | Wrong network or IP, TEF menu is on | Check Wi‑Fi, reselect TEF Source, exit the TEF menu |
| GPS not showing | Location permission disabled | Enable location access |
| Log files missing | Storage permission denied | Allow file access in Android settings |
| Upload fails | Invalid OMID or email | Verify FMLIST credentials |
| App stops logging | Battery optimization active | Disable battery optimization for this app |

---

## 20. Credits
**App Developer:** [Highpoint2000](https://github.com/highpoint2000)   
**Firmware Project:** [PE5PVB – TEF6686_ESP32](https://github.com/PE5PVB/TEF6686_ESP32)  
**Database Integration:** [fmlist.org](https://fmlist.org) / [maps.fmdx.org](https://maps.fmdx.org)  
Developed in collaboration with the international [FM‑DX community](https://fmdx.org/).