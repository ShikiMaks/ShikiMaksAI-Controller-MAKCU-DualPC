ShikiMaks AI - Console/DualPC MAKCU AI Project
Welcome to the official release of ShikiMaks AI, an advanced, highly optimized computer vision tracking and aim-assist project designed specifically for Console and Dual-PC setups.
⚠️ HARDWARE REQUIREMENT ⚠️
A MAKCU device is strictly required to use this software. This project relies on the MAKCU hardware to translate calculated AI movements into undetectable, hardware-level inputs. The software will not function without it.
screen capture of some sort (whether its a game capture, or you stream via gamepass, psnow , chia, or any other way) this is an opencv project. 
🔧 Supported Firmwares & Credits
To ensure full compatibility, your MAKCU device must be running the supported custom firmware.
Download Firmware: GitHub Releases (v0.5.0)
Firmware Support: Join The S&Box Discord for help and updates.
Special thanks and full credits to OsoCute for the excellent firmware development.
🚀 Key Features
Elite AimKalman2D Smoothing: Advanced lookahead prediction for buttery-smooth, human-like tracking.
Dynamic Recoil Compensation: Automatically adapts pull-down strength based on how long the trigger is held, perfectly countering recoil climb.
Intelligent Pivot Merging: Seamlessly merges head and body detections to prevent jitter and maintain a rock-solid lock.
MAKCU Controller Synergy: Custom deadzone breaking and max-throw capping designed to work with in-game rotational aim assist, not against it.
🛠️ Quick Setup Guide
Extract the .zip file to a dedicated folder on your PC.
Important: Add this folder to your Windows Defender Antivirus exclusions. (Custom AI tools frequently trigger false-positive heuristic flags).
Ensure you have the latest Visual C++ Redistributable installed.
Flash your MAKCU device with the supported firmware (linked above) and check Windows Device Manager to find your assigned COM Port (e.g., COM3).
Open the included shiki_settings.ini file and ensure com_port=COM3 (or your actual port) and baud_rate=4000000 match your device setup.
Run ShikiAI.exe as Administrator.
🔄 Custom Models
You may add your own custom models if you wish! Currently, only .onnx formats are supported. To use a custom model, simply drag and drop your .onnx file into the models folder located in the main ShikiMaks AI directory. The software will automatically detect and load it on startup.
💬 Community & Support
Want to connect with Shiki, leave feedback, report bugs, or ask questions about the AI?
Join our official Discord community here:
👉 Join the ShikiMaks Discord Server https://discord.gg/ptm5BKd4gr
