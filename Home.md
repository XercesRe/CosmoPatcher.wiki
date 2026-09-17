Welcome to the CosmoPatcher Wiki!

CosmoPatcher (originally Cosmote3GCPatcher) is a utility for the Romanian version of COSMOTE Connect 3G. It also allows users to bypass dead servers by routing connections over Wi-Fi instead of COSMOTE’s dead infrastructure.

[!NOTE]
This project is a work in progress (WIP) and is built strictly for the Romanian version of COSMOTE Connect 3G modems. A Greek modem version will be planned in the future, when hardware is acquired.

# Requirements:
Before you run CosmoPatcher, make sure you have the following ready:

Python: Installed and added to your system PATH.

COSMOTE Connect 3G: Installation of the application/modem software for the target.




# Optional Tools:

Frida: Optional; recommended for advanced patching/nonpatchers.

pyserial: Optional alternative. (Note: pyserial is generally frowned upon if you have Node.js around and is mostly useful if you don't have a physical modem adapter for your PC/laptop).




# CosmoPatcher usage guide:
Install Files: Download and extract all files from the repo to your local machine.

Start the pre-init.bat file from the project root directory.

Select Script: When asked by the interface, enter the name of the script you want to run:

init.py – Runs main program.

tester.py – starts the beta testing environment.





# The Structure:
ㅤ
CosmoPatcher/
│
├── pre-init.bat    # Initial batch launcher script
├── init.py         # Main program execution script
├── tester.py       # Beta testing environment script
└── README.md       # Project overview





# References:

This is the COSMOTE Connect 3G software:
<img width="852" height="598" alt="Screenshot 2026-09-17 163150" src="https://github.com/user-attachments/assets/a2c89840-67a2-4503-8c46-396b31612525" />

This is the program:

<img width="488" height="294" alt="Screenshot 2026-09-17 163219" src="https://github.com/user-attachments/assets/fd277e38-994d-4e0a-ae87-3e96964ccbfd" />