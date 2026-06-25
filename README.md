ESP-IDF on Android

«Run the ESP-IDF development environment entirely on an Android smartphone using Termux, Ubuntu (proot), and a TCP ↔ UART bridge.»

---

Overview

This repository documents how to build and monitor ESP32 firmware using only an Android smartphone.

The environment uses:

- Android
- Termux
- Ubuntu (proot)
- ESP-IDF 5.3
- socat
- pySerial (patched)
- TCP ↔ UART Android application

Current status:

Feature| Status
ESP-IDF Installation| ✅
Build| ✅
Serial Monitor| ✅
Firmware Flash| 🚧 Work in Progress

---

Architecture

                 Android Smartphone
──────────────────────────────────────────

                 Termux

                    │

             Ubuntu (proot)

                    │

               ESP-IDF 5.3

                    │

           pySerial (patched)

                    │

            /tmp/ttyesp32

                    │

                 socat

                    │

          TCP 127.0.0.1:6667

                    │

          TCP ↔ UART Android App

                    │

                USB OTG

                    │

               ESP32 / ESP32-S3

---

Requirements

Hardware

- Android smartphone
- USB OTG adapter
- ESP32 or ESP32-S3
- USB cable

Software

- Termux
- Ubuntu (proot)
- ESP-IDF 5.3
- Python 3.14
- socat
- TCP ↔ UART Android application

---

1. Installing Termux

«Do NOT install Termux from Google Play.»

Download the latest version from:

- F-Droid
- GitHub Releases

Update Termux:

pkg update
pkg upgrade

Install required packages:

pkg install \
git \
wget \
curl \
python \
nano \
vim \
openssh \
proot-distro

---

2. Installing Ubuntu

Install Ubuntu:

proot-distro install ubuntu

Start Ubuntu:

proot-distro login ubuntu

Update packages:

apt update
apt upgrade

Install dependencies:

apt install \
git \
wget \
curl \
python3 \
python3-pip \
python3-venv \
build-essential \
cmake \
ninja-build \
ccache \
flex \
bison \
gperf \
pkg-config \
zip \
unzip \
nano \
vim \
socat \
libffi-dev \
libssl-dev \
dfu-util

---

3. Installing ESP-IDF

Clone ESP-IDF:

git clone -b v5.3 --recursive https://github.com/espressif/esp-idf.git

Install:

cd esp-idf

./install.sh

Activate:

source export.sh

Verify installation:

idf.py --version

---

4. Building a Project

Open your project:

cd ~/your_project

Build:

idf.py build

At this point, compilation works normally.

---

5. Installing the Android TCP ↔ UART Application

Install the Android application used as the serial bridge.

Configuration:

Server Mode

Enabled

TCP Port

6667

Baud Rate

115200

Connect the ESP32 using an OTG adapter.

Press:

- Connect UART
- Start TCP Server

---

6. Creating the Virtual Serial Port

Install socat if necessary:

apt install socat

Create the virtual serial port:

socat -d -d \
pty,link=/tmp/ttyesp32,raw,echo=0,mode=666 \
tcp:127.0.0.1:6667

Expected output:

PTY is /dev/pts/X
starting data transfer loop

Keep this terminal running.

---

7. Testing the Bridge

Open another Ubuntu terminal.

Read serial output:

cat /tmp/ttyesp32

Send data:

echo test > /tmp/ttyesp32

Communication should work in both directions.

---

8. Why pySerial Needs a Patch

Ubuntu running inside proot blocks several Linux terminal operations.

Typical errors:

PermissionError: [Errno 13]

Could not exclusively lock port

ioctl(TIOCM_DTR)

ioctl(TIOCM_RTS)

These operations are used by pySerial and prevent ESP-IDF Monitor from opening the serial device.

---

9. Patching pySerial

The following file must be modified:

~/.espressif/python_env/.../site-packages/serial/serialposix.py

Three changes are required.

Disable flock()

Remove exclusive locking.

Reason:

Ubuntu proot does not support locking pseudo terminals.

---

Disable DTR

Replace:

fcntl.ioctl(...)

with:

return

---

Disable RTS

Replace:

fcntl.ioctl(...)

with:

return

---

10. Testing pySerial

import serial

p = serial.Serial(
    "/tmp/ttyesp32",
    115200,
    timeout=1,
    exclusive=False
)

print("Serial opened successfully")

p.close()

Expected output:

Serial opened successfully

---

11. Using ESP-IDF Monitor

Run:

idf.py \
-p /tmp/ttyesp32 \
-b 115200 \
monitor

Expected output:

ESP-IDF Monitor

...
ESP-ROM
...
Application started
...

The serial monitor should now work correctly.

---

12. Firmware Flash

Firmware flashing is still under investigation.

The remaining limitation is automatic reset using:

- DTR
- RTS

Those hardware control signals are currently not exposed by the Android TCP ↔ UART bridge.

---

Current Status

Feature| Status
ESP-IDF Build| ✅
pySerial| ✅
Serial Communication| ✅
ESP-IDF Monitor| ✅
Firmware Flash| 🚧

---

Repository Structure

docs/
├── screenshots/
├── installation.md
├── troubleshooting.md

patches/
├── serialposix.py
├── README_PATCH.md

README.md

---

Troubleshooting

Permission denied

This is caused by unsupported "ioctl()" calls inside Ubuntu proot.

Apply the pySerial patch.

---

Could not exclusively lock port

Disable "flock()" inside "serialposix.py".

---

No serial output

Verify:

- TCP server is running.
- UART is connected.
- "socat" is running.
- "/tmp/ttyesp32" exists.

---

Future Work

- Firmware flashing without DTR/RTS
- Alternative Android USB bridge applications
- Native ESP-IDF support inside Termux
- Automated pySerial patch

---

Contributing

Pull requests are welcome.

If you successfully enable firmware flashing, please open an issue or submit a PR.

---

License

MIT License

---

Author

Arthur Perini

---

Acknowledgments

Thanks to:

- Espressif Systems
- Termux Community
- Ubuntu proot developers
- pySerial maintainers
- Everyone experimenting with embedded development on Android
