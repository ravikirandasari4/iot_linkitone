# iot_linkitone
LinkIt ONE GSM and Bluetooth communication demos for IoT applications

# LinkIt ONE IoT Communication Demos

This repository contains LinkIt ONE projects and libraries for IoT communication using GSM and Bluetooth.

## Repository description

LinkIt ONE GSM and Bluetooth communication demos for IoT applications: SMS control, message handling, and wireless data exchange.

## Project overview

The repository is organized into two main modules:

- `Linkit ONE GSM`
  - GSM/SMS support for LinkIt ONE
  - Includes `LSMS.cpp` and `LGSM.h` for sending SMS messages, checking SIM readiness, and reading unread SMS
  - Contains a simple user-driven SMS send flow with confirmation

- `Linkit ONE BT`
  - Bluetooth support for LinkIt ONE
  - Includes `LBT.cpp`, `LBTServer.cpp`, `LBTClient.cpp`, and headers
  - Provides Bluetooth server/client classes and data transfer logic for wireless communication

## Key features

- GSM SMS send support with LinkIt ONE APIs
- SIM initialization and SMS readiness checks
- Bluetooth server/client communication classes
- Modular source code for building LinkIt ONE IoT applications

## Folder structure

```
/Linkit ONE GSM
  ├─ LGSM.h
  ├─ LSMS.cpp
  ├─ LVoiceCall.cpp
  ├─ pseudoLogic_gsm.txt
  ├─ PseudoLogic_gsm.doc

/Linkit ONE BT
  ├─ LBT.cpp
  ├─ LBT.h
  ├─ LBTClient.cpp
  ├─ LBTClient.h
  ├─ LBTServer.cpp
  ├─ LBTServer.h
  ├─ F235HOCII3H9GMI.apk
  ├─ Linkit Bluetooth Demo.docx
```

## How to use

1. Open the LinkIt ONE project in the Arduino IDE or compatible environment.
2. Load the appropriate folder depending on the feature you want to test:
   - `Linkit ONE GSM` for SMS functionality
   - `Linkit ONE BT` for Bluetooth communication
3. Ensure the LinkIt ONE board is connected and the correct port is selected.
4. Build and upload the code to the LinkIt ONE.
5. Use the serial monitor to interact with the GSM SMS flow or Bluetooth client/server example.

## Notes

- The current repository content focuses on LinkIt ONE GSM and Bluetooth communication.
- There is no explicit FTP implementation present in the source files, despite the folder name.
- Use this repo as a base for IoT wireless communication experiments and expand it with FTP, HTTP, or sensor integrations as needed.

## License

The included MediaTek LinkIt ONE source files use the GNU Lesser General Public License (LGPL), as indicated in the source headers.