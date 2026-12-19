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

<img width="1920" height="1200" alt="Screenshot (6687)" src="https://github.com/user-attachments/assets/cd6a253b-240d-4d6f-ae8f-de51ad850603" />

<img width="1920" height="1200" alt="Screenshot (6688)" src="https://github.com/user-attachments/assets/a2e41c11-d126-4b2e-9db7-f82541ef59f4" />

<img width="1920" height="1200" alt="Screenshot (6689)" src="https://github.com/user-attachments/assets/a4e96d10-6a6c-4847-af25-13ae198bcc6b" />

<img width="1920" height="1200" alt="Screenshot (6690)" src="https://github.com/user-attachments/assets/79255681-8dd9-4b5e-a29c-473a2f0bb7b0" />

<img width="1920" height="1200" alt="Screenshot (6691)" src="https://github.com/user-attachments/assets/f337ee78-2772-4aff-b601-96987c386705" />

<img width="1920" height="1200" alt="Screenshot (6691)" src="https://github.com/user-attachments/assets/a2a4703b-2ae9-4ce8-9668-99deea4646d2" />

<img width="1920" height="1200" alt="Screenshot (6692)" src="https://github.com/user-attachments/assets/7081be8b-e675-4063-8df6-747e64e95860" />

<img width="1920" height="1200" alt="Screenshot (6693)" src="https://github.com/user-attachments/assets/39182ce5-7ae2-4655-8c97-538fd7f90ea1" />

<img width="1920" height="1200" alt="Screenshot (6694)" src="https://github.com/user-attachments/assets/5e0dd60b-fb74-4925-b58f-8ab0927ce596" />

<img width="1920" height="1200" alt="Screenshot (6695)" src="https://github.com/user-attachments/assets/7d6c4383-00c9-42c8-8dfd-d5b7b39750b5" />

<img width="1920" height="1200" alt="Screenshot (6696)" src="https://github.com/user-attachments/assets/a1620249-dedb-4caa-bb56-fcb83ffe702a" />

<img width="1920" height="1200" alt="Screenshot (6697)" src="https://github.com/user-attachments/assets/144b195c-98ce-4b60-8652-74b01e24cc27" />

<img width="1920" height="1200" alt="Screenshot (6698)" src="https://github.com/user-attachments/assets/259e31d4-a0eb-4045-b65b-a94980469dd7" />

<img width="1920" height="1200" alt="Screenshot (6699)" src="https://github.com/user-attachments/assets/ddf41895-0617-45e2-be00-b5339c7c26f1" />

<img width="1920" height="1200" alt="Screenshot (6700)" src="https://github.com/user-attachments/assets/296fa5cd-1192-4499-8cf6-7e2ec8f563ca" />

<img width="1920" height="1200" alt="Screenshot (6701)" src="https://github.com/user-attachments/assets/9310f747-483a-4b82-95ba-5f8e51ca914a" />

<img width="1920" height="1200" alt="Screenshot (6702)" src="https://github.com/user-attachments/assets/62dd3d55-dc17-4782-b748-ccdf768f4f48" />

<img width="1920" height="1200" alt="Screenshot (6703)" src="https://github.com/user-attachments/assets/7d74a8a8-439b-4fcb-aba9-247987e3d911" />

<img width="1920" height="1200" alt="Screenshot (6704)" src="https://github.com/user-attachments/assets/0830e97d-dff1-4359-aff4-9c6c22a0e543" />

### 2. MDE device onboarding screenshot.


<img width="1920" height="1200" alt="Screenshot (6707)" src="https://github.com/user-attachments/assets/766a2478-9a72-4f16-a019-3b114f2316e7" />

<img width="1920" height="1200" alt="Screenshot (6708)" src="https://github.com/user-attachments/assets/2bf04c1c-bc86-4524-a08e-a2a239f1c725" />

<img width="1920" height="1200" alt="Screenshot (6709)" src="https://github.com/user-attachments/assets/377f1e16-6e9e-4c13-9e31-9ecd77f2322a" />

<img width="1920" height="1200" alt="Screenshot (6710)" src="https://github.com/user-attachments/assets/3ee6fc29-7e3a-4868-a5bf-cf3f682d6c04" />

<img width="1920" height="1200" alt="Screenshot (6711)" src="https://github.com/user-attachments/assets/74ede71b-8474-4e3c-b82a-316d2d131b3b" />

<img width="1920" height="1200" alt="Screenshot (6712)" src="https://github.com/user-attachments/assets/d40875a4-74df-43d4-aa05-600957579913" />

<img width="1920" height="1200" alt="Screenshot (6713)" src="https://github.com/user-attachments/assets/64ffd326-7dac-4666-b4a1-16fb957a8153" />

<img width="1920" height="1200" alt="Screenshot (6714)" src="https://github.com/user-attachments/assets/a9524f3d-92ee-478d-9615-913c2673cf51" />

<img width="1920" height="1200" alt="Screenshot (6715)" src="https://github.com/user-attachments/assets/6f4fa321-86bd-4657-9706-4e9b2fc854c2" />

<img width="1920" height="1200" alt="Screenshot (6716)" src="https://github.com/user-attachments/assets/31029c05-0c11-4260-9148-32b38ebf9f8a" />

<img width="1920" height="1200" alt="Screenshot (6717)" src="https://github.com/user-attachments/assets/9f84785d-26d3-4c63-b152-f2632d51a276" />

<img width="1920" height="1200" alt="Screenshot (6718)" src="https://github.com/user-attachments/assets/9e99b7fa-9d9d-4d47-8cea-8c8b4263e258" />

<img width="1920" height="1200" alt="Screenshot (6719)" src="https://github.com/user-attachments/assets/e10aeb2c-a9a4-4b27-893b-4ca315a288a8" />

<img width="1920" height="1200" alt="Screenshot (6720)" src="https://github.com/user-attachments/assets/3470d586-e1c1-4160-b3fd-13e1ecbff1a1" />






















