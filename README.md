# Enterprise-Security-Operations-Threat-Detection-Platform-using-Wazuh-SIEM
Built an enterprise-grade Wazuh SIEM lab on Ubuntu Server with Windows endpoint monitoring, File Integrity Monitoring (FIM), threat detection, security analytics, and SOC-focused threat hunting capabilities.

## Overview
This project demonstrates the deployment and operationalization of an enterprise-grade Security Information and Event Management (SIEM) platform using Wazuh. The environment provides centralized security monitoring, endpoint visibility, file integrity monitoring, threat detection, vulnerability assessment, and threat hunting capabilities.

## Key Features
- Centralized Security Monitoring
- Endpoint Detection & Visibility
- File Integrity Monitoring (FIM)
- Threat Detection & Alerting
- Vulnerability Detection
- MITRE ATT&CK Mapping
- Security Event Correlation
- Threat Hunting Workflows
- Detection Engineering Lab
- SOC Operations Simulation

## Architecture

Windows Endpoint (Wazuh Agent)
        |
        v
Wazuh Manager
        |
        v
Filebeat
        |
        v
OpenSearch Indexer
        |
        v
Wazuh Dashboard

## Infrastructure

### Wazuh Manager
- Ubuntu Server 26.04 LTS
- 4 vCPU
- 6 GB RAM
- 80 GB Storage
- VirtualBox Deployment

### Endpoint
- Windows 11
- Wazuh Agent 4.12.0
- File Integrity Monitoring Enabled

## Security Controls Implemented
### Endpoint Monitoring
- Security Logs Collection
- System Logs Collection
- Application Logs Collection
- Agent Health Monitoring

### File Integrity Monitoring
- File Creation Detection
- File Modification Detection
- File Deletion Detection
- Real-Time Monitoring

### Threat Detection
- Authentication Monitoring
- Persistence Monitoring
- Privilege Escalation Monitoring
- Event Correlation

## Detection Use Cases
### Unauthorized File Modification
Detect unauthorized modifications within monitored directories.

### Brute Force Detection
Detect repeated authentication failures.

### Suspicious PowerShell Activity
Detect PowerShell execution events and suspicious scripting activity.

## MITRE ATT&CK Coverage
- T1110 – Brute Force
- T1059 – Command and Scripting Interpreter
- T1053 – Scheduled Task
- T1078 – Valid Accounts
- T1070 – Indicator Removal on Host
- T1087 – Account Discovery
- T1485 – Data Destruction

## Threat Hunting Scenarios
- Suspicious Login Investigation
- Privileged User Activity Review
- File Tampering Investigation
- Persistence Mechanism Detection
- Endpoint Activity Analysis

## Validation Activities
- File Creation
- File Modification
- File Deletion
- Failed Login Attempts
- Service Creation Events
- Scheduled Task Creation

## Future Enhancements
### Sysmon Integration
- Process Monitoring
- Registry Monitoring
- Network Monitoring

### Active Response
- Automated IP Blocking
- Process Termination
- Endpoint Isolation

### Threat Intelligence
- VirusTotal Integration
- MISP Integration
- AlienVault OTX Integration

### Detection Engineering
- Custom Rules
- Sigma Rule Conversion
- Detection-as-Code

### Cloud Security Monitoring
- AWS CloudTrail Integration
- Azure Activity Logs
- Multi-Agent Environment

## Skills Demonstrated
- SIEM Engineering
- Wazuh Administration
- Threat Detection
- Detection Engineering
- Threat Hunting
- Security Monitoring
- Incident Response
- OpenSearch
- Ubuntu Administration
- Windows Security
- MITRE ATT&CK
- File Integrity Monitoring

## Project Outcomes
Successfully deployed and configured a Wazuh-based SIEM platform, onboarded Windows endpoints, implemented File Integrity Monitoring, validated threat detection capabilities, and established a scalable foundation for advanced SOC operations and detection engineering.

