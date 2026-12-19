# HOME-SOC-THREAT-DETECTION-LAB

## Why I built it:

I wanted to get hands-on experience with Microsoft Defender for Endpoint and understand how suspicious activity is detected and investigated in a real-world SOC environment.

## Objective:
Set up a Windows machine in AWS, connect it to Microsoft Defender for Endpoint, generate a test alert and investigate the activity.

## What I used:

•	AWS EC2 (Windows VM)

•	Microsoft Defender for Endpoint

•	PowerShell

•	VirusTotal


## What I did:

•	Created a Windows EC2 instance in AWS.

•	Downloaded and ran the MDE onboarding package to connect the machine to Defender.

•	Ran a PowerShell test script to generate a detection alert.

•	Opened the alert in the Microsoft Defender portal and reviewed its timeline.

•	Traced the process activity from cmd.exe to powershell.exe.

•	Analysed the PowerShell command and identified suspicious parameters such as ExecutionPolicy Bypass and Hidden WindowStyle.

•	Investigated the command's attempt to download and run an executable named invoice.exe.

•	Checked the file details, SHA1 hash and VirusTotal results.

•	Reviewed the user, device and other activity associated with the alert.

•	Documented the investigation and closure notes.

## What I learned:

•	Setting up Windows machines in AWS.

•	Onboarding devices into Microsoft Defender for Endpoint.

•	Investigating endpoint security alerts.

•	Analysing PowerShell commands and process activity.

•	Checking file hashes and Virus Total results.

•	Understanding alert classification and resolution.

## Outcome:
Successfully connected an AWS Windows machine to Microsoft Defender for Endpoint and generated a test alert using PowerShell.

Investigated the alert, reviewed the process activity and identified the suspicious command-line behaviour. Confirmed that the activity was part of my own controlled testing and not an actual malware infection or confirmed compromise.

## Evidence:

•	AWS EC2 instance screenshots.

•	MDE device onboarding screenshot.

•	Security alert screenshot.

•	Alert timeline and process investigation.

•	Virus Total results.

•	Investigation and closure notes.

IMPORANT NOTE: Please refer to the "Steps" section, which is followed after this, to see the AWS EC2 instance screenshots, MDE device onboarding screenshot, Security alert screenshot, Alert timeline and process investigation, Virus Total results and Investigation and closure notes.

## Steps:

### 1. AWS EC2 instance screenshots.

<img width="1920" height="1200" alt="Screenshot (6686)" src="https://github.com/user-attachments/assets/c55d6bbf-371a-40db-9384-84767600c5ef" />





