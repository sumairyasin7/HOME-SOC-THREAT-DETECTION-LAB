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

### 3. Security alert screenshot.

<img width="940" height="201" alt="image" src="https://github.com/user-attachments/assets/5c37278b-1135-431e-a930-0906d18ecde1" />

<img width="821" height="534" alt="image" src="https://github.com/user-attachments/assets/516b2d68-e925-444c-a589-66d0f71820a3" />

Assign the alert under your name:

<img width="940" height="457" alt="image" src="https://github.com/user-attachments/assets/4730989b-8942-4a40-92fc-faa6683830f1" />

<img width="940" height="588" alt="image" src="https://github.com/user-attachments/assets/d5f9eb3c-3731-4340-9f42-e746e4949564" />

<img width="940" height="588" alt="image" src="https://github.com/user-attachments/assets/a512f066-8e44-4c34-ba81-cb556c74ca4d" />

<img width="940" height="588" alt="image" src="https://github.com/user-attachments/assets/6f78d1c2-a70f-491f-b4a4-7010f78ea720" />

<img width="940" height="588" alt="image" src="https://github.com/user-attachments/assets/d91691d3-6bc1-4e48-a67e-d5dec5b8bdc3" />

### 4. Alert timeline and process investigation.

<img width="940" height="588" alt="image" src="https://github.com/user-attachments/assets/9b6417d8-b0e2-456a-8276-dcfb2553a52b" />

<img width="940" height="588" alt="image" src="https://github.com/user-attachments/assets/a1ce1a31-b620-4ecd-9498-424bacb5b90c" />

<img width="940" height="588" alt="image" src="https://github.com/user-attachments/assets/049d39e5-f05b-4059-85fd-13ea09645e80" />

<img width="940" height="588" alt="image" src="https://github.com/user-attachments/assets/43f32f9c-91bc-47ee-b660-951f233a45b3" />

<img width="940" height="588" alt="image" src="https://github.com/user-attachments/assets/1fdae89e-5a6e-46ca-8cc2-9bc9d0604e08" />

<img width="940" height="588" alt="image" src="https://github.com/user-attachments/assets/11d0cf7c-6b44-46a4-98d8-3200bdc65905" />

<img width="940" height="588" alt="image" src="https://github.com/user-attachments/assets/b9ac35b0-0d3d-4642-a0a5-27631205745a" />

<img width="940" height="588" alt="image" src="https://github.com/user-attachments/assets/73a6bd42-24c7-45fa-99cb-6d9b70bcb142" />

<img width="940" height="588" alt="image" src="https://github.com/user-attachments/assets/b7ea7fc7-2e8b-4fb7-8fef-ba1ae7d3bf1f" />

User – Administrator

Device - ec2amaz-qp2jpfa
File path - C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe

SHA1 - b7a45478a19f9f084698611e89dfe354270cfcd3

File size - 491.52 KB

Virus Total detection ratio – 0/69

### Analysis:

During investigation, the alert timeline showed that cmd.exe (PID: 6024) initiated a PowerShell process (PID: 8056).

The PowerShell command line contained the following suspicious execution parameters:

•	-ExecutionPolicy Bypass: Bypasses the configured PowerShell execution policy.

•	-WindowStyle Hidden: Executes PowerShell with a hidden window.

•	$ErrorActionPreference = 'silentlycontinue': Suppresses non-terminating error messages.

•	System.Net.WebClient: Uses the .NET WebClient class to download a file.

•	DownloadFile: Attempts to download an executable named invoice.exe.

•	Start-Process: Attempts to execute the downloaded executable.

The command referenced hxxp[://]127[.]0[.]0[.]1/1[.]exe as the download source and C:\test-WDTAP-test\invoice.exe as the destination path.

### Additional observations:

•	The PowerShell process was executed with High integrity level.

•	The associated user was EC2AMAZ-QP2JPFA\Administrator.

•	The PowerShell executable was located in the legitimate Windows System32 directory.

•	Its digital signature was verified as Microsoft Windows.

•	VirusTotal showed a detection ratio of 0/69 for the PowerShell executable.

•	The alert also contained a remote execution indicator, with the remote session initiator IP recorded as 10.81.85.182.

### Action Taken:

Investigated and analysed the MDE alert generated during the controlled PowerShell detection test in the AWS EC2 home lab.

Confirmed that the suspicious PowerShell command was intentionally executed to validate Microsoft Defender for Endpoint detection and alert generation capabilities.

The command demonstrated suspicious behaviours, including execution policy bypass, hidden PowerShell execution, an executable download attempt and a subsequent process execution attempt.

The activity was identified as expected test activity rather than an actual security incident.

### Next step:

No further remediation was required for this controlled test, subject to verification that no unintended executable was downloaded or executed and that no additional suspicious activity occurred.

Final disposition: Benign Positive – Authorized Security Testing.

Closure reason: Alert generated by an intentionally executed PowerShell detection test for home lab validation.


























