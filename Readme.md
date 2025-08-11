# Reverse Engineering UEFI with Ghidra and efiSeek

This project is part of my IIT Internship and focuses on reverse engineering UEFI firmware using the open-source reverse engineering framework Ghidra along with the efiSeek extension.  
efiSeek is a Ghidra plugin designed specifically for analyzing UEFI images, providing parsers and tools for detailed firmware exploration.

# Project Contents
- efi-seek-master/  - Source code for the efiSeek extension
- Ghidra 10.4/      - Ghidra reverse engineering framework
- Shell EFI File    - Sample .efi binary for testing
- Screenshots/      - Output and analysis results

# Prerequisites
Before starting, make sure you have the following installed:
1. Java Development Kit (JDK) version 17 or later (OpenJDK recommended, Oracle JDK v21 also works)
2. Ghidra 10.4 (or compatible version)
3. efiSeek source code (master branch)
4. A sample EFI binary file for testing (safe, non-proprietary)
5. Gradle (comes bundled with efiSeek build script)
6. Windows environment (for gradlew.bat execution)

# Installation and Setup Steps

1. Install the Java Development Kit (JDK) version 17 or later.  
   Recommended: OpenJDK  
   Download from: https://adoptium.net or use Oracle JDK.

2. Download Ghidra from the official GitHub repository:  
   https://github.com/NationalSecurityAgency/ghidra/releases  
   Unzip it to a preferred directory, for example:  
   C:\Tools\Ghidra

3. Download the efiSeek plugin from GitHub (master branch):  
   https://github.com/Goefi/efi-seek  
   Place the folder in a known location.

4. Set the environment variable GHIDRA_INSTALL_DIR to point to your Ghidra installation directory. Example in Windows PowerShell:  

5. Open a terminal inside the efi-seek-master directory and Run gradlew.bat to build efiseek:  

This will create a .zip build in the dist directory, for example:  
ghidra_10.4_PUBLIC_20231010_efiSeek-master.zip

6. Copy the build .zip file from the dist directory to the Ghidra extensions folder:  

7. Run Ghidra by executing ghidraRun.bat from its root directory.

8. Enable the efiSeek extension inside Ghidra:  
Go to File → Install Extensions → Check "efiSeek" → Restart Ghidra.

9. Open your EFI file in Ghidra.  
The efiSeek analyzer should be automatically selected.  
Press 'A' or go to Analysis → Auto Analyze → Analyze.

# Demonstration
For demonstration purposes, a sample Shell EFI file which was downloaded from Github is analyzed in Ghidra with the efiSeek plugin enabled.  
The analysis reveals UEFI-specific data structures, functions, and firmware details.

# Screenshots
Screenshots showing the analysis results are available in the repository.