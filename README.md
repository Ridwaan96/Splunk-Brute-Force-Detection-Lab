# Splunk-Brute-Force-Detection-Lab
This project demonstrates the detection and investigation of a brute force login attack using Splunk SIEM, Windows Event Logs, and Splunk Universal Forwarder.

A Windows virtual machine was configured as the victim system, while a Kali Linux machine hosted Splunk Enterprise and collected logs for analysis. Failed login attempts were intentionally generated on the Windows VM to simulate a brute force attack. The investigation focused on identifying failed authentication events, determining the source IP, building a timeline, and confirming whether the login attempt was eventually successful.

**Lab Environment**
System	    Hostname	      IP Address	  Purpose
Windows VM	RidwaansLaptop	192.168.0.26	Victim Machine
Kali Linux	Splunk Server	  192.168.0.31	SIEM Platform

**Tools Used**
Splunk Enterprise
Splunk Universal Forwarder
Windows Event Logs
Kali Linux
VirtualBox
Log Collection Setup
Splunk Universal Forwarder

The Splunk Universal Forwarder was installed on the Windows VM and configured to forward logs to the Kali-based Splunk server.

**Logs forwarded:**

Security Logs
System Logs
Application Logs

**Forwarding Configuration**:

Destination IP: 192.168.0.31
Port: 9998

After configuring the listener on Splunk, incoming logs were verified by searching for:
host="RidwaansLaptop"
 
Successful results confirmed that the Windows machine was sending logs to Splunk.

**Security Log Investigation**
**Step 1: Identify Failed Login Attempts**
Windows Security Event ID 4625 indicates a failed authentication attempt.

To generate these events, multiple incorrect passwords were entered on the Windows VM before a successful login.

**Example Search:**
index=* EventCode=4625

This revealed multiple failed login attempts within a short timeframe.

**Findings**
Event ID: 4625
Total failed attempts: 5
Timeframe: Less than 5 minutes

This activity resembles a brute force attack pattern where multiple authentication failures occur against the same system.

**Step 2: Identify Source IP Address**

The investigation was expanded to identify the originating IP address.

Search:
index=* EventCode=4625
| stats count by Source_Network_Address
Findings
Plain Text
Source IP: 127.0.0.1

The address 127.0.0.1 represents localhost, indicating the login attempts originated directly from the machine itself.

In a real-world scenario, an external source IP would typically be observed. However, because this attack was manually simulated on the victim machine, the localhost address was expected.

**Step 3: Determine Whether the Attack Was Successful**

Windows Event ID 4624 represents a successful login.

Search:
index=* (EventCode=4625 OR EventCode=4624)

Analysis revealed a successful authentication event shortly after several failed attempts.

**Findings**
Multiple failed login attempts detected.
Successful login observed.
Same source IP involved.
Success occurred approximately 26 seconds after the first failed attempt.

**Attack Timeline**
Time	    Event
22:36:08	Failed Login (4625)
22:36:10	Failed Login (4625)
22:36:11	Failed Login (4625)
22:36:12	Failed Login (4625)
22:36:20	Failed Login (4625)
22:36:34	Successful Login (4624)

**Detection Logic**

A SOC analyst would typically investigate:

High volume of failed logins.
Repeated attempts from the same source IP.
Successful authentication immediately following failures.
Account targeted during the attack.
Potential credential compromise.

Indicators observed during this investigation align with common brute force attack behavior.

**Incident Analysis**
Detection

A spike in Windows Security Event ID 4625 was identified in Splunk.

**Investigation**
Reviewed authentication logs.
Identified source IP.
Correlated failed and successful login events.
Created an attack timeline.
**Findings**
Five failed login attempts occurred within seconds.
Source IP: 127.0.0.1
Successful login followed the failures.
Activity simulated a brute force attack scenario.
Impact

The attack resulted in a successful authentication event after multiple failed password attempts. In a production environment, this could indicate credential compromise and would require further investigation.

**MITRE ATT&CK Mapping**
Technique	        ID
Brute Force	      T1110
Password Guessing	T1110.001
Valid Accounts	  T1078

**Verdict**
True Positive

Windows Security logs showed multiple failed authentication attempts (Event ID 4625) followed by a successful login event (Event ID 4624) from the same source IP address.

The observed behavior is consistent with a brute force attack in which valid credentials were eventually used after repeated authentication failures.

**Skills Demonstrated**
SIEM Monitoring (Splunk)
Log Analysis
Windows Event Investigation
Attack Timeline Creation
Brute Force Detection
Incident Response
Security Event Correlation
MITRE ATT&CK Mapping
Splunk Universal Forwarder Configuration
