# Overview

Firebase Test Lab was used to perform automated UI testing on the STEMM Lab APK using a Robo test. The Robo test automatically explores the app by simulating user interactions without requiring manual scripted test cases.



## Firebase Testing - 21606057
<img width="800" height="400" alt="Screenshot 2026-06-01 at 22-43-44 STEMMApp - matrix-1pe3i8e3l6e4k - Firebase console" src="https://github.com/user-attachments/assets/14599795-2a61-48b0-b951-23f25de87396" />

### Device Used
* Device: Google Pixel 5
* API Level: Android 11 (API 30)
* Locale: English (United States)
* Orientation: Portrait

### Test Results
* Result: Passed
* Failed devices: 0
* Passed devices: 1
* Date: 31/05/2026



## Firebase Testing - 21016836


### Device Used
* Device:
* API Level:
* Locale:
* Orientation:

### Test Results
* Result:
* Failed devices:
* Passed devices:
* Date:



# Test Review

### What Was Tested
The Robo test successfully navigated through the onboarding screens, exploring all interactive elements including the Skip and Done buttons. It verified that the app launches without crashes and that the initial navigation flow is functional.

### Limitations
The automated Robo test was unable to progress beyond the team setup screen. This is because joining a team requires either scanning a QR code with the camera or entering a team code, both of which require human interaction that automated testing cannot do. 
As a result, the core activity screens (Sound Pollution Hunter, Reaction Board, Earthquake Structure) could not be automatically tested via Test Lab.

### Implications
Despite this limitation, Firebase Test Lab proved valuable for verifying app stability on a standardised virtual device. In a production environment, Robo scripts could be written to bypass the camera requirement and test app flows.