# SOC Log Analysis & Threat Detection using Splunk

## Project Overview
This project demonstrates a Security Operations Center (SOC) monitoring workflow using Splunk to analyze SSH authentication logs and detect brute-force attack behavior. The project focuses on log ingestion, threat detection engineering, dashboard visualization, and automated alert configuration.

## Objectives
- Monitor SSH authentication activity in real time
- Detect multiple failed login attempts indicating brute-force attacks
- Analyze targeted usernames and attacker IP addresses
- Visualize attack patterns using dashboards and geo-location mapping
- Configure automated SIEM alerts for early threat detection

## Dataset
Structured JSON SSH authentication logs containing events such as:
- Successful SSH Login  
- Failed SSH Login  
- Multiple Failed Authentication Attempts  
- Connection Without Authentication  

## Tools & Technologies
- Splunk Enterprise (SIEM Platform)
- SPL (Search Processing Language)
- Dashboard Studio
- Geo-location Enrichment (iplocation command)
- Git & GitHub for project version control

## Log Ingestion
The JSON log dataset was uploaded into Splunk using the `_json` sourcetype and indexed under a dedicated index. This enabled structured field extraction for event analysis and detection query development.

## Detection Engineering
Security detections were implemented using SPL queries to identify suspicious authentication behavior including:
- Repeated failed login attempts from the same IP address
- Enumeration of targeted usernames
- Identification of multiple authentication failures indicating brute-force activity

## Dashboard Features
The SOC monitoring dashboard includes:

- Total SSH Events Overview  
- Successful Login Count  
- Failed Login Count  
- Unauthenticated Connection Attempts  
- Failed Login Attempts by Username  
- Possible Brute-Force Attackers Table  
- Geo-location Visualization of Attack Sources  

## Alert Configuration
A scheduled SIEM alert was configured to detect brute-force attack patterns.  
The alert runs every 5 minutes and triggers when multiple authentication failures are detected from a single source IP address.

## Dashboard Screenshots

![Dashboard Screenshot 1](screenshots/Dashboard_ss_1.png)

![Dashboard Screenshot 2](screenshots/Dashboard_ss_2.png)

![Dashboard Screenshot 3](screenshots/Dashboard_ss_3.png)

![Dashboard Screenshot 4](screenshots/Dashboard_ss_4.png)

![Dashboard Screenshot 5](screenshots/Dashboard_ss_5.png)

## Key Learning Outcomes
- Hands-on experience with SIEM log ingestion and parsing  
- Development of SPL detection queries for SOC monitoring  
- Visualization of security events using Splunk dashboards  
- Implementation of automated alerting workflows  
- Understanding of SSH attack patterns and brute-force detection techniques  

## Future Improvements
- Integration with Threat Intelligence feeds for malicious IP enrichment  
- MITRE ATT&CK mapping for detection use-cases  
- Simulation of real attack traffic using Kali Linux  
- Development of additional detections such as password spraying and success-after-failure correlation  

