# Brute-Force-Attack-Investigation

## Why I built it:

I wanted to get practical experience with Splunk and understand how failed login attempts can be investigated to identify a possible brute force attack.

## Objective:

Use sample Windows Security Event Logs to identify repeated failed login attempts, investigate the activity and determine whether it was malicious.

## What I used:

•	Splunk Cloud

•	Windows Security Event Logs (Event ID 4625)

•	Excel file containing sample log data

•	SPL (Search Processing Language)

•	IP address analysis

## What I did:

•	Uploaded the sample Windows Security Event Logs into Splunk Cloud

•	Wrote an SPL query to find failed login attempts using Event ID 4625

•	Used the stats command to count failed login attempts against each account

•	Applied a threshold of five or more failed attempts to find suspicious activity

•	Checked the failure reason, Status Code and Sub Status Code to understand why the login attempts were unsuccessful

•	Reviewed the Caller Process Name and Logon Type for additional context

•	Investigated the source IP address and found that it was malicious

•	Based on the findings, confirmed the activity as a True Positive

## SPL Query Used:

EventCode=4625

| stats count by Failure_Account_Name

| where count >= 5

## What I learned:

•	How to use Splunk Cloud to investigate security events

•	How to write basic SPL queries to find repeated login failures

•	How to investigate Windows authentication events

•	How to interpret Status Codes and Sub Status Codes

•	How to use IP address analysis as part of an investigation

•	How to identify suspicious login activity and determine whether it is a True Positive

## Outcome:

Used Splunk Cloud to identify repeated failed login attempts and investigate the activity further. By reviewing the authentication details and analysing the source IP address, I identified the IP as malicious and classified the activity as a True Positive.


## Evidence:

•	SPL query

•	Splunk search result screenshots

•	Sample Windows Security Event Logs

•	Authentication failure analysis

•	IP address investigation findings

•	Investigation screenshots

IMPORANT NOTE: Please refer to the "Steps" section, which is followed after this, to see the Evidence mentioned above.

## Steps:

<img width="1920" height="1200" alt="Screenshot (6784)" src="https://github.com/user-attachments/assets/7aec0436-0a2c-41c7-89ff-d8784a404986" />

<img width="1920" height="1200" alt="Screenshot (6785)" src="https://github.com/user-attachments/assets/4d2d4c3f-9fb6-46d2-bc8e-f8bfa62afa0c" />

<img width="1920" height="1200" alt="Screenshot (6786)" src="https://github.com/user-attachments/assets/2bce9b57-a857-478f-a0c1-330b6d28d429" />

<img width="1920" height="1200" alt="Screenshot (6789)" src="https://github.com/user-attachments/assets/43bcc70d-a82b-4df0-893e-b00cdc2f0b0d" />

<img width="1920" height="1200" alt="Screenshot (6790)" src="https://github.com/user-attachments/assets/e8f40527-7117-4ed9-b8e8-8f24fec5a11b" />

<img width="1920" height="1200" alt="Screenshot (6791)" src="https://github.com/user-attachments/assets/abe2abb9-a33f-430b-8a6a-4e70e87a639e" />

<img width="1920" height="1200" alt="Screenshot (6792)" src="https://github.com/user-attachments/assets/d1ffd1f8-1800-4826-9938-38b16eaa7771" />

<img width="1920" height="1200" alt="Screenshot (6793)" src="https://github.com/user-attachments/assets/703464c4-4f0b-4578-8f4a-ec012a428078" />

<img width="1920" height="1200" alt="Screenshot (6794)" src="https://github.com/user-attachments/assets/57a0b2e9-de07-495f-9c7c-89bb416abaca" />

<img width="1920" height="1200" alt="Screenshot (6795)" src="https://github.com/user-attachments/assets/6a144372-7e53-4194-8d76-6be696a7573b" />

<img width="1920" height="1200" alt="Screenshot (6796)" src="https://github.com/user-attachments/assets/47cb308d-e0f0-474d-8696-9964d8b35932" />

<img width="1920" height="1200" alt="Screenshot (6797)" src="https://github.com/user-attachments/assets/b5598edc-4762-4675-b171-b353e9df6bdd" />

<img width="1920" height="1200" alt="Screenshot (6798)" src="https://github.com/user-attachments/assets/64a527af-c0d2-4432-b993-0a0597411a50" />

<img width="1920" height="1200" alt="Screenshot (6799)" src="https://github.com/user-attachments/assets/3b28c88d-58c2-40d2-8306-58e125b18da4" />

<img width="1920" height="1200" alt="Screenshot (6800)" src="https://github.com/user-attachments/assets/a588f740-0c45-412e-a829-75e4f0ba05c4" />

<img width="1920" height="1200" alt="Screenshot (6801)" src="https://github.com/user-attachments/assets/c6574920-dc74-41c6-a084-39d1e90f60ee" />

<img width="1920" height="1200" alt="Screenshot (6802)" src="https://github.com/user-attachments/assets/6f713336-2b71-4b8a-8964-fa51351b4426" />

<img width="1920" height="1200" alt="Screenshot (6803)" src="https://github.com/user-attachments/assets/3a6afde6-f853-479c-86d6-fa44c9fe6a40" />

<img width="1920" height="1200" alt="Screenshot (6843)" src="https://github.com/user-attachments/assets/1168de96-62f0-4b28-8873-fa725842dcc0" />

<img width="1920" height="1200" alt="Screenshot (6844)" src="https://github.com/user-attachments/assets/fa6969ef-8d56-4737-b8c9-01cdb980876e" />

<img width="1920" height="1200" alt="Screenshot (6845)" src="https://github.com/user-attachments/assets/9e72ddae-1365-4bc3-bda9-2c09afc9d452" />

<img width="1920" height="1200" alt="Screenshot (6846)" src="https://github.com/user-attachments/assets/7fc7ee85-72df-459a-bf8f-bece367d68df" />

<img width="1920" height="1200" alt="Screenshot (6847)" src="https://github.com/user-attachments/assets/3b3765a8-6c51-4101-8823-13637c2cc082" />

<img width="1920" height="1200" alt="Screenshot (6848)" src="https://github.com/user-attachments/assets/5e0b48a3-c076-49d2-a4aa-b2a1f88f9988" />

<img width="1920" height="1200" alt="Screenshot (6849)" src="https://github.com/user-attachments/assets/cc18ff5c-968c-470e-8e4f-f93e3f972e64" />

<img width="1920" height="1200" alt="Screenshot (6853)" src="https://github.com/user-attachments/assets/95670782-2064-4c35-9811-14cc35828762" />

<img width="1920" height="1200" alt="Screenshot (6850)" src="https://github.com/user-attachments/assets/8108823f-3f3a-4e89-afd8-70bba239635d" />

<img width="1920" height="1200" alt="Screenshot (6851)" src="https://github.com/user-attachments/assets/d42e307b-3992-4b47-b4ab-545296517491" />

<img width="1920" height="1200" alt="Screenshot (6852)" src="https://github.com/user-attachments/assets/08fcbbe0-74b8-4fab-b628-fe0c192d8b4d" />































