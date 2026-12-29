# wazuh-siem-fim-project
Wazuh SIEM deployment and File Integrity Monitoring lab using Docker, WSL2 and Windows 11.
# Wazuh SIEM Deployment and File Integrity Monitoring (FIM)

## Project Overview

This project demonstrates the deployment and configuration of Wazuh as a security monitoring platform in a Windows 11 laboratory environment.

Wazuh was deployed using Docker Desktop and WSL2 in a single-node architecture. A Windows endpoint agent was connected to the Wazuh Manager, and File Integrity Monitoring (FIM) was configured to detect changes within a dedicated test directory.

## Technologies Used

- Wazuh 4.14.7
- Docker Desktop
- Docker Compose
- WSL2
- Windows 11
- Windows Wazuh Agent

## Project Architecture

The monitoring environment consisted of:

1. Windows 11 Endpoint
2. Wazuh Agent
3. Wazuh Manager
4. Wazuh Indexer
5. Wazuh Dashboard

The Windows endpoint forwarded monitoring data through the Wazuh Agent to the Manager. Events were processed, indexed and made available through the Dashboard for inspection.

## Implementation

### 1. Wazuh Deployment
- Configured Docker Desktop and WSL2.
- Deployed the Wazuh Manager, Indexer and Dashboard.
- Generated the required SSL certificates.
- Started and verified the Wazuh containers.

### 2. Windows Agent Integration
- Installed the Wazuh Windows Agent.
- Configured communication with the Wazuh Manager.
- Verified that the endpoint appeared as an active agent.

### 3. File Integrity Monitoring
Configured real-time monitoring for:

# C:\WazuhTest

The following controlled tests were performed:

- File creation
- File modification
- File deletion

### 4. Event Verification
Used the Wazuh Dashboard and Discover interface to inspect the resulting events and verify endpoint communication and file integrity monitoring activity.

## Results

The project successfully demonstrated:

- Wazuh single-node deployment.
- Windows endpoint integration.
- Successful agent communication.
- Real-time file creation detection.
- File modification detection.
- File deletion event observation.
- Visibility of collected events in Wazuh Discover.

## Challenges and Troubleshooting

During implementation, I encountered and resolved issues involving:

- Docker CLI usage inside the internal WSL distribution.
- Docker Desktop engine connectivity.
- Windows administrator permissions when managing services.
- Differences between Linux and Windows command-line tools.

## Project Limitations

This was a controlled laboratory implementation, not a production SOC deployment.

- One Windows endpoint was monitored.
- A single-node Wazuh architecture was used.
- Testing involved controlled local activities.
- No production incident response workflow was implemented.

## Future Improvements

Planned enhancements include:

- Windows authentication monitoring.
- Failed login detection.
- Vulnerability detection.
- Additional Windows and Linux endpoints.
- Threat hunting.
- MITRE ATT&CK mapping.
- Automated response testing.

## Learning Outcomes

This project provided hands-on experience with SIEM deployment, endpoint monitoring, centralized event collection, File Integrity Monitoring, Docker-based infrastructure and security event analysis.

**Project Type:** Cybersecurity Laboratory / SIEM / Blue Team

**Environment:** Windows 11 with Docker Desktop and WSL2
