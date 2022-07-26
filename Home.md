# Welcome to the Lateral Movement wiki!
## Description
In an enterprise environment, servers and workstations can be organized into domains. Domains provide centralized identity management, allowing users to login using one set of credentials across the entire network. If an adversary is able to obtain a set of valid domain credentials, they could login to many different machines using remote access protocols such as remote desktop protocol (RDP).

Legitimate applications (such as Software Deployment Tools and other administrative programs) may utilize Remote Services to access remote hosts, and for that reason, many administrators choose to use WMI.

Windows Management Instrumentation (WMI) is a subsystem of PowerShell that gives admins access to powerful system monitoring tools. Though this system has been designed to allow for fast, efficient system administration, it also has a spookier side: it can be abused by insiders as a tool.

This repository is a library of test that can be execute using remote access without user interaction and gain access to data.
## Sub-Techniques
### Technique T1021, Remote Service
The Win32_Service WMI class represents a service that can be in a remote location;
### Technique T1021.006, Remote Services: Windows Remote Management
WMI supplies management data for WinRM;