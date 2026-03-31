Student Information
Student Name: Amey Sonkhaskar
Registration Number: 24BAI10256
Program: B.Tech Computer Science and Engineering
Specialization: artificial intelligence and machine learning
University: VIT Bhopal University
Course: Operating System
# The Open Source Audit: Apache HTTP Server

## Project Overview
This repository contains a suite of five shell scripts designed to audit, inspect, and analyze an Apache HTTP Server environment on a Debian-based Linux distribution. This is the capstone project for the OSS NGMC Course. 

The scripts perform system identity checks, verify open-source package installations, audit disk space and critical security permissions, analyze server logs for errors, and generate an interactive open-source manifesto.

## Environment Setup & Prerequisites
To run these scripts successfully, the evaluator must be in a Linux environment (Debian/Ubuntu/Kali is recommended) with standard GNU core utilities installed. 

### Dependency Installation
The scripts primarily audit the Apache HTTP Server. Ensure Apache is installed before running the suite:
\`\`\`bash
sudo apt update
sudo apt install apache2
\`\`\`

No additional configuration is required. The scripts utilize built-in Linux commands (`awk`, `grep`, `du`, `dpkg`).

## How to Execute the Project
All scripts are designed to be fully executable directly from the command line. 

### Step 1: Clone the Repository
Open your terminal and clone this project:
\`\`\`bash
git clone 
cd <linux-server-audit>
\`\`\`

### Step 2: Grant Execution Permissions
Before running the scripts, you must make them executable:
\`\`\`bash
chmod +x script1.sh script2.sh script3.sh script4.sh script5.sh
\`\`\`

### Step 3: Run the Scripts

**Script 1: System Identity Report**
Displays fundamental OS, kernel, and user information alongside Linux GPL licensing details.
\`\`\`bash
./script1.sh
\`\`\`

**Script 2: FOSS Package Inspector**
Checks for the installation status of the `apache2` package and provides version/status details.
\`\`\`bash
./script2.sh
\`\`\`

**Script 3: Disk and Permission Auditor**
Scans key system directories (like `/etc/apache2` and `/var/log`) to report on disk usage, ownership, and permissions. 
*Note: Run with standard privileges, but some system directories may show limited access depending on the user environment.*
\`\`\`bash
./script3.sh
\`\`\`

**Script 4: Log File Analyzer**
Reads a specified log file to count and display the occurrences of a specific keyword (defaults to "error"). 
*Note: To analyze system logs like syslog, elevated privileges are required.*
\`\`\`bash
# Usage: ./script4.sh <path-to-log-file> [keyword]
sudo ./script4.sh /var/log/syslog error
\`\`\`

**Script 5: Open Source Manifesto Generator**
An interactive script that takes user input from the terminal to generate and save a personalized open-source philosophy text file.
\`\`\`bash
./script5.sh
\`\`\`