# Splunk SOC Lab — SIEM Monitoring & Log Analysis

## Overview

This project documents a hands-on Security Operations Center (SOC) lab built with Splunk Enterprise, Splunk Universal Forwarder, Windows Event Logs, and Sysmon.

The goal of this lab is to collect endpoint telemetry, monitor authentication activity, detect suspicious behavior, and investigate security events using real SIEM workflows.

## Lab Architecture

| Machine | Role | IP Address |
|---|---|---|
| Splunk Server | SIEM | 100.98.251.71 |
| Windows 10 | Target Endpoint | 100.109.198.46 |
| Parrot OS | Attack Simulation | 100.99.242.109 |
| Wazuh Server | EDR | 100.68.244.126 |

Network connectivity was handled through a private Tailscale mesh network.

## Tools Used

- Splunk Enterprise
- Splunk Universal Forwarder
- Sysmon
- Windows Event Logs
- PowerShell
- Tailscale
- Parrot OS

## Data Sources

The following logs were collected from the Windows endpoint:

- Windows Security Logs
- Windows System Logs
- Windows Application Logs
- Sysmon Operational Logs

## Detection Use Cases

This project focuses on detecting and investigating:

- Failed logon attempts
- Successful logons
- Possible brute-force activity
- New user account creation
- Process creation
- PowerShell execution
- Suspicious endpoint activity

## Key SPL Searches

### Windows Security Log Ingestion

```spl
index=main sourcetype=WinEventLog:Security
