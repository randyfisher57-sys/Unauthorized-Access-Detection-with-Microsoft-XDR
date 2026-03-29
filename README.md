# Unauthorized-Access-Detection-with-Microsoft-XDR

## Objective

Created a custom Microsoft XDR alert on a Windows 11 endpoint to detect failed login attempts to the administrative account from unknown IP addresses, simulating potential unauthorized access. The project involved monitoring logon events, generating alerts, and investigating triggered incidents, including analyzing the source and assessing potential threats. This hands-on lab allowed for practicing incident response workflows, alert tuning, and threat hunting, showcasing practical SOC analyst skills in endpoint security and proactive detection.

### Skills Learned

- Developed and deployed custom detection rules in Microsoft XDR to identify suspicious authentication activity
- Analyzed failed login events using Advanced Hunting queries (KQL) to detect potential brute-force attacks
- Practiced incident investigation workflows, including identifying source IPs and evaluating potential threats

## Tools Used

- Microsoft Defender for Endpoint (Microsoft XDR) – Endpoint detection, alerting, and incident investigation
- Microsoft 365 Defender Portal – Centralized interface for monitoring alerts and incidents
- Kusto Query Language (KQL) – Used in Advanced Hunting to query and analyze log data
- Windows 11 – Endpoint environment used for attack simulation and testing
- Advanced Hunting (XDR) – Investigated logs such as DeviceLogonEvents
- Custom Detection Rules (XDR) – Created alerts for failed admin login attempts

  ## Lab Set Up


<img width="959" height="445" alt="Screenshot 2026-03-28 162441" src="https://github.com/user-attachments/assets/b1662559-3fed-4f0c-bc54-bec4f02a0c26" />

Windows 11 Machine 

<img width="955" height="473" alt="Screenshot 2026-03-28 162552" src="https://github.com/user-attachments/assets/4bcab3ff-bab9-4d99-b747-97392f9638fe" />

Microsoft Defender XDR portal


## Failed Login Attemps

While monitoring system logs, I observed multiple failed login attempts targeting the Administrator account on my machine. I investigated the source IP addresses using AbuseIPDB and found that the attempts originated from various locations, including the United Kingdom and Canda. Since the Windows 11 system is hosted in Azure with Remote Desktop Protocol (RDP) exposed to the internet, it is susceptible to external scanning and brute-force login attempts from unauthorized sources.

  <img width="959" height="472" alt="image" src="https://github.com/user-attachments/assets/501e5371-1077-4dc2-9a2b-06b8e3c73d0a" />


<img width="956" height="475" alt="image" src="https://github.com/user-attachments/assets/93adaca9-e8c1-4d82-bb0e-5ab7455e6ae8" />

## Detection Rule Creation 

<img width="668" height="470" alt="image" src="https://github.com/user-attachments/assets/efe1caaa-31ab-4745-b178-6fafdb6a38b1" />


Developed a KQL query to identify failed login attempts targeting administrative accounts (e.g., “Admin” or “Administrator”) while excluding trusted IP addresses that begin with “225".

## Alerts Timeline

<img width="958" height="470" alt="image" src="https://github.com/user-attachments/assets/58288cb1-34ae-4baf-97ad-2cb3227d1c39" />

## Summary 
This project focused on building a real-world security monitoring and detection lab using Microsoft XDR on a Windows 11 endpoint. A custom detection rule was developed using KQL to identify failed login attempts targeting administrative accounts while filtering out trusted IP ranges to reduce noise. Real time attack activity was used to trigger alerts, which were then investigated through XDR’s Advanced Hunting and incident management tools. The project demonstrated the ability to create effective detection logic, analyze authentication events, and follow SOC workflows for triage and response, strengthening skills in threat detection, alert tuning, and endpoint security.
